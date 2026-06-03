---
title: Backup & Restore
status: stable
audience: claude-code
related:
  - ../10-architecture/data-model.md
  - ../40-cli/cli-reference.md
  - ../00-overview/licensing-and-tiers.md
  - ../GLOSSARY.md
---

# Backup & Restore

> Consistent, single-archive backup and restore of a Voltrus Core deployment. A backup captures the
> embedded SQLite database (via the SQLite online backup API, so it is safe while running) plus the
> active `config.yaml`, in one portable `.tar.gz`.

> **Minimum tier:** Starter. Backup and restore are available from Starter upward; see
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md).

Suggested crates are deferred to [tech-stack.md](../10-architecture/tech-stack.md).

## 1. Backup

```bash
./voltrus backup
# → voltrus-backup-20260603-142530.tar.gz
```

- **BKP-001** `./voltrus backup` **MUST** produce a single gzip-compressed tar archive named
  `voltrus-backup-YYYYMMDD-HHMMSS.tar.gz` (local-time stamp, zero-padded).
- **BKP-002** The database snapshot **MUST** be taken via the SQLite **online backup API** so the
  copy is transactionally consistent while the server keeps running, per
  [DATA-060](../10-architecture/data-model.md). A raw file copy of a live WAL database is **NOT**
  acceptable.
- **BKP-003** The archive **MUST** contain the consistent SQLite snapshot and the active
  `config.yaml`, and nothing that would leak beyond a redeployable backup (WAL/SHM sidecars are
  folded into the snapshot, not shipped raw).

Archive layout:

```text
voltrus-backup-20260603-142530.tar.gz
├── data.db        # consistent online-backup snapshot
└── config.yaml    # active configuration at backup time
```

## 2. Restore

```bash
./voltrus restore voltrus-backup-20260603-142530.tar.gz
./voltrus restore <FILE> --force
./voltrus restore <FILE> --config /etc/voltrus/config.yaml
```

| Flag | Purpose |
|------|---------|
| `--force` | Skip the interactive confirmation prompt (for automation). |
| `--config /path` | Restore (and read) using a custom config path instead of the default. |

- **BKP-010** Before overwriting any existing data, `./voltrus restore <FILE>` **MUST** first create
  an automatic **pre-restore backup** (a normal [BKP-001](#1-backup) archive) of the current state,
  so a restore is always reversible.
- **BKP-011** Restore **MUST** prompt for confirmation by default and proceed without prompting only
  when `--force` is given.
- **BKP-012** Restore **MUST** validate the archive (expected members, SQLite integrity check) before
  replacing live files; on a corrupt or incomplete archive it **MUST** abort and leave the running
  deployment untouched.
- **BKP-013** `--config /path` **MUST** direct both the pre-restore backup and the restored
  `config.yaml` to the specified path rather than the default location.
- **BKP-014** The `backup` and `restore` subcommands are part of the CLI surface; see
  [cli-reference.md](../40-cli/cli-reference.md).

## Acceptance Criteria
- [ ] `BKP-001` `./voltrus backup` emits `voltrus-backup-YYYYMMDD-HHMMSS.tar.gz`.
- [ ] `BKP-002` The DB snapshot uses the SQLite online backup API and is consistent under load.
- [ ] `BKP-003` The archive contains exactly the SQLite snapshot and `config.yaml`.
- [ ] `BKP-010` `restore` auto-creates a pre-restore backup before overwriting.
- [ ] `BKP-011` `restore` confirms by default; `--force` skips confirmation.
- [ ] `BKP-012` A corrupt/incomplete archive aborts restore, leaving the deployment intact.
- [ ] `BKP-013` `--config /path` redirects pre-restore backup and restored config to that path.
