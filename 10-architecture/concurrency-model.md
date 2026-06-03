---
title: Concurrency Model
status: stable
audience: claude-code
related:
  - ./data-pipeline.md
  - ./system-architecture.md
  - ./data-model.md
  - ../30-technical-specs/notifications-alarms.md
---

# Concurrency Model

> The tokio task topology behind the binary: which tasks exist, which channels connect them, how
> backpressure and shutdown work, and how shared state is held. The per-sample journey is in
> [data-pipeline.md](./data-pipeline.md); this file is about the *plumbing* that runs it.

Suggested crates: `tokio` (tasks, `mpsc`/`broadcast`/`watch`, `select!`), `Arc` + `RwLock` for
shared state. See [tech-stack.md](./tech-stack.md).

## Task topology

| Task | Count | Reads from | Writes to |
|------|-------|------------|-----------|
| Poller | one per device (or shared pool) | device (protocol) | live tag cache |
| Persister | 1 | sample `mpsc` from cache | SQLite `samples` |
| Retention worker | 1 | SQLite | SQLite + `archive_dir` |
| Flow-engine executor | 1 (or per-flow) | cache watch / timers | cache (virtual tags), notify queue |
| Alarm engine | 1 | cache watch | `alarms`, notify queue, broadcast |
| SSE broadcaster | 1 fan-out | broadcast channel | connected HTTP clients |
| Notification dispatcher | 1 | notify `mpsc` | SMTP / web-push / webhook |
| HTTP server | tokio-managed | cache + SQLite | clients |

```mermaid
flowchart LR
    subgraph pollers[Poller tasks - one per device]
        P1[poller dev1]
        P2[poller dev2]
        Pn[poller devN]
    end

    CACHE[(Live tag cache<br/>Arc RwLock + watch)]
    PERSQ{{mpsc sample queue}}
    PERS[Persister task]
    DB[(SQLite)]
    BCAST{{broadcast channel}}
    SSE[SSE broadcaster]
    ALRM[Alarm engine task]
    FLOW[Flow-engine executor]
    NOTIQ{{mpsc notify queue}}
    NOTI[Notification dispatcher]
    RET[Retention worker]
    SHUT[/watch shutdown/]

    P1 --> CACHE
    P2 --> CACHE
    Pn --> CACHE
    CACHE --> PERSQ --> PERS --> DB
    CACHE --> BCAST --> SSE
    CACHE --> ALRM
    CACHE --> FLOW
    ALRM --> NOTIQ
    FLOW --> NOTIQ
    NOTIQ --> NOTI
    RET --> DB
    SHUT -.-> pollers
    SHUT -.-> PERS
    SHUT -.-> RET
    SHUT -.-> ALRM
    SHUT -.-> FLOW
```

The same diagram is mirrored at [diagrams/concurrency-model.mmd](../diagrams/concurrency-model.mmd).

- **ARCH-100** Acquisition, persistence, retention, flow execution, alarms, and notification
  dispatch **MUST** each run on independent tokio tasks so no slow device, disk flush, or external
  service blocks another ([ARCH-015](./system-architecture.md)).
- **ARCH-101** The default topology **MUST** be **one poller task per device**; an implementation
  **MAY** substitute a bounded worker pool for very high device counts, preserving per-device
  isolation semantics.

## Live in-memory tag cache

- **ARCH-110** The cache **MUST** hold the latest value (+ timestamp, quality) per tag and be the
  source for current-value reads and SSE ([PIPE-030](./data-pipeline.md)).
- **ARCH-111** Shared cache state **MUST** be held behind `Arc<RwLock<...>>` (many readers, brief
  writers) **or** an equivalent actor task owning the map; pollers take the write lock only to
  update their own tags.
- **ARCH-112** Each tag (or the cache as a whole) **MUST** expose a tokio `watch` channel so SSE and
  the flow/alarm engines observe the latest value without polling the map; `watch` keeps only the
  newest value, which is exactly the live-value semantic.

## Channels & backpressure

| Channel | Type | Producers → Consumer | Backpressure policy |
|---------|------|----------------------|---------------------|
| Sample queue | `mpsc` (bounded) | pollers → persister | bounded; if full, apply deadband harder / coalesce, never drop silently |
| Live value | `watch` | poller → SSE / flow / alarm | latest-only; old values overwritten by design |
| SSE fan-out | `broadcast` | cache/alarm → SSE clients | lagging client drops frames (`RecvError::Lagged`), producer never blocks |
| Notify queue | `mpsc` (bounded) | alarm/flow → dispatcher | bounded; on full, buffer to DB and retry (offline-safe) |
| Shutdown | `watch<bool>` | supervisor → all tasks | broadcasts shutdown to every task |

- **ARCH-120** Channels carrying telemetry to the SSE layer **MUST** use a `broadcast` channel whose
  slow consumers drop frames rather than block producers — acquisition liveness beats per-client
  completeness ([PIPE-060](./data-pipeline.md)).
- **ARCH-121** The persister sample queue **MUST** be **bounded**; sustained overflow indicates the
  disk cannot keep up and **MUST** surface as a health metric, not unbounded memory growth
  ([PIPE-090](./data-pipeline.md)).
- **ARCH-122** The notification queue **MUST** persist undelivered items so an offline SMTP/web-push
  endpoint does not lose alarms ([ARCH-005](./system-architecture.md),
  [notifications-alarms](../30-technical-specs/notifications-alarms.md)).

## Shared state & DB access

- **ARCH-130** SQLite access **MUST** be serialized through the persister/retention tasks (or a
  small connection pool with WAL), never via ad-hoc connections scattered across tasks; the schema
  owner is `voltrus-db` ([ARCH-071](./module-layout.md)).
- **ARCH-131** Read-only API queries **MAY** use a separate read connection (WAL permits concurrent
  readers, [DATA-003](./data-model.md)) so dashboards never wait on the write path.

## Graceful shutdown

- **ARCH-140** On `SIGTERM`/`SIGINT` a supervisor **MUST** signal all tasks via a `watch<bool>`
  shutdown channel; tasks **MUST** stop their loops at the next `tokio::select!` boundary.
- **ARCH-141** Before exit the persister **MUST** flush the pending sample batch and the
  notification dispatcher **SHOULD** persist any in-flight items, so no acknowledged in-memory data
  is lost on a clean stop.
- **ARCH-142** Shutdown **MUST** complete within a bounded grace period; tasks that do not stop in
  time are aborted after the final flush.

## Acceptance Criteria
- [ ] `ARCH-100/101` Each device polls on its own task; one hung device does not stall others or the HTTP server.
- [ ] `ARCH-110/112` Current-value reads and SSE derive from the cache `watch`, not a `samples` query.
- [ ] `ARCH-111` Cache state is `Arc<RwLock>`/actor; concurrent reads proceed during a poller write.
- [ ] `ARCH-120` A deliberately stalled SSE client logs `Lagged` and drops frames; producers keep running.
- [ ] `ARCH-121` Saturating the disk fills the bounded sample queue and raises a health metric, not OOM.
- [ ] `ARCH-122` Notifications queued while SMTP is down are persisted and delivered on recovery.
- [ ] `ARCH-140/141` `SIGTERM` triggers a final persister flush and an orderly exit within the grace period.
