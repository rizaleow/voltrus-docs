---
title: Modbus Protocol Driver
status: stable
audience: claude-code
related:
  - ./00-protocol-abstraction.md
  - ../../10-architecture/data-model.md
  - ../config-reference.md
  - ../auth-rbac.md
---

# Modbus Protocol Driver

> Modbus TCP and RTU (master and slave). The baseline protocol of Voltrus and the reference
> implementation of the [ProtocolDriver](./00-protocol-abstraction.md) contract.

> **Minimum tier:** Free — available on all tiers.

Suggested crate: [`tokio-modbus`](https://docs.rs/tokio-modbus) (`features = ["tcp", "rtu"]`),
over `tokio-serial` for RTU. Registry keys `modbus_tcp`, `modbus_rtu`; Cargo feature `modbus`
(default-on). Implements the trait in [protocol abstraction](./00-protocol-abstraction.md).

## 1. Transports & roles

- **MB-001** The driver **MUST** support Modbus **TCP** (registry key `modbus_tcp`,
  `address = "host:port"`, default port `502`) and Modbus **RTU** (key `modbus_rtu`,
  `address = "/dev/ttyUSB0"` plus serial params).
- **MB-002** The driver **MUST** support **master** (client) role for polling field devices.
  A **slave** (server) role for simulation/gateway use is provided by the
  [Modbus Poll tool](../../20-product-specs/tools-modbus-poll.md) and **SHOULD** share this
  decode core.
- **MB-003** RTU serial parameters live in `config_json`: `baud` (default `9600`),
  `data_bits` (`8`), `parity` (`none|even|odd`), `stop_bits` (`1`).

## 2. Register types & address ranges

Modbus exposes four primary tables. The `register_type` field selects which:

| `register_type` | Access | Modbus function(s) | Classic address range | Notes |
|-----------------|--------|--------------------|-----------------------|-------|
| `coil` | R/W | FC1 read, FC5/FC15 write | `00001`–`09999` | 1-bit |
| `discrete_input` | R | FC2 read | `10001`–`19999` | 1-bit, read-only |
| `input_register` | R | FC4 read | `30001`–`39999` | 16-bit, read-only |
| `holding_register` | R/W | FC3 read, FC6/FC16 write | `40001`–`49999` | 16-bit |

- **MB-010** `address` in the `tags` row is the **zero-based protocol offset** within the
  selected `register_type` (so holding register `40001` → `address: 0`, `register_type: holding_register`).
  The classic 4xxxx prefix **MUST NOT** be stored; it is presentation only.
- **MB-011** Default `register_type` is `holding_register` when omitted.
- **MB-012** Multi-register types (`Int32`, `Float32`) occupy **2 consecutive registers**
  starting at `address`; the driver **MUST** read both. Bit types (`coil`, `discrete_input`)
  are valid only with `data_type` `Bool`/`Uint16`.

## 3. Register mapping (tag fields)

These map onto the `tags` table ([data-model.md](../../10-architecture/data-model.md#tags)):

| Field | Values | Meaning |
|-------|--------|---------|
| `name` | string | tag name, unique within device |
| `register_type` | `coil`/`discrete_input`/`input_register`/`holding_register` | table selector (MB-010) |
| `address` | integer | zero-based register offset |
| `data_type` | `Int16`/`Uint16`/`Int32`/`Float32` | decode width/format |
| `endian` | `Big`/`Little`/`SwappedBig`/`SwappedLittle` | byte/word order |
| `scale` | float (default `1.0`) | multiplier on raw value |
| `unit` | string | display unit (V, A, kW…) |
| `warning_threshold` | float | yellow alarm bound |
| `critical_threshold` | float | red alarm bound |

### 3.1 Endian / word order

For 32-bit values spanning registers `[hi, lo]` (bytes `B0 B1` in first register, `B2 B3` in second):

| `endian` | Byte order | Common label |
|----------|------------|--------------|
| `Big` | B0 B1 B2 B3 | ABCD (big-endian) |
| `Little` | B3 B2 B1 B0 | DCBA (little-endian) |
| `SwappedBig` | B2 B3 B0 B1 | CDAB (word-swapped big) |
| `SwappedLittle` | B1 B0 B3 B2 | BADC (byte-swapped) |

- **MB-013** `Int16`/`Uint16` honor `Big`/`Little` byte order within the single register;
  `SwappedBig`/`SwappedLittle` are equivalent to `Big`/`Little` for 16-bit and **MUST** not error.

### 3.2 Decode order (the canonical rule)

- **MB-014** The driver **MUST** decode in the order **endian → scale → threshold**:
  1. Apply `endian` to assemble the raw typed value from registers.
  2. Multiply by `scale` to get the engineering value.
  3. Threshold evaluation against `warning_threshold`/`critical_threshold` happens
     **downstream in the pipeline**, never in the driver.
  This mirrors [DATA-011](../../10-architecture/data-model.md#tags) and
  [PROTO-010](./00-protocol-abstraction.md). `read_tags` returns the post-scale value.

## 4. Addressing, batching & polling

- **MB-020** `unit_id` (Modbus slave/unit id, `devices.unit_id`, default `1`) **MUST** be sent
  on every request; RTU buses and TCP-to-RTU gateways multiplex several units on one connection.
- **MB-021** The driver **SHOULD** coalesce contiguous registers of the same `register_type`
  into a single FC3/FC4 read (gap ≤ `max_read_gap`, default `8`) up to `max_batch` (default
  `125` registers / `2000` coils per the Modbus spec), then split the response back into per-tag
  `Reading`s. `capabilities().max_batch` reflects this.
- **MB-022** Polling cadence is `devices.interval_ms`; a poll exceeding `timeout_ms`
  ([PROTO-024](./00-protocol-abstraction.md)) counts as a failed poll toward offline detection
  ([PROTO-022](./00-protocol-abstraction.md)).

## 5. Writes (passive by default)

- **MB-030** Writes use FC5/FC15 (coils) and FC6/FC16 (holding registers). `write_tag` **MUST**
  un-scale the engineering value (`raw = value / scale`) and re-encode per `endian` before sending.
- **MB-031** `write_tag` is gated by [PROTO-030](./00-protocol-abstraction.md): rejected unless
  the device has `writes_enabled: true`. `discrete_input` and `input_register` tags are read-only
  and **MUST** return `DriverError::WriteUnsupported`.

## 6. Security — Voltrus auth layer

Modbus has **no native authentication or encryption** — any host on the wire can read or write
registers. This is a core OT security concern Voltrus addresses (an SI selling point).

- **MB-040** Voltrus **MUST NOT** expose raw Modbus to operators. All reads/writes flow through
  the authenticated REST API + [RBAC](../auth-rbac.md); control writes additionally require the
  per-device passive opt-in (MB-031) and are audit-logged.
- **MB-041** The driver **SHOULD** support Modbus/TCP over a TLS tunnel or a restricted
  management VLAN where the deployment provides one; documented in
  [compliance-security.md](../compliance-security.md). Voltrus never weakens to plaintext writes
  without the explicit opt-in.

## 7. Auto-discovery

```bash
./voltrus discover --range 192.168.1.0/24 --port 502
```

- **MB-050** `discover` **MUST** scan the given CIDR range on the given port (default `502`),
  attempt a Modbus connection per host, and probe standard register maps (common meter/inverter
  templates: PM5560, SMA, ABB — shared with the
  [Modbus Poll tool](../../20-product-specs/tools-modbus-poll.md)).
- **MB-051** Discovery **MUST** be read-only (never writes), bounded by `--timeout` (default
  `1000 ms`/host) and `--concurrency` (default `64`), and **MUST** complete a `/24` within a
  documented budget (≤ 60 s at defaults).
- **MB-052** Output is a table of discovered devices (host, unit id, matched template, suggested
  tags) and, with `--out devices.yaml`, an importable config fragment for **Devices → Add Device**.

```text
$ ./voltrus discover --range 192.168.1.0/24 --port 502
HOST             UNIT  TEMPLATE   TAGS  LATENCY
192.168.1.100    1     PM5560     42    4ms
192.168.1.101    1     SMA-Inv    18    6ms
2 devices found in 11.3s. Re-run with --out to write config.
```

## 8. Configuration example

Configured via **Devices → Add Device** or `config.yaml`:

```yaml
devices:
  - name: Main Power Meter
    protocol: modbus_tcp
    address: "192.168.1.100:502"
    unit_id: 1
    interval_ms: 1000
    enabled: true
    writes_enabled: false          # passive by default (PROTO-030)
    tags:
      - name: Voltage_L1
        register_type: holding_register
        address: 0
        data_type: Float32
        endian: Big
        unit: V
        warning_threshold: 250
        critical_threshold: 260
      - name: Current_L1
        register_type: holding_register
        address: 2
        data_type: Float32
        endian: Big
        unit: A

  - name: Solar Inverter
    protocol: modbus_tcp
    address: "192.168.1.101:502"
    unit_id: 1
    interval_ms: 2000
    enabled: true
    tags:
      - name: DC_Power
        register_type: holding_register
        address: 10
        data_type: Float32
        endian: Big
        unit: kW

  - name: Pump Skid (RTU)
    protocol: modbus_rtu
    address: "/dev/ttyUSB0"
    unit_id: 5
    interval_ms: 1000
    config:
      baud: 19200
      parity: even
    tags:
      - name: Run_Status
        register_type: coil
        address: 0
        data_type: Uint16
```

## Acceptance Criteria
- [ ] `MB-001` Driver connects over both TCP (`host:port`) and RTU (serial path + params).
- [ ] `MB-010` Stored `address` is the zero-based offset; `40001` maps to `address: 0` holding register.
- [ ] `MB-012` `Int32`/`Float32` read two consecutive registers from `address`.
- [ ] `MB-014` Scaled value equals `raw * scale` within float tolerance for Int16/Int32/Float32; threshold is evaluated downstream, not in the driver.
- [ ] `MB-013` All four endian modes decode to the documented byte order for 32-bit values.
- [ ] `MB-020` `unit_id` is sent on every request; multiple units on one RTU bus poll correctly.
- [ ] `MB-021` Contiguous registers coalesce into one read and split back to per-tag readings.
- [ ] `MB-031` A write to a `writes_enabled:false` device is rejected; `input_register`/`discrete_input` writes return `WriteUnsupported`.
- [ ] `MB-050/051` `discover --range <cidr> --port 502` is read-only and completes a /24 within the documented timeout budget.
- [ ] `MB-052` `--out` emits an importable config fragment matching the example schema.
