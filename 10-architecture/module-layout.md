---
title: Module Layout
status: stable
audience: claude-code
related:
  - ./system-architecture.md
  - ./tech-stack.md
  - ./data-model.md
  - ../20-product-specs/rustred.md
---

# Module Layout

> The Cargo workspace and crate boundaries for Voltrus Core. One binary crate (`voltrus-core`)
> wires together focused library crates. Each crate owns a slice of the
> [requirement-ID areas](../CONVENTIONS.md) so a build task knows exactly where code lands.

The runtime shape is in [system-architecture.md](./system-architecture.md); the crate **versions**
and rationale are in [tech-stack.md](./tech-stack.md). This file fixes the **boundaries**.

## Workspace crates

| Crate | Kind | Responsibility | Owns ID areas |
|-------|------|----------------|---------------|
| `voltrus-core` | bin | the binary: startup, config load, task wiring, live tag cache, persister, retention, alarm engine, notification dispatch | `ARCH`, `PIPE`, `NOTE`, `CFG` |
| `voltrus-db` | lib | SQLite schema, migrations, query helpers, online backup | `DATA`, `BKP` |
| `voltrus-protocols` | lib | the `Driver` trait + per-protocol modules behind features | `PROTO`, `MB`, `MQTT`, `OPCUA`, `S7`, `EIP`, `DNP3`, `BAC` |
| `voltrus-flow` | lib | Data Flow Engine: node graph, triggers, executor | `FLOW` |
| `voltrus-api` | lib | axum routers, REST handlers, SSE, OpenAPI/Swagger | `API`, `SCR`, `SDK` |
| `voltrus-auth` | lib | sessions, JWT, API keys, RBAC, OIDC/SAML/LDAP | `AUTH`, `CMPL` |
| `voltrus-analytics` | lib | SPC charts, Cp/Cpk, OEE, downsampling math | `ANL`, `OEE`, `BI` |
| `voltrus-license` | lib | tier gating, hardware fingerprint, offline activation | `LIC` |
| `voltrus-cli` | lib | clap command surface invoked by the binary | `CLI` |

- **ARCH-070** Crate dependencies **MUST** form a DAG with `voltrus-core` at the root; library
  crates **MUST NOT** depend on `voltrus-core` (no cycles).
- **ARCH-071** Only `voltrus-db` may open the SQLite connection / run SQL; other crates go through
  its API. This keeps the schema in one place ([DATA-001](./data-model.md)).
- **ARCH-072** Each protocol module in `voltrus-protocols` **MUST** sit behind its own feature
  ([ARCH-053](./tech-stack.md)) and implement the shared `Driver` trait from
  [protocol abstraction](../30-technical-specs/protocols/00-protocol-abstraction.md).

## Directory tree

```text
voltrus/
├── Cargo.toml                  # [workspace] members
├── crates/
│   ├── voltrus-core/           # bin: main.rs, startup, cache, persister, retention, alarms, notify
│   │   ├── Cargo.toml          # feature flags re-exported to voltrus-protocols
│   │   ├── src/
│   │   │   ├── main.rs
│   │   │   ├── startup.rs      # ARCH-021 boot sequence
│   │   │   ├── config.rs       # serde_yaml load (CFG)
│   │   │   ├── cache.rs        # live tag cache + watch channels (PIPE)
│   │   │   ├── persister.rs    # batch INSERT samples (PIPE)
│   │   │   ├── retention.rs    # downsample/archive/prune (PIPE)
│   │   │   ├── alarms.rs       # threshold + flow alarm lifecycle (NOTE)
│   │   │   └── notify.rs       # email/web-push/webhook (NOTE)
│   │   └── assets/             # web UI SPA, embedded via rust-embed (ARCH-001)
│   ├── voltrus-db/             # DATA, BKP
│   │   └── src/{schema.rs,migrations.rs,queries.rs,backup.rs}
│   ├── voltrus-protocols/      # PROTO + per-protocol
│   │   └── src/
│   │       ├── driver.rs       # Driver trait (PROTO)
│   │       └── drivers/{modbus.rs,mqtt.rs,opcua.rs,s7.rs,ethernet_ip.rs,dnp3.rs,bacnet.rs}
│   ├── voltrus-flow/           # FLOW
│   ├── voltrus-api/            # API, SCR, SDK
│   │   └── src/{router.rs,handlers/,sse.rs,openapi.rs}
│   ├── voltrus-auth/           # AUTH, CMPL
│   ├── voltrus-analytics/      # ANL, OEE, BI
│   ├── voltrus-license/        # LIC
│   └── voltrus-cli/            # CLI
├── diagrams/                   # mirrored .mmd sources
└── docs/                       # this specification
```

```mermaid
flowchart TD
    CLI[voltrus-cli] --> CORE[voltrus-core<br/>binary]
    CORE --> API[voltrus-api]
    CORE --> DB[voltrus-db]
    CORE --> PROTO[voltrus-protocols]
    CORE --> FLOW[voltrus-flow]
    CORE --> AUTH[voltrus-auth]
    CORE --> ANL[voltrus-analytics]
    CORE --> LIC[voltrus-license]

    API --> DB
    API --> AUTH
    PROTO --> DB
    FLOW --> DB
    FLOW --> PROTO
    ANL --> DB
    AUTH --> DB
    LIC --> DB
```

The same diagram is mirrored at [diagrams/module-layout.mmd](../diagrams/module-layout.mmd).

## Companion products live elsewhere

The other ecosystem products are **separate workspaces / repositories**, not crates in this one.
They share protocol and data conventions but ship as their own binaries.

| Product | Where | Spec |
|---------|-------|------|
| RustRED | separate repo (AGPL-3.0); embeds `rumqttd`, uses `wasmtime` | [rustred.md](../20-product-specs/rustred.md) |
| Voltrus PLC | separate repo (macOS IDE + softPLC runtime) | [voltrus-plc.md](../20-product-specs/voltrus-plc.md) |
| Voltrus HMI | separate repo (panel designer) | [voltrus-hmi.md](../20-product-specs/voltrus-hmi.md) |
| Modbus Poll | separate repo (simulator/tool) | [tools-modbus-poll.md](../20-product-specs/tools-modbus-poll.md) |

- **ARCH-073** Companion products **MUST NOT** be workspace members of `voltrus-core`; any shared
  code (e.g. a Modbus codec) **SHOULD** be factored into a small published crate rather than a
  cross-repo path dependency.

## Acceptance Criteria
- [ ] `ARCH-070` `cargo tree` shows no cycle and no library crate depending on `voltrus-core`.
- [ ] `ARCH-071` Only `voltrus-db` contains `rusqlite`/SQL; grep finds no SQL outside it.
- [ ] `ARCH-072` Every driver module implements the `Driver` trait and is feature-gated.
- [ ] `ARCH-073` The workspace `members` list contains no companion product.
