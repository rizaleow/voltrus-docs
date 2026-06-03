---
title: Siemens S7 Protocol Driver
status: stable
audience: claude-code
related:
  - ./00-protocol-abstraction.md
  - ../../10-architecture/data-model.md
  - ../config-reference.md
---

# Siemens S7 Protocol Driver

> Polls Siemens S7-300/400/1200/1500 PLCs over ISO-on-TCP (S7comm). An implementation of the
> [ProtocolDriver](./00-protocol-abstraction.md) contract.

> **Minimum tier:** Enterprise. Gated per
> [licensing-and-tiers.md](../../00-overview/licensing-and-tiers.md).

Suggested crate: [`s7-client`](https://crates.io/crates/s7-client) or a thin **custom
implementation** of the S7comm/COTP framing over `tokio` TCP if no maintained crate fits.
Registry key `s7`; Cargo feature `s7` (off by default — [PROTO-021](./00-protocol-abstraction.md)).

## 1. Connection (ISO-on-TCP, rack/slot)

- **S7-001** The driver **MUST** connect over ISO-on-TCP (TCP port `102`) using
  `address = "host:102"` and a `rack`/`slot` pair in `config_json` that addresses the CPU.

| `config_json` key | Default | Notes |
|-------------------|---------|-------|
| `rack` | `0` | hardware rack number |
| `slot` | by family | S7-300/400 commonly `2`; S7-1200/1500 commonly `1` |
| `pdu_size` | `480` | negotiated max PDU; driver uses the negotiated minimum |
| `family` | `s7_1500` | `s7_300`/`s7_400`/`s7_1200`/`s7_1500` (selects defaults/quirks) |

- **S7-002** For S7-1200/1500, the PLC's **optimized block access** must be **off** for DB tags
  addressed by absolute offset; the spec **MUST** document this requirement (note it in the Web UI
  add-device help). Standard (non-optimized) DBs use stable byte offsets.

## 2. Memory areas → tags

S7 addresses a memory **area**, a byte **offset**, and (for booleans) a bit. The `area` field selects:

| `area` | Meaning | Access | Address form |
|--------|---------|--------|--------------|
| `DB` | Data Block | R/W | `db_number` + `byte` (+ `bit`) |
| `M` | Merker / flag memory | R/W | `byte` (+ `bit`) |
| `I` | Process input image | R | `byte` (+ `bit`) |
| `Q` | Process output image | R/W | `byte` (+ `bit`) |

| Field | Values | Meaning |
|-------|--------|---------|
| `area` | `DB`/`M`/`I`/`Q` | memory area |
| `db_number` | integer | required when `area: DB` |
| `byte` | integer | byte offset within the area/DB |
| `bit` | `0`–`7` | required for `data_type: Bool` |
| `data_type` | `Bool`/`Int16`/`Uint16`/`Int32`/`Float32` | S7 `BOOL`/`INT`/`WORD`/`DINT`/`REAL` |
| `scale` | float | post-read multiplier |
| `unit` | string | display unit |

- **S7-010** S7 is **big-endian** on the wire; the driver **MUST** decode multi-byte values as
  big-endian regardless of a tag's `endian` field (`endian` is accepted but normalized to `Big`).
- **S7-011** Decode order is **read area → big-endian decode → scale → threshold** (threshold
  downstream), per [DATA-011](../../10-architecture/data-model.md#tags) and
  [MB-014](./modbus.md).
- **S7-012** The driver **SHOULD** group reads in the same area/DB into a single multi-variable
  read (S7 `ReadVar`) bounded by the negotiated PDU size; `capabilities().max_batch` reflects this.

## 3. Writes

- **S7-020** `write_tag` (S7 `WriteVar`) is gated by [PROTO-030](./00-protocol-abstraction.md)
  (`writes_enabled`). `area: I` tags are read-only and **MUST** return
  `DriverError::WriteUnsupported`.

## 4. Configuration example

Configured via **Devices → Add Device** or `config.yaml`:

```yaml
devices:
  - name: Packaging PLC
    protocol: s7
    address: "192.168.1.60:102"
    interval_ms: 500
    enabled: true
    writes_enabled: false
    config:
      family: s7_1500
      rack: 0
      slot: 1
    tags:
      - name: Line_Speed
        area: DB
        db_number: 10
        byte: 0
        data_type: Float32      # REAL
        unit: "m/min"
        warning_threshold: 120
        critical_threshold: 140
      - name: Motor_Run
        area: Q
        byte: 4
        bit: 0
        data_type: Bool
      - name: Batch_Count
        area: DB
        db_number: 10
        byte: 8
        data_type: Int32        # DINT
```

## Acceptance Criteria
- [ ] `S7-001` Driver connects over ISO-on-TCP with configured rack/slot for each S7 family.
- [ ] `S7-002` DB-by-offset access documents the non-optimized block-access requirement for S7-1200/1500.
- [ ] `S7-010/011` Multi-byte values decode big-endian then scale; threshold is evaluated downstream.
- [ ] `S7-012` Same-area reads coalesce into a multi-variable read within PDU limits.
- [ ] `S7-020` Writes are gated by `writes_enabled`; `area: I` writes return `WriteUnsupported`.
