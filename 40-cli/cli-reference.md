---
title: CLI Reference
status: stable
audience: claude-code
related:
  - ../20-product-specs/core-scada.md
  - ../30-technical-specs/licensing-activation.md
  - ../30-technical-specs/backup-restore.md
  - ../30-technical-specs/deployment.md
  - ../30-technical-specs/rest-api.md
---

# CLI Reference

> The full command-line surface of the `voltrus` binary. Running with no subcommand starts the
> server (the default). Built with `clap` (defer to [tech-stack.md](../10-architecture/tech-stack.md)).
> Examples use `./voltrus` as in the original; both `./voltrus` and `voltrus` on `PATH` are valid.

> **Tier:** the CLI itself is unrestricted; individual subcommands respect feature tier gating per
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md).

## Command surface

| Command | Description | Spec |
|---------|-------------|------|
| `./voltrus` | Start the server (default; serves web UI on port 3000) | [core-scada.md](../20-product-specs/core-scada.md) |
| `./voltrus backup` | Create a consistent backup archive | [backup-restore.md](../30-technical-specs/backup-restore.md) |
| `./voltrus restore <FILE>` | Restore from an archive (`--force`, `--config`) | [backup-restore.md](../30-technical-specs/backup-restore.md) |
| `./voltrus config export <DIR>` | Export config to git-friendly YAML (`devices/ metrics/ dashboards/ flows/`) | [config-reference.md](../30-technical-specs/config-reference.md) |
| `./voltrus config import <DIR>` | Import config from a YAML directory | [config-reference.md](../30-technical-specs/config-reference.md) |
| `./voltrus config validate <DIR>` | Dry-run validation of a config directory | [config-reference.md](../30-technical-specs/config-reference.md) |
| `./voltrus discover --range <CIDR> --port 502` | Scan a subnet for Modbus devices | [modbus.md](../30-technical-specs/protocols/modbus.md) |
| `./voltrus --generate-request <KEY>` | Produce an offline license request file | [licensing-activation.md](../30-technical-specs/licensing-activation.md) |
| `./voltrus --import-activation <PATH>` | Import an activation response file | [licensing-activation.md](../30-technical-specs/licensing-activation.md) |
| `./voltrus --online-activate <KEY>` | Activate online with a license key | [licensing-activation.md](../30-technical-specs/licensing-activation.md) |
| `./voltrus --license-status` | Print license/tier status (exit 1 if invalid) | [licensing-activation.md](../30-technical-specs/licensing-activation.md) |
| `./voltrus --reset-admin-password` | Reset the local admin password | [auth-rbac.md](../30-technical-specs/auth-rbac.md) |
| `./voltrus --dump-openapi` | Print the OpenAPI 3.1 document | [rest-api.md](../30-technical-specs/rest-api.md) |
| `voltrus edr report\|exclusions\|exclusions-ps1\|gpo-guide` | EDR exclusion tooling | [deployment.md](../30-technical-specs/deployment.md) |
| `voltrus hw report\|benchmark\|compat-matrix\|edge-deploy\|rpi-quickstart` | Hardware reporting & edge deploy | [deployment.md](../30-technical-specs/deployment.md) |
| `voltrus egress list\|run <ID>` | List / run scheduled data exports | [bi-integration.md](../30-technical-specs/bi-integration.md) |
| `./voltrus --help` | Print help | — |

## Requirements

- **CLI-001** Invoking `voltrus` with **no subcommand** **MUST** start the server (default behavior).
- **CLI-002** `restore <FILE>` **MUST** accept `--force` (overwrite existing data) and `--config`
  (also restore bundled `config.yaml`); see [backup-restore.md](../30-technical-specs/backup-restore.md).
- **CLI-003** `config export <DIR>` **MUST** emit a git-friendly tree
  (`devices/`, `metrics/`, `dashboards/`, `flows/`) of YAML; `import` and `validate` consume it.
- **CLI-004** `config validate <DIR>` **MUST** be a **dry run** — it **MUST NOT** mutate any state and
  **MUST** exit non-zero on validation failure.
- **CLI-005** `discover` **MUST** scan the given `--range <CIDR>` for Modbus on `--port` (default
  502) and **MUST** complete within the documented discovery timeout budget
  ([modbus.md](../30-technical-specs/protocols/modbus.md)).
- **CLI-006** The offline activation trio `--generate-request` / `--import-activation` /
  `--online-activate` **MUST** work air-gapped for the first two; see
  [licensing-activation.md](../30-technical-specs/licensing-activation.md).
- **CLI-007** `--license-status` **MUST** exit `1` when the license is invalid/expired and `0` when
  valid (machine-checkable in scripts).
- **CLI-008** `--dump-openapi` **MUST** print a valid OpenAPI 3.1 document to stdout and exit `0`
  without starting the server; see [rest-api.md](../30-technical-specs/rest-api.md).
- **CLI-009** `edr`, `hw`, and `egress` subcommands **MUST** be grouped (subcommand verbs as shown)
  and **MUST** be runnable without starting the server.

## Example invocations

```bash
# Start the server (default)
./voltrus

# Back up, then restore over an existing install including config
./voltrus backup
./voltrus restore voltrus-2026-06-03.vbak --force --config

# Round-trip config as code
./voltrus config export ./cfg
./voltrus config validate ./cfg && ./voltrus config import ./cfg

# Find Modbus devices on a /24
./voltrus discover --range 192.168.1.0/24 --port 502

# Air-gapped license flow
./voltrus --generate-request VLT-XXXX-XXXX > request.json
# (carry request.json out, bring back activation.lic)
./voltrus --import-activation ./activation.lic
./voltrus --license-status   # exit 0 if valid

# Ops
voltrus edr exclusions-ps1 > exclude.ps1
voltrus hw rpi-quickstart
voltrus egress list
voltrus egress run 3
```

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Failure (e.g. invalid license for `--license-status`, failed `config validate`) |
| `2` | Usage error (bad arguments; clap default) |

- **CLI-010** Exit codes **MUST** follow the table above; success is `0`, operational failure is
  `1`, argument/usage errors are `2`.

## Acceptance Criteria
- [ ] `CLI-001` Bare `./voltrus` starts the server on port 3000.
- [ ] `CLI-002` `restore --force --config` overwrites data and restores `config.yaml`.
- [ ] `CLI-003` `config export` produces `devices/ metrics/ dashboards/ flows/` YAML that round-trips through `import`.
- [ ] `CLI-004` `config validate` mutates nothing and exits non-zero on bad config.
- [ ] `CLI-005` `discover --range <CIDR> --port 502` lists reachable Modbus devices within budget.
- [ ] `CLI-006` Offline activation (`--generate-request` → `--import-activation`) succeeds with no internet.
- [ ] `CLI-007` `--license-status` exits 1 when invalid, 0 when valid.
- [ ] `CLI-008` `--dump-openapi` emits a valid OpenAPI 3.1 doc and does not start the server.
- [ ] `CLI-010` Exit codes 0/1/2 match the documented meanings.
