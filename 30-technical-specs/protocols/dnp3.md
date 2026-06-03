---
title: DNP3 Protocol Driver
status: stable
audience: claude-code
related:
  - ./00-protocol-abstraction.md
  - ../../10-architecture/data-model.md
  - ../config-reference.md
---

# DNP3 Protocol Driver

> IEEE 1815 (DNP3) master polling utility/SCADA outstations (electric, water/wastewater). Maps
> DNP3 points to Tags. An implementation of the
> [ProtocolDriver](./00-protocol-abstraction.md) contract.

> **Minimum tier:** Enterprise. Gated per
> [licensing-and-tiers.md](../../00-overview/licensing-and-tiers.md).

Suggested crate: [`dnp3`](https://crates.io/crates/dnp3) (the official Step Function I/O Rust
implementation; `features = ["tokio"]`). Registry key `dnp3`; Cargo feature `dnp3` (off by
default — [PROTO-021](./00-protocol-abstraction.md)). Voltrus acts as the **master**; the field
device is the **outstation**.

## 1. Link/transport layer

- **DNP3-001** The driver **MUST** support DNP3 over TCP (`address = "host:20000"`, default port
  `20000`). Serial DNP3 **MAY** be supported via `config_json` (`/dev/tty…` + serial params).

| `config_json` key | Default | Notes |
|-------------------|---------|-------|
| `master_address` | `1` | DNP3 source (master) link address |
| `outstation_address` | required | DNP3 destination link address |
| `integrity_poll_secs` | `300` | Class 0 integrity poll period (DNP3-020) |
| `event_poll_secs` | `5` | Class 1/2/3 event poll period |
| `unsolicited` | `false` | accept unsolicited responses (push) |

## 2. Points / objects → tags

DNP3 organizes data into typed **objects** addressed by **group/variation/index**. Voltrus maps
each point to a Tag:

| DNP3 object type | `point_type` | Access | Voltrus `data_type` |
|------------------|--------------|--------|---------------------|
| Binary Input | `binary_input` | R | `Bool` |
| Binary Output / Status (CROB) | `binary_output` | R/W | `Bool` |
| Analog Input | `analog_input` | R | `Float32`/`Int32` |
| Analog Output | `analog_output` | R/W | `Float32`/`Int32` |
| Counter | `counter` | R | `Int32` |

| Field | Values | Meaning |
|-------|--------|---------|
| `point_type` | see table | DNP3 object group family |
| `index` | integer | point index within the type |
| `name` | string | Voltrus tag name |
| `data_type` | `Bool`/`Int32`/`Float32` | coercion target |
| `scale` | float | post-read multiplier |
| `unit` | string | display unit |

- **DNP3-010** The driver **MUST** map `(point_type, index)` → tag and decode each point's value;
  the DNP3 quality/flags byte **MUST** map to `Quality` (online/good → `Good`, restart/comm-lost →
  `Bad`, etc.). Decode order is **read → coerce → scale → threshold** (threshold downstream), per
  [DATA-011](../../10-architecture/data-model.md#tags).

## 3. Polling model

- **DNP3-020** The driver **MUST** issue a periodic **integrity poll** (Class 0, every
  `integrity_poll_secs`) to refresh all static point values, and **SHOULD** poll Class 1/2/3
  **events** every `event_poll_secs` to capture change events between integrity polls.
- **DNP3-021** When `unsolicited: true`, the master **MUST** enable and accept unsolicited
  responses; `capabilities().supports_subscribe` is then `true`. `read_tags` returns the last
  known value per point (cached), consistent with [PROTO-010](./00-protocol-abstraction.md).

## 4. Writes (controls)

- **DNP3-030** `write_tag` issues a **CROB** (binary output, `g12v1`) or **analog output block**
  (`g41`) and is gated by [PROTO-030](./00-protocol-abstraction.md) (`writes_enabled`).
  `binary_input`/`analog_input`/`counter` points are read-only and **MUST** return
  `DriverError::WriteUnsupported`.

## 5. Configuration example

Configured via **Devices → Add Device** or `config.yaml`:

```yaml
devices:
  - name: Substation RTU
    protocol: dnp3
    address: "10.0.5.20:20000"
    interval_ms: 1000
    enabled: true
    writes_enabled: false
    config:
      master_address: 1
      outstation_address: 1024
      integrity_poll_secs: 300
      event_poll_secs: 5
      unsolicited: false
    tags:
      - name: Feeder_Voltage
        point_type: analog_input
        index: 0
        data_type: Float32
        scale: 0.1
        unit: "kV"
        warning_threshold: 13.2
        critical_threshold: 13.8
      - name: Breaker_Closed
        point_type: binary_input
        index: 3
        data_type: Bool
      - name: Energy_kWh
        point_type: counter
        index: 0
        data_type: Int32
        unit: "kWh"
```

## Acceptance Criteria
- [ ] `DNP3-001` Driver connects as master to an outstation over TCP with configured link addresses.
- [ ] `DNP3-010` `(point_type, index)` maps to a tag; DNP3 flags map to `Quality`; values scale before the pipeline.
- [ ] `DNP3-020` Integrity (Class 0) polls run on schedule and refresh all static points.
- [ ] `DNP3-021` With `unsolicited: true`, unsolicited responses are accepted and update cached values.
- [ ] `DNP3-030` Writes issue CROB/analog-output and are gated by `writes_enabled`; input/counter points return `WriteUnsupported`.
