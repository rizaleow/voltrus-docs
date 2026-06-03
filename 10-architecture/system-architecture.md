---
title: System Architecture
status: stable
audience: claude-code
related:
  - ./data-model.md
  - ./data-pipeline.md
  - ./concurrency-model.md
  - ./tech-stack.md
  - ./module-layout.md
---

# System Architecture

> Voltrus Core is one static Rust binary that embeds an HTTP server, the web UI, a SQLite store,
> the protocol drivers, and every background worker. There is nothing else to install: no JVM,
> no Docker, no external database, no reverse proxy required. This file is the runtime map.

This document fixes the **runtime shape** of the binary. The persistent shape is in
[data-model.md](./data-model.md); the canonical crate choices are in
[tech-stack.md](./tech-stack.md); the task/channel topology is in
[concurrency-model.md](./concurrency-model.md); the per-sample data flow is in
[data-pipeline.md](./data-pipeline.md).

## Invariants restated

These follow from [CONVENTIONS.md §1](../CONVENTIONS.md) and bind every requirement below.

- **ARCH-001** Voltrus Core **MUST** ship as a **single statically linked binary** with the web UI,
  SQLite engine, and all enabled protocol drivers compiled in. No runtime asset directory, no
  sidecar processes.
- **ARCH-002** The only datastore **MUST** be the embedded SQLite file from
  [data-model.md](./data-model.md) ([DATA-001](./data-model.md)). No external DB server.
- **ARCH-003** The binary **MUST** start and serve the UI with **zero mandatory external
  dependencies** — a `$4` VPS or a Raspberry Pi is a supported target.
- **ARCH-004** The binary **MUST** be **passive by default**: it only reads from field devices.
  Control writes require explicit per-device opt-in (see [data-model.md](./data-model.md) `devices`).
- **ARCH-005** The binary **MUST** be fully functional **offline / air-gapped**: licensing,
  notifications buffering, and BI export all degrade gracefully without internet.

## Components

A single process hosts the following components. Each maps to a workspace crate in
[module-layout.md](./module-layout.md) and to a task in [concurrency-model.md](./concurrency-model.md).

| Component | Responsibility | Crate area |
|-----------|----------------|------------|
| HTTP server | axum app on one port; mounts UI, API, SSE, Swagger | `voltrus-api` (`ARCH`,`API`) |
| Embedded web UI | static SPA assets served from the binary | `voltrus-core` (`ARCH`,`SCR`) |
| REST API + SSE | JSON CRUD + one-way live stream | `voltrus-api` (`API`) |
| Swagger UI | OpenAPI 3.1 doc + try-it console | `voltrus-api` (`API`) |
| Auth / session layer | login, sessions, JWT, API keys, RBAC gate | `voltrus-auth` (`AUTH`) |
| SQLite store | embedded DB, WAL, migrations, online backup | `voltrus-db` (`DATA`,`BKP`) |
| Protocol driver layer | trait-based drivers behind feature flags | `voltrus-protocols` (`PROTO`,`MB`…) |
| Acquisition / poller tasks | poll devices on `interval_ms` | `voltrus-core` (`PIPE`) |
| Live tag cache | latest value per tag in memory + `watch` | `voltrus-core` (`PIPE`,`ARCH`) |
| Persister | flush cache → `samples` every `persist_interval_secs` | `voltrus-core` (`PIPE`) |
| Retention / downsampling worker | raw→hourly→daily, archive, prune | `voltrus-core` (`PIPE`) |
| Data Flow Engine | low-code node graph over tag data | `voltrus-flow` (`FLOW`) |
| Alarm engine | threshold + flow-driven alarm lifecycle | `voltrus-core` (`NOTE`) |
| Notification dispatch | email / web-push / webhook delivery | `voltrus-core` (`NOTE`) |
| Licensing module | tier gating, fingerprint, offline activation | `voltrus-license` (`LIC`) |

```mermaid
flowchart TB
    subgraph ext[External]
        BR[Browser / SDK / BI tool]
        DEV[Field devices]
    end

    subgraph bin["voltrus-core (single static binary)"]
        subgraph http[axum HTTP server :3000]
            UI[Embedded web UI<br/>rust-embed]
            REST[REST API + SSE]
            SWG[Swagger UI<br/>utoipa]
            AUTH[Auth / session layer]
        end
        LIC[Licensing module]
        DRV[Protocol driver layer<br/>trait-based]
        POLL[Acquisition / poller tasks<br/>tokio]
        CACHE[Live in-memory tag cache<br/>watch channels]
        PERS[Persister]
        FLOW[Data Flow Engine]
        ALRM[Alarm engine]
        NOTI[Notification dispatch]
        RET[Retention / downsampling worker]
        DB[(SQLite data.db<br/>rusqlite, WAL)]
    end

    BR -->|HTTP / SSE| http
    http --> AUTH
    AUTH --> REST
    AUTH --> UI
    REST --> DB
    REST -.->|live values| CACHE
    LIC --- AUTH

    DEV <-->|protocols| DRV
    DRV --> POLL
    POLL --> CACHE
    CACHE --> PERS
    PERS --> DB
    CACHE --> ALRM
    CACHE --> FLOW
    ALRM --> NOTI
    FLOW --> NOTI
    FLOW -.->|virtual tags| CACHE
    ALRM --> DB
    CACHE -->|broadcast| REST
    RET --> DB
```

The same diagram is mirrored at [diagrams/system-architecture.mmd](../diagrams/system-architecture.mmd).

## Request flow (read path)

- **ARCH-010** All client traffic (UI, REST, SSE, Swagger) **MUST** be served from a single
  configurable TCP port (default `3000`) by one axum app. No second listener for the UI.
- **ARCH-011** Every non-public request **MUST** pass the auth/session layer (a tower middleware
  layer) before reaching a handler; unauthenticated requests get the login page or `401`.
- **ARCH-012** Read endpoints for current values **SHOULD** be served from the live tag cache, not
  a SQLite query, so a dashboard refresh costs no disk read.
- **ARCH-013** The SSE endpoint **MUST** subscribe to the cache's broadcast channel and stream tag
  updates one-way to the browser; see [concurrency-model.md](./concurrency-model.md).
- **ARCH-014** Historical/range queries **MUST** hit `samples` using the `(tag_id, ts_ms)` index
  ([DATA-020](./data-model.md)).

```
GET /                      -> embedded SPA (rust-embed)
GET /api/v1/...            -> auth layer -> handler -> cache or SQLite
GET /api/v1/stream (SSE)   -> auth layer -> broadcast subscription -> event stream
GET /swagger / /api-docs   -> utoipa-swagger-ui + OpenAPI 3.1 JSON
GET /metrics               -> Prometheus exposition (see bi-integration.md)
```

## Data flow (write path)

The per-sample lifecycle is specified in [data-pipeline.md](./data-pipeline.md). In summary:
poller reads a device → decode (endian→scale) → deadband filter → live cache → broadcast to SSE +
alarm + flow engine → persister batches to `samples` every `persist_interval_secs` → retention
worker downsamples and prunes.

- **ARCH-015** Device acquisition, persistence, retention, flow execution, alarms, and notification
  dispatch **MUST** run as independent background tasks so a slow device or a slow SMTP server
  never blocks the HTTP server or another device.

## Startup sequence

- **ARCH-020** Cold start (process exec → port listening, UI ready) **MUST** complete in **under
  1 second** on the reference hardware ([1 vCPU / 512 MB](./data-pipeline.md)).
- **ARCH-021** On startup the binary **MUST**, in order: load config → open/create `data.db` and
  run pending migrations ([DATA-050](./data-model.md)) → restore live cache seed (latest sample per
  tag) → start protocol pollers for enabled devices → start persister, retention, flow, alarm, and
  notification tasks → bind the HTTP port.
- **ARCH-022** On **first boot** (empty DB) the binary **MUST** create an `admin` user with a
  **random 16-character password** and **print it once to stdout/logs**. It is not recoverable; a
  CLI reset path exists (see [cli-reference.md](../40-cli/cli-reference.md)).
- **ARCH-023** Startup **MUST NOT** require network access; license state is read from the local
  cache ([data-model.md](./data-model.md) `settings`), and a missing license falls back to the Free
  tier / engineering runtime.

## Dependency budget

- **ARCH-030** The binary **SHOULD** keep its first-order dependency tree to roughly **~20 crates**;
  every added mandatory dependency is a reviewed decision. Optional protocols and features are
  **feature-gated** so they add nothing to a build that excludes them
  (see [tech-stack.md](./tech-stack.md) feature-flag strategy).
- **ARCH-031** The default build **MUST** produce a static binary (musl on Linux) with no dynamic
  link to a system SQLite, OpenSSL, or libc beyond what the target triple bundles.

## Configuration & ports

- **ARCH-040** The listen port, `db_path`, `archive_dir`, `persist_interval_secs`, retention tiers,
  and protocol toggles **MUST** come from `config.yaml` with sane defaults; the binary runs with no
  config file present. See [config-reference.md](../30-technical-specs/config-reference.md).
- **ARCH-041** The default port **MUST** be `3000` and **MUST** be overridable via config and a
  CLI flag / env var.

## Acceptance Criteria
- [ ] `ARCH-001` A single binary with no adjacent asset files serves the UI on a clean host.
- [ ] `ARCH-003` The binary boots and serves on a 512 MB host with no other software installed.
- [ ] `ARCH-010/041` UI, REST, SSE, and Swagger are all reachable on port `3000` by default.
- [ ] `ARCH-011` An unauthenticated API call returns `401`; a valid session/JWT/API key passes.
- [ ] `ARCH-012/013` A dashboard live refresh and the SSE stream serve from the cache (no `samples` read).
- [ ] `ARCH-020` Measured cold start to "port listening" is `< 1s` on reference hardware.
- [ ] `ARCH-021` On an existing DB, startup runs only pending migrations then serves.
- [ ] `ARCH-022` First boot prints a 16-char random admin password exactly once.
- [ ] `ARCH-023` Startup succeeds with the network cable unplugged.
- [ ] `ARCH-031` `ldd`/`otool` shows no unexpected dynamic dependency on the default static build.
