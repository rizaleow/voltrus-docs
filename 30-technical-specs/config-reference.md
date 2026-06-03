---
title: Configuration Reference
status: stable
audience: claude-code
related:
  - ../10-architecture/data-model.md
  - ./auth-rbac.md
  - ./compliance-security.md
  - ./multisite-hub.md
  - ../40-cli/cli-reference.md
---

# Configuration Reference

> The full `config.yaml` schema for Voltrus Core: server, storage, retention, auth, and
> integration blocks. Devices, Tags, Screens, and Flows are **not** in this file — they live in
> SQLite and are managed via the web UI or [config export/import](#git-friendly-config). This file
> covers everything that is static, file-based, and ideally version-controlled.

Suggested crates: `serde` + `serde_yaml` for parsing, `figment` or hand-rolled env overlay for
layering. Defer the final choice to [tech-stack.md](../10-architecture/tech-stack.md).

## Loading model

- **CFG-001** Voltrus Core **MUST** load a single YAML file named `config.yaml` from the working
  directory, or from the path given by `--config <path>` / the `VOLTRUS_CONFIG` env var.
- **CFG-002** The loader **MUST** validate the parsed config against the schema below and **MUST**
  refuse to start (non-zero exit, clear error) on an unknown top-level key or a missing required key.
- **CFG-003** Any scalar value **MAY** be overridden by an environment variable named
  `VOLTRUS_<UPPER_SNAKE_KEY>` (e.g. `VOLTRUS_SERVER_PORT=8080`). Env overrides win over file values.
- **CFG-004** Secrets (`auth_secret`, SMTP password, VAPID private key) **SHOULD** be supplied via
  env var or a `${ENV_VAR}` interpolation rather than committed in plaintext.

## Core keys

| Key | Required | Type | Default | Description |
|-----|----------|------|---------|-------------|
| `server_port` | **yes** | int | — | HTTP port for the web UI, REST API, and SSE stream. |
| `db_path` | **yes** | string | — | Filesystem path to the embedded SQLite database. See [data-model.md](../10-architecture/data-model.md). |
| `persist_interval_secs` | **yes** | int | `5` | How often live in-memory Tag values are flushed to `samples`. See [GLOSSARY: Persist interval](../GLOSSARY.md#persist-interval). |
| `auth_secret` | no | string | random per-boot | JWT signing secret. If omitted, tokens are invalidated on restart. See [auth-rbac.md](./auth-rbac.md). |
| `retention` | no | block | disabled | Retention / downsampling policy. See [retention](#retention). |
| `cors` | no | block | none | CORS allow-list for the REST API. See [cors](#cors). |
| `smtp` | no | block | disabled | Outbound mail for alarm notifications. See [smtp](#smtp). |
| `web_push` | no | block | disabled | Browser push (VAPID) for alarm notifications. See [web_push](#web_push). |
| `auth` | no | block | local-only | External identity providers (OIDC/SAML/LDAP). See [auth](#auth). |
| `compliance` | no | block | off | Compliance/audit mode flags. See [compliance](#compliance). |
| `hub` | no | block | off | Multi-site aggregation. See [hub](#hub). |

- **CFG-010** `persist_interval_secs` **MUST** be a positive integer; `0` is invalid.
- **CFG-011** `db_path`'s parent directory **MUST** be writable; the file is auto-created on first boot.

### Minimal example

```yaml
server_port: 3000
db_path: "data.db"
persist_interval_secs: 5
auth_secret: "change-me"
```

### Full example (with retention tiers)

```yaml
server_port: 3000
db_path: "data.db"
persist_interval_secs: 5
auth_secret: "change-me"
retention:
  enabled: true
  run_interval_secs: 21600
  archive_dir: "./archive"
  tiers:
    - {name: raw, keep: 604800, downsample_to: hourly, archive: true}
    - {name: hourly, keep: 7776000, downsample_to: daily}
    - {name: daily, keep: null}
```

## retention

Maps to the [`retention_tiers`](../10-architecture/data-model.md#retention_tiers) table.

| Key | Required | Type | Default | Description |
|-----|----------|------|---------|-------------|
| `retention.enabled` | no | bool | `false` | Master switch for downsampling and pruning. |
| `retention.run_interval_secs` | no | int | `21600` | How often the retention worker runs (default 6h). |
| `retention.archive_dir` | no | string | none | Directory where tiers with `archive: true` are written before prune. |
| `retention.tiers` | no | list | `[]` | Ordered tier definitions (coarsest last). |

Each entry in `retention.tiers`:

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `name` | **yes** | string | Tier name (`raw`, `hourly`, `daily`…). `raw` is where the persister writes. |
| `keep` | **yes** | int \| null | Seconds to retain Samples in this tier; `null` = keep forever. |
| `downsample_to` | no | string | Next tier name to aggregate into; omit on the coarsest tier. |
| `archive` | no | bool | If `true`, expiring Samples are exported to `archive_dir` before prune. |

- **CFG-020** Every `downsample_to` value **MUST** name another tier in the same list. A reference
  to a missing tier is a config error (**CFG-002**).
- **CFG-021** Exactly one tier **SHOULD** be named `raw`; it is the target of the live persister.
- **CFG-022** When `archive: true` but `archive_dir` is unset, the loader **MUST** reject the config.

## cors

| Key | Required | Type | Default | Description |
|-----|----------|------|---------|-------------|
| `cors.allowed_origins` | no | list[string] | `[]` | Origins permitted to call the REST API / SSE from a browser. `["*"]` allows any. |

- **CFG-030** When `cors.allowed_origins` is empty, cross-origin browser requests **MUST** be
  rejected. See [rest-api.md](./rest-api.md).

```yaml
cors:
  allowed_origins:
    - "https://dashboard.example.com"
    - "http://localhost:5173"
```

## smtp

Outbound SMTP for alarm email. Persisted into the [`settings`](../10-architecture/data-model.md#settings)
table when set in the UI; the file block is the bootstrap default.

| Key | Required | Type | Description |
|-----|----------|------|-------------|
| `smtp.host` | **yes** | string | SMTP server hostname. |
| `smtp.port` | **yes** | int | SMTP port (e.g. `587`, `465`, `25`). |
| `smtp.username` | no | string | Auth user. |
| `smtp.password` | no | string | Auth password; prefer `${SMTP_PASSWORD}`. |
| `smtp.from` | **yes** | string | Envelope/from address. |
| `smtp.tls` | no | string | `starttls` \| `tls` \| `none` (default `starttls`). |

```yaml
smtp:
  host: "smtp.example.com"
  port: 587
  username: "alerts@example.com"
  password: "${SMTP_PASSWORD}"
  from: "Voltrus <alerts@example.com>"
  tls: starttls
```

## web_push

Browser push notifications via VAPID. See [notifications-alarms.md](./notifications-alarms.md).

| Key | Required | Type | Description |
|-----|----------|------|-------------|
| `web_push.vapid_subject` | **yes** | string | Contact URI (`mailto:` or `https:`) for the push service. |
| `web_push.vapid_public` | **yes** | string | VAPID public key (base64url). |
| `web_push.vapid_private` | **yes** | string | VAPID private key (base64url); prefer `${VAPID_PRIVATE}`. |

```yaml
web_push:
  vapid_subject: "mailto:ops@example.com"
  vapid_public: "BPx...public..."
  vapid_private: "${VAPID_PRIVATE}"
```

## auth

External identity providers layered on top of local users. Full role/permission semantics live in
[auth-rbac.md](./auth-rbac.md); this block only configures the provider connections.

| Key | Required | Type | Description |
|-----|----------|------|-------------|
| `auth.jwt.issuer` | no | string | Issuer claim for self-issued tokens. |
| `auth.jwt.ttl_secs` | no | int | Access-token lifetime (default `3600`). |
| `auth.oidc.issuer_url` | no | string | OIDC discovery base URL. |
| `auth.oidc.client_id` | no | string | OIDC client id. |
| `auth.oidc.client_secret` | no | string | OIDC client secret; prefer env interpolation. |
| `auth.saml.metadata_url` | no | string | SAML IdP metadata URL. |
| `auth.ldap.url` | no | string | LDAP/LDAPS URL. |
| `auth.ldap.base_dn` | no | string | Search base DN. |
| `auth.ldap.bind_dn` | no | string | Service bind DN. |
| `auth.ldap.bind_password` | no | string | Service bind password. |

- **CFG-040** When no `auth.oidc`/`auth.saml`/`auth.ldap` is configured, only local users
  authenticate. External providers **MUST** map to a Voltrus [RBAC](../GLOSSARY.md#rbac) role on login.

```yaml
auth:
  jwt:
    issuer: "voltrus"
    ttl_secs: 3600
  oidc:
    issuer_url: "https://login.example.com"
    client_id: "voltrus"
    client_secret: "${OIDC_SECRET}"
```

## compliance

Audit/compliance mode flags. Semantics in [compliance-security.md](./compliance-security.md).

| Key | Required | Type | Default | Description |
|-----|----------|------|---------|-------------|
| `compliance.mode` | no | string | `off` | `off` \| `cfr_part_11` \| `iec_62443`. |
| `compliance.require_esignature` | no | bool | `false` | Require e-signature on mutating actions. |
| `compliance.audit_chain` | no | bool | `false` | Chain audit rows with an integrity checksum. |

```yaml
compliance:
  mode: cfr_part_11
  require_esignature: true
  audit_chain: true
```

## hub

Multi-site aggregation. Semantics in [multisite-hub.md](./multisite-hub.md).

| Key | Required | Type | Description |
|-----|----------|------|-------------|
| `hub.role` | no | string | `none` \| `hub` \| `edge`. |
| `hub.remotes` | no | list | When `role: hub`, the remote edge instances to aggregate via SSE. |

Each `hub.remotes` entry: `name` (string), `url` (string), `api_key` (string, prefer env).

```yaml
hub:
  role: hub
  remotes:
    - {name: "site-a", url: "https://site-a:3000", api_key: "${SITE_A_KEY}"}
    - {name: "site-b", url: "https://site-b:3000", api_key: "${SITE_B_KEY}"}
```

## Devices are not in config.yaml

- **CFG-050** Devices, Tags, Screens, and Flows **MUST NOT** be configured in `config.yaml`; they
  are runtime entities in SQLite, created and edited through the web UI or the REST API. `config.yaml`
  is reserved for static, process-level settings. To version-control device configuration, use
  [config export/import](#git-friendly-config).

## Git-friendly config

To make runtime entities version-controllable, Voltrus exports them to a directory of YAML files.

- **CFG-060** `./voltrus config export <dir>` **MUST** serialize runtime entities into per-type
  subdirectories under `<dir>`, one YAML file per entity:

  | Subdir | Source table |
  |--------|--------------|
  | `devices/` | [`devices`](../10-architecture/data-model.md#devices) + their `tags` |
  | `metrics/` | Tag/metric definitions |
  | `dashboards/` | [`screens`](../10-architecture/data-model.md#screens-screen_widgets) + `screen_widgets` |
  | `flows/` | [`flows`](../10-architecture/data-model.md#flows-flow_runs) (`definition_json` as YAML) |

- **CFG-061** The exported tree **SHOULD** be initialized and committed as a git repo so changes
  are reviewable:

  ```bash
  ./voltrus config export ./config-repo
  cd ./config-repo
  git init && git add . && git commit -m "initial voltrus config"
  ```

- **CFG-062** `./voltrus config validate <dir>` **MUST** check the exported tree for schema errors
  and dangling references (e.g. a widget binding a missing tag) without touching the database.
- **CFG-063** `./voltrus config import <dir>` **MUST** apply the YAML tree to SQLite transactionally
  (all-or-nothing) and **MUST** run `validate` first. See [cli-reference.md](../40-cli/cli-reference.md).

## Acceptance Criteria
- [ ] `CFG-001` Config loads from `config.yaml`, `--config`, and `VOLTRUS_CONFIG` in that precedence.
- [ ] `CFG-002` Unknown top-level key or missing required key causes a non-zero exit with a clear message.
- [ ] `CFG-003` `VOLTRUS_SERVER_PORT` overrides the file's `server_port`.
- [ ] `CFG-010` `persist_interval_secs: 0` is rejected as invalid.
- [ ] `CFG-020` A `downsample_to` pointing at an undefined tier is rejected.
- [ ] `CFG-022` `archive: true` without `archive_dir` is rejected.
- [ ] `CFG-030` With empty `cors.allowed_origins`, a cross-origin browser request is rejected.
- [ ] `CFG-050` Attempting to declare a device in `config.yaml` is rejected (devices are UI/DB only).
- [ ] `CFG-060` `config export` produces `devices/ metrics/ dashboards/ flows/` YAML subdirs.
- [ ] `CFG-062` `config validate` flags a widget binding a non-existent tag.
- [ ] `CFG-063` `config import` of an invalid tree aborts without partial writes.
