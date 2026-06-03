---
title: BACnet Protocol Driver
status: stable
audience: claude-code
related:
  - ./00-protocol-abstraction.md
  - ../../10-architecture/data-model.md
  - ../config-reference.md
---

# BACnet Protocol Driver

> BACnet/IP client for building automation: reads object properties (AI/AO/BI/BV…) as Tags and
> discovers devices via Who-Is/I-Am. An implementation of the
> [ProtocolDriver](./00-protocol-abstraction.md) contract.

> **Minimum tier:** Enterprise. Gated per
> [licensing-and-tiers.md](../../00-overview/licensing-and-tiers.md).

Suggested crate: [`bacnet-rs`](https://crates.io/crates/bacnet-rs) or a **custom implementation**
of BACnet/IP (BVLL/NPDU/APDU over UDP) if no maintained crate fits. Registry key `bacnet`; Cargo
feature `bacnet` (off by default — [PROTO-021](./00-protocol-abstraction.md)).

## 1. Connection (BACnet/IP)

- **BAC-001** The driver **MUST** speak BACnet/IP over UDP (`address = "host:47808"`, default
  port `0xBAC0 = 47808`). A device is addressed by its BACnet **device instance** number.

| `config_json` key | Default | Notes |
|-------------------|---------|-------|
| `device_instance` | required | BACnet device object instance (0–4194302) |
| `local_port` | `47808` | local UDP bind port |
| `bbmd` | none | BBMD address for foreign-device registration across subnets |
| `segmentation` | `both` | APDU segmentation support |

## 2. Object/property → tags

BACnet data lives in **objects** addressed by `(object_type, instance)`, read via a property
(usually `present-value`):

| BACnet object | `object_type` | Access | Voltrus `data_type` |
|---------------|---------------|--------|---------------------|
| Analog Input | `AI` | R | `Float32` |
| Analog Output | `AO` | R/W | `Float32` |
| Analog Value | `AV` | R/W | `Float32` |
| Binary Input | `BI` | R | `Bool` |
| Binary Output | `BO` | R/W | `Bool` |
| Binary Value | `BV` | R/W | `Bool` |
| Multi-State Value | `MSV` | R/W | `Int32` |

| Field | Values | Meaning |
|-------|--------|---------|
| `object_type` | `AI`/`AO`/`AV`/`BI`/`BO`/`BV`/`MSV` | BACnet object family |
| `instance` | integer | object instance number |
| `property` | string | property to read, default `present-value` |
| `name` | string | Voltrus tag name |
| `data_type` | `Bool`/`Int32`/`Float32` | coercion target |
| `scale` | float | post-read multiplier |
| `unit` | string | display unit |

- **BAC-010** The driver **MUST** read each mapped object's property via `ReadProperty`
  (and **SHOULD** batch with `ReadPropertyMultiple` where the device supports it;
  `capabilities().max_batch` reflects this). The BACnet `reliability`/`status-flags` **MUST** map
  to `Quality`. Decode order is **read → coerce → scale → threshold** (threshold downstream), per
  [DATA-011](../../10-architecture/data-model.md#tags).

## 3. Device discovery (Who-Is / I-Am)

- **BAC-020** The driver **MUST** support broadcast **Who-Is** discovery and collect **I-Am**
  responses to enumerate devices on the BACnet network (instance, vendor, max-APDU, address).
- **BAC-021** A discovery action (CLI/Web) **MUST** list discovered devices and **SHOULD** offer
  to browse each device's object list (`ReadProperty object-list`) for tag mapping during
  **Devices → Add Device**. Discovery is read-only.

## 4. Writes

- **BAC-030** `write_tag` uses `WriteProperty` to `present-value` and is gated by
  [PROTO-030](./00-protocol-abstraction.md) (`writes_enabled`). BACnet **priority array** writes
  use a configurable `write_priority` (default `8`, "manual operator"). `AI`/`BI` are read-only
  and **MUST** return `DriverError::WriteUnsupported`.

## 5. Configuration example

Configured via **Devices → Add Device** or `config.yaml`:

```yaml
devices:
  - name: AHU-3 Controller
    protocol: bacnet
    address: "192.168.2.40:47808"
    interval_ms: 5000
    enabled: true
    writes_enabled: false
    config:
      device_instance: 200300
      write_priority: 8
    tags:
      - name: Supply_Air_Temp
        object_type: AI
        instance: 1
        property: present-value
        data_type: Float32
        unit: "°C"
        warning_threshold: 26
        critical_threshold: 30
      - name: Fan_Command
        object_type: BO
        instance: 1
        property: present-value
        data_type: Bool
      - name: Damper_Setpoint
        object_type: AO
        instance: 2
        data_type: Float32
        unit: "%"
```

## Acceptance Criteria
- [ ] `BAC-001` Driver communicates over BACnet/IP UDP and addresses devices by instance.
- [ ] `BAC-010` Object `present-value` reads map to tags; status-flags map to `Quality`; values scale before the pipeline.
- [ ] `BAC-020/021` Who-Is/I-Am discovery enumerates devices and can browse object-lists; discovery is read-only.
- [ ] `BAC-030` Writes use `WriteProperty` with `write_priority`, gated by `writes_enabled`; `AI`/`BI` return `WriteUnsupported`.
