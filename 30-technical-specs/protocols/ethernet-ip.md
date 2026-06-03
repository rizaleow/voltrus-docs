---
title: EtherNet/IP Protocol Driver
status: stable
audience: claude-code
related:
  - ./00-protocol-abstraction.md
  - ../../10-architecture/data-model.md
  - ../config-reference.md
---

# EtherNet/IP Protocol Driver

> Reads Allen-Bradley ControlLogix / CompactLogix PLCs over CIP (EtherNet/IP) using
> tag-based symbolic addressing. An implementation of the
> [ProtocolDriver](./00-protocol-abstraction.md) contract.

> **Minimum tier:** Enterprise. Gated per
> [licensing-and-tiers.md](../../00-overview/licensing-and-tiers.md).

Suggested crate: [`rseip`](https://crates.io/crates/rseip) (Rust EtherNet/IP + CIP client) or a
**custom implementation** of CIP over the EtherNet/IP session/encapsulation layer if no
maintained crate fits. Registry key `ethernet_ip`; Cargo feature `ethernet_ip` (off by default —
[PROTO-021](./00-protocol-abstraction.md)).

## 1. Connection (CIP session)

- **EIP-001** The driver **MUST** connect to `address = "host:44818"` (EtherNet/IP TCP port
  `44818`), register a CIP session, and address the Logix CPU via a `cip_path` (default
  backplane/slot `1,0` → `"1,0"` meaning port 1, slot 0).

| `config_json` key | Default | Notes |
|-------------------|---------|-------|
| `cip_path` | `"1,0"` | route to CPU: `port,slot` (ControlLogix chassis) |
| `connected` | `true` | use a CIP Connected (Class 3) session vs unconnected |
| `rpi_ms` | `interval_ms` | requested packet interval for connected sessions |

## 2. Symbolic tag addressing

ControlLogix is **tag-based**: you read controller/program tags by name, not by register offset.

| Field | Values | Meaning |
|-------|--------|---------|
| `symbol` | string | Logix tag path, e.g. `Program:Main.LineSpeed` or `MyUDT.Member[2]` |
| `name` | string | Voltrus tag name |
| `data_type` | `Bool`/`Int16`/`Int32`/`Float32` | CIP `BOOL`/`INT`/`DINT`/`REAL` (coercion target) |
| `scale` | float | post-read multiplier |
| `unit` | string | display unit |

- **EIP-010** The driver **MUST** read by symbolic `symbol` path (CIP `Read Tag` service,
  `0x4C`). Array members and UDT member paths **MUST** be supported via bracket/dot syntax.
- **EIP-011** The CIP element data type **MUST** map to Voltrus `data_type` (BOOL→Bool,
  INT→Int16, DINT→Int32, REAL→Float32). CIP is **little-endian** on the wire; the driver decodes
  accordingly and normalizes the tag `endian` field. Decode order is **read → coerce → scale →
  threshold** (threshold downstream), per [DATA-011](../../10-architecture/data-model.md#tags).
- **EIP-012** The driver **SHOULD** batch reads using the CIP **Multiple Service Packet**
  (`0x0A`) to fetch many tags in one request, bounded by the connection size;
  `capabilities().max_batch` reflects this.

## 3. Writes

- **EIP-020** `write_tag` (CIP `Write Tag` service `0x4D`) is gated by
  [PROTO-030](./00-protocol-abstraction.md) (`writes_enabled`); the engineering value is un-scaled
  and encoded as the symbol's CIP type.

## 4. Configuration example

Configured via **Devices → Add Device** or `config.yaml`:

```yaml
devices:
  - name: ControlLogix L1
    protocol: ethernet_ip
    address: "192.168.1.70:44818"
    interval_ms: 500
    enabled: true
    writes_enabled: false
    config:
      cip_path: "1,0"
      connected: true
    tags:
      - name: Line_Speed
        symbol: "Program:Main.LineSpeed"
        data_type: Float32       # REAL
        unit: "m/min"
        warning_threshold: 120
        critical_threshold: 140
      - name: Part_Count
        symbol: "PartCount"
        data_type: Int32         # DINT
      - name: EStop_OK
        symbol: "Safety.EStopOK"
        data_type: Bool
```

## Acceptance Criteria
- [ ] `EIP-001` Driver registers a CIP session to `host:44818` and routes via `cip_path`.
- [ ] `EIP-010` Tags are read by symbolic path including array/UDT member syntax.
- [ ] `EIP-011` CIP types map to Voltrus `data_type`, decode little-endian, then scale; threshold downstream.
- [ ] `EIP-012` Multiple-Service-Packet batching reads many tags per request within connection limits.
- [ ] `EIP-020` Writes are gated by `writes_enabled` and encode the symbol's CIP type.
