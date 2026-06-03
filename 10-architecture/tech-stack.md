---
title: Tech Stack
status: stable
audience: claude-code
related:
  - ./system-architecture.md
  - ./module-layout.md
  - ./data-model.md
  - ../30-technical-specs/protocols/00-protocol-abstraction.md
---

# Tech Stack

> The canonical Rust crate choices, one per subsystem. Other specs name crates as suggestions;
> **this file is authoritative** — when a spec and this table disagree, this table wins. Pinning
> the stack here keeps ~50 specs from drifting into incompatible dependency choices.

All choices serve the [architecture invariants](./system-architecture.md): single static binary,
embedded SQLite only, ~20 first-order deps, feature-gated protocols, offline-capable.

## Canonical crate table

| Subsystem | Crate | Why |
|-----------|-------|-----|
| Async runtime | `tokio` (multi-thread, full) | de-facto async runtime; tasks, timers, channels, I/O |
| HTTP server | `axum` + `tower` / `tower-http` | ergonomic routing on hyper; middleware for auth, CORS, compression |
| Static asset embedding | `rust-embed` | compiles the web UI SPA into the binary ([ARCH-001](./system-architecture.md)) |
| Serialization | `serde` | shared derive across config, API, JSON columns |
| Config (YAML) | `serde_yaml` | parse `config.yaml` ([config-reference](../30-technical-specs/config-reference.md)) |
| JSON | `serde_json` | API bodies + JSON `TEXT` columns ([DATA-006](./data-model.md)) |
| Embedded DB | `rusqlite` (`features = ["bundled","backup"]`) | bundled SQLite, no system lib; online backup API ([DATA-060](./data-model.md)) |
| DB (alternative) | `sqlx` (sqlite) | *only if* compile-time-checked async queries are needed; default is `rusqlite` |
| OpenAPI | `utoipa` + `utoipa-swagger-ui` | derive OpenAPI 3.1 from handlers; serve Swagger UI |
| Modbus | `tokio-modbus` | async Modbus TCP + RTU master ([modbus](../30-technical-specs/protocols/modbus.md)) |
| MQTT client | `rumqttc` | async MQTT subscribe for device ingestion |
| MQTT broker | `rumqttd` | embeddable broker for RustRED ([rustred](../20-product-specs/rustred.md)) |
| OPC-UA | `opcua` | browse/read/subscribe OPC-UA client |
| Siemens S7 | community S7 crate or custom ISO-on-TCP | snap7-style; custom RFC1006 if no maintained crate |
| Logging / tracing | `tracing` + `tracing-subscriber` | structured logs, spans, env-filter |
| Password hashing | `argon2` | Argon2id for `password_hash` ([DATA-030](./data-model.md)) |
| Tokens | `jsonwebtoken` | session/API JWTs |
| SSO | `oauth2` + `openidconnect` | OIDC login ([auth-rbac](../30-technical-specs/auth-rbac.md)) |
| WASM sandbox | `wasmtime` | sandboxed plugin/node execution (RustRED, flow custom nodes) |
| CLI args | `clap` (derive) | argument parsing ([cli-reference](../40-cli/cli-reference.md)) |
| Time | `chrono` and/or `time` | epoch-ms handling ([DATA-004](./data-model.md)); prefer `time` for footprint |
| Generic compression | `zstd` | archive compaction for `archive_dir` |
| Sample compression | custom Gorilla / delta-of-delta | bit-packed time-series ([DATA-022](./data-model.md), [data-pipeline](./data-pipeline.md)) |
| PDF reports | `printpdf` (or headless HTML render) | report export ([analytics-spc](../30-technical-specs/analytics-spc.md)) |
| Metrics | `prometheus` (or `metrics` + exporter) | `/metrics` exposition ([bi-integration](../30-technical-specs/bi-integration.md)) |
| S3 egress (optional) | `aws-sdk-s3` or `rust-s3` | object-store egress, **optional feature** ([Egress](../GLOSSARY.md#egress)) |
| Parquet egress (optional) | `parquet` + `arrow` | columnar export, **optional feature** |
| Hardware fingerprint | `sysinfo` / `mac_address` | composite fingerprint ([licensing-activation](../30-technical-specs/licensing-activation.md)) |
| Web push | `web-push` | VAPID notifications ([notifications-alarms](../30-technical-specs/notifications-alarms.md)) |
| Email | `lettre` | SMTP delivery for notifications |

- **ARCH-050** Subsystems **MUST** use the crate named in this table unless an explicit decision
  record overrides it. Adding a *new* mandatory crate requires updating this table and counts
  against the [~20-dep budget](./system-architecture.md) ([ARCH-030](./system-architecture.md)).
- **ARCH-051** `rusqlite` with `bundled` **MUST** be the default datastore crate; `sqlx` is a
  documented alternative, not a parallel default. The schema in [data-model.md](./data-model.md) is
  crate-agnostic either way.
- **ARCH-052** TLS, where used (egress, SSO, outbound webhooks), **SHOULD** use `rustls` rather than
  OpenSSL so static musl builds carry no system OpenSSL dependency.

## Build & feature-flag strategy

Protocols and heavy optional subsystems compile **only when their feature is enabled**, minimizing
binary size and attack surface.

```toml
# voltrus-core/Cargo.toml (illustrative)
[features]
default        = ["modbus"]
modbus         = ["voltrus-protocols/modbus"]
mqtt           = ["voltrus-protocols/mqtt"]
opcua          = ["voltrus-protocols/opcua"]
s7             = ["voltrus-protocols/s7"]
ethernet_ip    = ["voltrus-protocols/ethernet_ip"]
dnp3           = ["voltrus-protocols/dnp3"]
bacnet         = ["voltrus-protocols/bacnet"]
all-protocols  = ["modbus","mqtt","opcua","s7","ethernet_ip","dnp3","bacnet"]
s3-egress      = ["dep:aws-sdk-s3"]
parquet-egress = ["dep:parquet","dep:arrow"]
```

- **ARCH-053** Each protocol driver **MUST** sit behind its own Cargo feature in
  `voltrus-protocols` ([module-layout](./module-layout.md)); a device using a non-compiled protocol
  fails config validation with a clear error, not a panic.
- **ARCH-054** A build with only the protocols a site needs **MUST** exclude all other protocol
  crates from the dependency graph (verifiable via `cargo tree`).
- **ARCH-055** Optional egress backends (S3, Parquet) **MUST** be feature-gated and absent from the
  default build.

## Target triples

- **ARCH-060** The build **MUST** support, at minimum:

| Target triple | Use | Notes |
|---------------|-----|-------|
| `x86_64-unknown-linux-musl` | servers / VPS | default **static** build, no glibc dependency |
| `x86_64-pc-windows-msvc` | Windows hosts | bundled SQLite, no installer required |
| `aarch64-unknown-linux-musl` | Raspberry Pi / ARM SBC | static; the `$4`-class hardware target |

- **ARCH-061** The Linux default **MUST** be a fully **static musl** build so the binary runs on
  any modern Linux without installing libraries ([ARCH-031](./system-architecture.md)).

## Acceptance Criteria
- [ ] `ARCH-050` Every subsystem in code uses the crate this table names (or has a decision record).
- [ ] `ARCH-051` Default build uses `rusqlite` bundled; no system SQLite is linked.
- [ ] `ARCH-052` Default static build links `rustls`, not OpenSSL (verify with `cargo tree`).
- [ ] `ARCH-053/054` A `--no-default-features --features modbus` build excludes MQTT/OPC-UA/etc. from `cargo tree`.
- [ ] `ARCH-055` The default build contains neither `aws-sdk-s3` nor `parquet`.
- [ ] `ARCH-060/061` CI produces static binaries for all three target triples; the linux/aarch64 ones are musl-static.
