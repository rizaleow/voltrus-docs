---
title: Deployment
status: stable
audience: claude-code
related:
  - ./licensing-activation.md
  - ./compliance-security.md
  - ./config-reference.md
  - ../40-cli/cli-reference.md
  - ../00-overview/licensing-and-tiers.md
  - ../GLOSSARY.md
---

# Deployment

> How to run Voltrus Core in production: as a Linux systemd service, a Windows service, or
> (optionally) a Docker container, plus the operational concerns specific to OT hosts —
> [EDR](../GLOSSARY.md#edr) exclusions for high-frequency SQLite writes, and hardware certification
> for edge devices down to a Raspberry Pi.

> **Minimum tier:** Free. Voltrus Core deploys and runs at the Free tier; licensed features follow
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md) once activated per
> [licensing-activation.md](./licensing-activation.md).

The deployable unit is a **single static binary** (see [CONVENTIONS.md](../CONVENTIONS.md)); Docker
is optional, never required. Suggested crates are deferred to
[tech-stack.md](../10-architecture/tech-stack.md).

## (a) Linux VPS — systemd

```bash
sudo cp deploy/voltrus.service /etc/systemd/system/voltrus.service
sudo systemctl daemon-reload
sudo systemctl enable voltrus
sudo systemctl start voltrus
sudo systemctl status voltrus
```

- **DEP-001** A `deploy/voltrus.service` unit **MUST** ship with the binary; installing it is a copy
  to `/etc/systemd/system/`, `daemon-reload`, `enable`, `start`.
- **DEP-002** The unit **MUST** run the single binary with a working directory holding `config.yaml`
  and `data.db`, and **SHOULD** set `Restart=on-failure`.

## (b) Windows — service wrapper

- **DEP-010** On Windows the binary **MUST** be installable as a service via `nssm` or `WinSW`
  (binary runs natively; the wrapper supplies service lifecycle, restart, and logging).

## (c) Docker (optional)

```dockerfile
FROM scratch
COPY voltrus /voltrus
COPY config.yaml /config.yaml
COPY static/ /static/
EXPOSE 3000
ENTRYPOINT ["/voltrus"]
```

- **DEP-020** A `FROM scratch` image **MAY** be provided, copying the binary, `config.yaml`, and
  static assets and exposing port `3000`. Docker is **optional** — the binary runs natively without
  it and that is the recommended path on OT hosts.

## (d) EDR compatibility — Origin v0.36.0

Voltrus's high-frequency SQLite writes (WAL churn) can trip
[EDR](../GLOSSARY.md#edr)/anti-virus heuristics. Voltrus generates the exclusion artifacts host
admins need. See [compliance-security.md](./compliance-security.md).

| CLI | API | Purpose |
|-----|-----|---------|
| `voltrus edr report` | `GET /api/v1/edr/report` | Diagnose EDR interference; list paths needing exclusion. |
| — | `GET /api/v1/edr/exclusions` | Machine-readable exclusion list. |
| `voltrus edr exclusions-ps1 > defender-exclusions.ps1` | `GET /api/v1/edr/exclusions/ps1` | PowerShell script adding Defender exclusions. |
| `voltrus edr gpo-guide` | `GET /api/v1/edr/gpo-guide` | Guide for rolling out exclusions via Group Policy. |

- **DEP-030** The server **MUST** expose `GET /api/v1/edr/report`, `/edr/exclusions`,
  `/edr/exclusions/ps1`, and `/edr/gpo-guide`, with matching CLI subcommands per
  [cli-reference.md](../40-cli/cli-reference.md).
- **DEP-031** Generated exclusions **MUST** cover the data directory (`data.db` and its WAL/SHM
  sidecars) and the binary, so EDR stops scanning every write.

## (e) Hardware certification & edge — Origin v0.38.0

| CLI | API | Purpose |
|-----|-----|---------|
| `voltrus hw report` | `GET /api/v1/hw/report` | Detected CPU/RAM/storage + suitability assessment. |
| `voltrus hw benchmark` | `GET /api/v1/hw/benchmark` | Local write/throughput benchmark vs tag budgets. |
| `voltrus hw compat-matrix` | `GET /api/v1/hw/compatibility-matrix` | The certified hardware matrix below. |
| `voltrus hw edge-deploy` | `GET /api/v1/hw/edge-deploy` | Apply edge-tuned settings (compression, intervals). |
| `voltrus hw rpi-quickstart` | — | Print the Raspberry Pi quickstart. |

- **DEP-040** The server **MUST** expose `GET /api/v1/hw/report`, `/hw/benchmark`,
  `/hw/compatibility-matrix`, and `/hw/edge-deploy`, with matching CLI subcommands.

### Certified hardware matrix

| Platform | CPU | RAM | Storage | Tiers | Max tags |
|----------|-----|-----|---------|-------|---------:|
| Raspberry Pi 4 4GB | 4× Cortex-A72 1.5 GHz | 4 GB | MicroSD A2 | Free / Starter | 1000 |
| Raspberry Pi 5 8GB | 4× Cortex-A76 2.4 GHz | 8 GB | NVMe HAT / MicroSD | Free / Starter / Pro | 5000 |
| Advantech UNO-2484G | 4× i7 1.7 GHz | — | M.2 SATA | Free / Starter / Pro | 8000 |
| Siemens SIMATIC IPC227E | 2× i3 3.0 GHz | 16 GB | NVMe | All tiers | 10000 |
| Generic Fanless PC | 2–4× i3/i5 | 8 GB | NVMe | Free / Starter / Pro | 8000 |
| Standard Server | 4+ cores | 16 GB | SSD | All tiers | 10000 |

- **DEP-041** `max tags` per platform **MUST** be treated as a guidance ceiling combined with the
  license-tier cap ([DATA-012](../10-architecture/data-model.md)); the effective limit is the lower
  of the two.

### Raspberry Pi quickstart

```bash
# 1. Flash Raspberry Pi OS Lite (64-bit) to an A2 MicroSD card and enable SSH
#    (touch /boot/ssh on the boot partition before first boot).

# 2. SSH in, then fetch and unpack the ARM64 build:
curl -L https://voltrus.id/dl/voltrus-arm64-latest.tar.gz -o voltrus.tar.gz
tar xzf voltrus.tar.gz
cd voltrus

# 3. Minimal edge config:
cat > config.yaml <<'EOF'
server:
  bind: 0.0.0.0:8080
storage:
  compression: true   # cut SD-card writes 50–100x (see SD card tip)
EOF

# 4. Apply edge-tuned settings, then start on :8080:
./voltrus hw edge-deploy
./voltrus
# → Voltrus on http://<pi-ip>:8080
```

- **DEP-042** `voltrus hw rpi-quickstart` **MUST** print these steps: flash Pi OS Lite 64-bit, enable
  SSH, fetch `voltrus-arm64-latest.tar.gz`, write `config.yaml`, run `voltrus hw edge-deploy`, and
  start the server on port `8080`.

> **SD card tip:** Use **A2-rated** MicroSD cards and enable storage **compression**, which reduces
> physical write volume by **50–100x** — critical for SD endurance under high-frequency sample
> writes. See [config-reference.md](./config-reference.md) for the `storage.compression` setting.

## Acceptance Criteria
- [ ] `DEP-001/002` `deploy/voltrus.service` installs via copy + daemon-reload + enable + start and restarts on failure.
- [ ] `DEP-010` The binary installs as a Windows service via nssm/WinSW.
- [ ] `DEP-020` An optional `FROM scratch` image builds, exposing `3000`; native run needs no Docker.
- [ ] `DEP-030/031` `/api/v1/edr/report|exclusions|exclusions/ps1|gpo-guide` and `voltrus edr` subcommands work; exclusions cover `data.db` + WAL/SHM + binary.
- [ ] `DEP-040` `/api/v1/hw/report|benchmark|compatibility-matrix|edge-deploy` and `voltrus hw` subcommands work.
- [ ] `DEP-041` Effective max-tag limit is the lower of platform ceiling and license tier cap.
- [ ] `DEP-042` `voltrus hw rpi-quickstart` prints the full Pi flow ending on `:8080`, advising A2 cards + compression.
