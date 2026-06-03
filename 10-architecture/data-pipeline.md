---
title: Data Acquisition Pipeline
status: stable
audience: claude-code
related:
  - ./data-model.md
  - ./concurrency-model.md
  - ./system-architecture.md
  - ../30-technical-specs/config-reference.md
  - ../30-technical-specs/notifications-alarms.md
---

# Data Acquisition Pipeline

> The journey of one value: poll → decode → deadband → live cache → persist → alarm → SSE →
> retention → archive → prune. This pipeline is the heart of the SCADA loop and the part most
> sensitive to performance. The persistent tables it writes are in [data-model.md](./data-model.md);
> the tasks and channels it runs on are in [concurrency-model.md](./concurrency-model.md).

## Stages

```mermaid
sequenceDiagram
    participant DEV as Field device
    participant POLL as Poller task
    participant DEC as Decoder
    participant CACHE as Live tag cache
    participant ALRM as Alarm engine
    participant SSE as SSE broadcaster
    participant PERS as Persister
    participant DB as SQLite
    participant RET as Retention worker
    participant ARC as archive_dir

    loop every interval_ms
        POLL->>DEV: read registers
        DEV-->>POLL: raw words
        POLL->>DEC: endian decode -> scale
        DEC->>DEC: deadband filter (per-tag)
        alt change >= deadband
            DEC->>CACHE: update latest value
            CACHE->>SSE: broadcast (watch)
            CACHE->>ALRM: evaluate thresholds
            ALRM-->>SSE: alarm event
        else suppressed
            DEC--xCACHE: skip write
        end
    end

    loop every persist_interval_secs
        PERS->>CACHE: snapshot dirty tags
        PERS->>DB: batch INSERT samples (tier=raw)
    end

    loop retention schedule
        RET->>DB: downsample raw->hourly->daily
        RET->>ARC: archive expiring tiers
        RET->>DB: prune past keep_secs
    end
```

The same diagram is mirrored at [diagrams/data-pipeline-sequence.mmd](../diagrams/data-pipeline-sequence.mmd).

### 1. Poll

- **PIPE-001** Each enabled device **MUST** be polled at its `interval_ms`
  ([data-model.md](./data-model.md) `devices.interval_ms`) by its driver. Polling is **read-only**
  by default ([ARCH-004](./system-architecture.md)); writes require per-device opt-in.
- **PIPE-002** A poll timeout or device error **MUST NOT** crash the task; the driver records the
  fault, marks affected tags stale, and retries on the next cycle with backoff.

### 2. Decode (endian → scale)

- **PIPE-010** Raw register words **MUST** be decoded by `endian` first, then multiplied by `scale`
  to the engineering value, then evaluated against thresholds — the exact order in
  [DATA-011](./data-model.md) / [MB-014](../30-technical-specs/protocols/modbus.md).
- **PIPE-011** The decoded value stored and broadcast **MUST** be the scaled engineering value
  (`samples.value` is post-scale), never the raw word.

### 3. Deadband filter (per-tag)

- **PIPE-020** Each tag **MAY** define a deadband; if `|new - last_persisted| < deadband` the new
  value **SHOULD** be suppressed from persistence to cut write volume
  ([DATA-021](./data-model.md), [Deadband](../GLOSSARY.md#deadband)).
- **PIPE-021** Deadband suppresses **persistence**, not the live cache update: the SSE stream and
  alarm evaluation still see the latest value. (A change that crosses a threshold is never dropped.)
- **PIPE-022** Deadband **MUST** be configurable per tag; absent config defaults to `0` (persist
  every sample).

### 4. Live in-memory store

- **PIPE-030** The pipeline **MUST** maintain a live cache of the latest value per tag in memory;
  current-value reads and SSE serve from it, not from SQLite ([ARCH-012](./system-architecture.md)).
  Cache mechanics (`watch` channels, `Arc`) are in [concurrency-model.md](./concurrency-model.md).
- **PIPE-031** Virtual tags emitted by the Data Flow Engine ([FLOW](../30-technical-specs/data-flow-engine.md))
  **MUST** flow through the same cache and pipeline as device tags
  ([Virtual Data Source](../GLOSSARY.md#virtual-data-source)).

### 5. Persist

- **PIPE-040** A single persister task **MUST** flush dirty cache entries to `samples`
  (`tier='raw'`) every `persist_interval_secs` (default 5s,
  [Persist interval](../GLOSSARY.md#persist-interval)).
- **PIPE-041** Writes **MUST** be **batched** in one transaction per flush, not one INSERT per tag,
  to keep SQLite write amplification low under WAL ([DATA-003](./data-model.md)).
- **PIPE-042** The persister **MUST** be the only writer to `samples`, decoupling device poll rates
  from disk write rate.

### 6. Threshold / alarm evaluation

- **PIPE-050** On each cache update the alarm engine **MUST** compare the value against the tag's
  `warning_threshold` and `critical_threshold` ([data-model.md](./data-model.md) `tags`) and drive
  the alarm lifecycle (active → acked → cleared) per
  [notifications-alarms.md](../30-technical-specs/notifications-alarms.md).
- **PIPE-051** Alarm state changes **MUST** be written to `alarms` and pushed to SSE and the
  notification dispatcher.

### 7. SSE broadcast

- **PIPE-060** Cache updates and alarm events **MUST** be broadcast to subscribed SSE clients via a
  broadcast channel; a slow client **MUST NOT** stall acquisition (lagging receivers drop frames,
  not block producers — see [concurrency-model.md](./concurrency-model.md)).

### 8. Retention worker (downsample → archive → prune)

- **PIPE-070** A retention worker **MUST** roll samples through tiers `raw → hourly → daily` per
  `retention_tiers` ([DATA-023](./data-model.md),
  [config-reference](../30-technical-specs/config-reference.md)), aggregating each coarser tier
  (min/max/avg/last) from the finer one.
- **PIPE-071** Before pruning a tier whose `archive=1`, the worker **MUST** write the expiring rows
  to `archive_dir` (compressed) so air-gapped sites retain cold history
  ([ARCH-005](./system-architecture.md)).
- **PIPE-072** After downsample/archive, rows older than the tier's `keep_secs` **MUST** be deleted;
  `keep_secs = null` means keep forever.

## Sample compression

- **PIPE-080** `samples` storage **SHOULD** use **delta-of-delta** timestamp encoding and
  **Gorilla-style XOR** value compression so years of data fit in roughly **15 GB**
  ([DATA-022](./data-model.md), Origin: v0.25.0+).
- **PIPE-081** Compression operates on per-tag, time-ordered blocks: store a full anchor sample,
  then encode each subsequent timestamp as the delta-of-delta and each value as the XOR against the
  prior value, bit-packed. Regular `interval_ms` cadence makes most timestamp deltas-of-delta zero.
- **PIPE-082** Compressed blocks **MUST** remain queryable by the `(tag_id, ts_ms)` range API
  ([DATA-020](./data-model.md)); decode is transparent to API callers.

## Performance budget

- **PIPE-090** The pipeline **MUST** sustain **10,000 tags at 1 Hz** (10k samples/s through the
  cache) on the reference host **1 vCPU / 512 MB RAM** without unbounded memory growth or persister
  backlog (Origin: v0.25.0).
- **PIPE-091** Per-tag live-cache memory **SHOULD** stay small (latest value + metadata), so 10k
  tags fit comfortably in 512 MB alongside SQLite WAL and the HTTP server.
- **PIPE-092** Under the [DATA-021](./data-model.md) deadband and batched persistence
  ([PIPE-041](#5-persist)), steady-state disk write rate **SHOULD** be far below the 10k/s ingest
  rate for typical industrial signals.

## Acceptance Criteria
- [ ] `PIPE-001/002` Devices poll at `interval_ms`; a dead device degrades gracefully and recovers.
- [ ] `PIPE-010/011` Stored/broadcast values are post endian→scale; order matches [DATA-011](./data-model.md).
- [ ] `PIPE-020/021/022` A sub-deadband change is not persisted but still updates cache, SSE, and alarms.
- [ ] `PIPE-030` Current-value and SSE reads hit the cache, not `samples`.
- [ ] `PIPE-040/041/042` The single persister batches each flush in one transaction every `persist_interval_secs`.
- [ ] `PIPE-050/051` Crossing a threshold raises an `alarms` row plus SSE + notification events.
- [ ] `PIPE-060` A stalled SSE client drops frames without slowing acquisition.
- [ ] `PIPE-070/071/072` Retention downsamples raw→hourly→daily, archives `archive=1` tiers, then prunes past `keep_secs`.
- [ ] `PIPE-080/081/082` Sample storage uses delta-of-delta + Gorilla XOR and stays range-queryable; measured footprint approaches the ~15 GB/years target.
- [ ] `PIPE-090` A 10,000-tag-at-1Hz soak on 1 vCPU / 512 MB holds steady with no persister backlog.
