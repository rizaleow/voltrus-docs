---
title: Data Model & SQLite Schema
status: stable
audience: claude-code
related:
  - ./system-architecture.md
  - ./data-pipeline.md
  - ../30-technical-specs/config-reference.md
  - ../30-technical-specs/data-flow-engine.md
  - ../GLOSSARY.md
---

# Data Model & SQLite Schema

> The single embedded SQLite database (`data.db`) is the only datastore for Voltrus Core.
> This file is the keystone: most other specs reference these tables. Schema is created and
> migrated automatically on first startup — there is no external migration tool.

Suggested crates: `rusqlite` (bundled SQLite, `features = ["bundled", "backup"]`),
`refinery` or hand-rolled `PRAGMA user_version` migrations, `serde_json` for JSON columns.

## Design rules

- **DATA-001** All persistent state **MUST** live in one SQLite file at `db_path` (default `data.db`).
- **DATA-002** The schema **MUST** auto-create and auto-migrate on startup; a `schema_version`
  (`PRAGMA user_version`) gates forward-only migrations.
- **DATA-003** SQLite **MUST** run in WAL mode (`PRAGMA journal_mode=WAL`) for concurrent read
  during high-frequency writes. `synchronous=NORMAL`.
- **DATA-004** Time is stored as Unix epoch **milliseconds** (`INTEGER`) in UTC. No local time in storage.
- **DATA-005** Identifiers are `INTEGER PRIMARY KEY` (rowid) unless a natural key is required.
- **DATA-006** JSON-shaped config (flow definitions, screen layouts, retention) is stored in `TEXT`
  columns as JSON and validated on write.

## Entity overview

```mermaid
erDiagram
    DEVICE ||--o{ TAG : "has"
    TAG ||--o{ SAMPLE : "produces"
    TAG ||--o{ ALARM : "raises"
    DEVICE ||--o{ ALARM : "scopes"
    FLOW ||--o{ FLOW_RUN : "logs"
    FLOW ||--o{ TAG : "emits virtual"
    SCREEN ||--o{ SCREEN_WIDGET : "contains"
    SCREEN_WIDGET }o--|| TAG : "binds"
    USER ||--o{ API_KEY : "owns"
    USER ||--o{ AUDIT_LOG : "acts"
    ROLE ||--o{ USER : "assigned"
    RETENTION_TIER ||--o{ SAMPLE : "governs"

    DEVICE {
        int id PK
        text name
        text protocol
        text address
        int unit_id
        int interval_ms
        int enabled
        text config_json
        int created_at
    }
    TAG {
        int id PK
        int device_id FK
        text name
        text data_type
        text endian
        real scale
        text unit
        int address
        real warning_threshold
        real critical_threshold
        int is_virtual
        int flow_id FK
    }
    SAMPLE {
        int tag_id FK
        int ts_ms
        real value
        text tier
    }
    ALARM {
        int id PK
        int tag_id FK
        int device_id FK
        text severity
        text state
        real value
        int raised_at
        int acked_at
        int cleared_at
        text acked_by
    }
    FLOW {
        int id PK
        text name
        text definition_json
        text trigger_type
        int enabled
    }
    FLOW_RUN {
        int id PK
        int flow_id FK
        int started_at
        int duration_us
        text status
        text log_json
    }
    SCREEN {
        int id PK
        text name
        text layout_json
        int is_responsive
    }
    SCREEN_WIDGET {
        int id PK
        int screen_id FK
        int tag_id FK
        text widget_type
        text props_json
    }
    USER {
        int id PK
        text username
        text password_hash
        int role_id FK
        int enabled
        text source
    }
    ROLE {
        int id PK
        text name
        text permissions_json
    }
    API_KEY {
        int id PK
        int user_id FK
        text prefix
        text key_hash
        int created_at
        int last_used
    }
    AUDIT_LOG {
        int id PK
        int ts_ms
        text username
        text action
        text before_json
        text after_json
        text signature
    }
    RETENTION_TIER {
        text name PK
        int keep_secs
        text downsample_to
        int archive
    }
```

The same diagram is mirrored at [diagrams/data-model-er.mmd](../diagrams/data-model-er.mmd).

## Core tables

### `devices`
A configured connection to one field device. Protocol-specific options live in `config_json`.

| Column | Type | Notes |
|--------|------|-------|
| `id` | INTEGER PK | |
| `name` | TEXT NOT NULL | display name |
| `protocol` | TEXT NOT NULL | `modbus_tcp` \| `modbus_rtu` \| `mqtt` \| `opcua` \| `s7` \| `ethernet_ip` \| `dnp3` \| `bacnet` |
| `address` | TEXT NOT NULL | `host:port`, serial path, or URL |
| `unit_id` | INTEGER | Modbus unit/slave id; null for non-Modbus |
| `interval_ms` | INTEGER NOT NULL | poll interval |
| `enabled` | INTEGER NOT NULL DEFAULT 1 | |
| `config_json` | TEXT | protocol-specific extras (topic, node ids, rack/slot…) |
| `created_at` | INTEGER NOT NULL | epoch ms |

- **DATA-010** `protocol` **MUST** be one of the enumerated driver keys; see
  [protocol abstraction](../30-technical-specs/protocols/00-protocol-abstraction.md).

### `tags`
A named, typed value. Either device-sourced (`is_virtual=0`, has `address`) or flow-emitted
(`is_virtual=1`, has `flow_id`). See [GLOSSARY: Tag](../GLOSSARY.md#tag).

| Column | Type | Notes |
|--------|------|-------|
| `id` | INTEGER PK | |
| `device_id` | INTEGER FK→devices | null when virtual |
| `name` | TEXT NOT NULL | unique within device |
| `data_type` | TEXT NOT NULL | `Int16` \| `Uint16` \| `Int32` \| `Float32` (extensible) |
| `endian` | TEXT | `Big` \| `Little` \| `SwappedBig` \| `SwappedLittle` |
| `scale` | REAL NOT NULL DEFAULT 1.0 | multiplier on raw value |
| `unit` | TEXT | display unit (V, A, kW…) |
| `address` | INTEGER | register address (device tags) |
| `warning_threshold` | REAL | yellow alarm bound |
| `critical_threshold` | REAL | red alarm bound |
| `is_virtual` | INTEGER NOT NULL DEFAULT 0 | 1 = flow output |
| `flow_id` | INTEGER FK→flows | source flow when virtual |

- **DATA-011** Apply `endian` decode first, then `scale`, then threshold evaluation. (Mirrors
  [MB-014](../30-technical-specs/protocols/modbus.md).)
- **DATA-012** A device's max tag count is bounded by license tier / hardware
  ([hardware matrix](../30-technical-specs/deployment.md)).

### `samples`
Time-series telemetry. The hot table; written every persist interval and pruned by retention.

| Column | Type | Notes |
|--------|------|-------|
| `tag_id` | INTEGER FK→tags | |
| `ts_ms` | INTEGER NOT NULL | epoch ms |
| `value` | REAL NOT NULL | scaled engineering value |
| `tier` | TEXT NOT NULL DEFAULT 'raw' | retention tier name |

- **DATA-020** Primary index **MUST** be `(tag_id, ts_ms)`; queries are time-range scans per tag.
- **DATA-021** Writes **SHOULD** honor per-tag deadband (skip if delta < deadband). See
  [data-pipeline.md](./data-pipeline.md).
- **DATA-022** Storage **SHOULD** use delta-of-delta / Gorilla-style compression to fit years in
  ~15 GB (Origin: v0.25.0+). Document the chosen approach in [data-pipeline.md](./data-pipeline.md).
- **DATA-023** Downsampling rolls `raw`→`hourly`→`daily` per [retention tiers](#retention_tiers).

### `alarms`
Alarm instances with lifecycle. See [notifications-alarms.md](../30-technical-specs/notifications-alarms.md).

| Column | Type | Notes |
|--------|------|-------|
| `id` | INTEGER PK | |
| `tag_id` | INTEGER FK→tags | |
| `device_id` | INTEGER FK→devices | |
| `severity` | TEXT NOT NULL | `warning` \| `critical` |
| `state` | TEXT NOT NULL | `active` \| `acked` \| `cleared` |
| `value` | REAL | value at raise time |
| `raised_at` | INTEGER NOT NULL | epoch ms |
| `acked_at` | INTEGER | |
| `cleared_at` | INTEGER | |
| `acked_by` | TEXT | username |

### `flows` & `flow_runs`
Data Flow Engine definitions and execution log. See
[data-flow-engine.md](../30-technical-specs/data-flow-engine.md).

`flows`:

| Column | Type | Notes |
|--------|------|-------|
| `id` | INTEGER PK | |
| `name` | TEXT NOT NULL | |
| `definition_json` | TEXT NOT NULL | nodes + wiring (JSON) |
| `trigger_type` | TEXT NOT NULL | `modbus` \| `timer` |
| `enabled` | INTEGER NOT NULL DEFAULT 1 | |

`flow_runs` (append-only execution log):

| Column | Type | Notes |
|--------|------|-------|
| `id` | INTEGER PK | |
| `flow_id` | INTEGER FK→flows | |
| `started_at` | INTEGER NOT NULL | epoch ms |
| `duration_us` | INTEGER | microseconds |
| `status` | TEXT | `ok` \| `error` |
| `log_json` | TEXT | per-node trace |

### `screens` & `screen_widgets`
Dashboard layout. See [screens-dashboards.md](../30-technical-specs/screens-dashboards.md).

`screens`: `id`, `name`, `layout_json` (grid/positions), `is_responsive`.
`screen_widgets`: `id`, `screen_id` FK, `tag_id` FK, `widget_type`, `props_json`.

## Identity & security tables

### `users`, `roles`, `api_keys`
See [auth-rbac.md](../30-technical-specs/auth-rbac.md).

- **DATA-030** `users.password_hash` **MUST** be Argon2id. `source` ∈ `local|oidc|saml|ldap`.
- **DATA-031** `api_keys` stores only a hash; the plaintext key (`vt_sk_…`) is shown once at
  creation. `prefix` (e.g. `vt_sk_abc1`) enables identification without revealing the secret.
- **DATA-032** `roles.permissions_json` encodes per-screen / per-action grants for Custom roles.

### `audit_log`
Append-only, immutable. See [compliance-security.md](../30-technical-specs/compliance-security.md).

- **DATA-040** Rows **MUST NOT** be updatable or deletable (enforce via triggers + app layer).
- **DATA-041** In CFR Part 11 mode, `signature` holds the e-signature; records carry an integrity
  checksum chained to the prior row.

## Configuration tables

### `retention_tiers`
Mirrors `config.yaml` `retention.tiers`. See [config-reference.md](../30-technical-specs/config-reference.md).

| Column | Type | Notes |
|--------|------|-------|
| `name` | TEXT PK | `raw`, `hourly`, `daily`… |
| `keep_secs` | INTEGER | null = keep forever |
| `downsample_to` | TEXT | next tier name or null |
| `archive` | INTEGER | 1 = write to `archive_dir` before prune |

### `settings`
Key/value store (`key TEXT PK`, `value_json TEXT`) for singletons: SMTP config, web-push VAPID
keys, license state cache, hub config, compliance flags. Avoids schema churn for config blobs.

## Migrations

- **DATA-050** Use `PRAGMA user_version` as the monotonic schema version. On startup, run pending
  forward migrations in order inside a transaction.
- **DATA-051** Never rewrite history; additive columns + new tables only. Document each migration
  in code with the originating requirement ID.

## Backup interaction

- **DATA-060** Backups use the SQLite **online backup API** for a consistent snapshot while running;
  see [backup-restore.md](../30-technical-specs/backup-restore.md). `config.yaml` is bundled into the archive.

## Acceptance Criteria
- [ ] `DATA-001/003` Fresh start creates `data.db` in WAL mode with `schema_version` set.
- [ ] `DATA-004` All timestamps are epoch-ms UTC across every table.
- [ ] `DATA-011` Decode order endian→scale→threshold is verifiable for each `data_type`.
- [ ] `DATA-020` `samples` has a `(tag_id, ts_ms)` index; range queries use it (EXPLAIN QUERY PLAN).
- [ ] `DATA-031` Creating an API key returns the plaintext once; only the hash is stored.
- [ ] `DATA-040` Attempting to UPDATE/DELETE an `audit_log` row fails.
- [ ] `DATA-050` Re-running the binary on an existing DB applies only pending migrations.
