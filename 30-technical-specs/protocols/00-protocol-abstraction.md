---
title: Protocol Driver Abstraction
status: stable
audience: claude-code
related:
  - ../../10-architecture/data-model.md
  - ../../10-architecture/data-pipeline.md
  - ./modbus.md
  - ../config-reference.md
---

# Protocol Driver Abstraction

> The single contract every field-device driver implements. All seven protocol specs
> (Modbus, MQTT, OPC-UA, S7, EtherNet/IP, DNP3, BACnet) are implementations of the
> `ProtocolDriver` trait defined here. Read this before any protocol file.

> **Minimum tier:** Free (Modbus + MQTT). Protocols beyond the base set are tier-gated
> in their own specs; see [licensing-and-tiers.md](../../00-overview/licensing-and-tiers.md).

Suggested crates: `tokio` (async runtime), `async-trait` (trait async fns), `tokio-modbus`,
`rumqttc` (MQTT), `tracing` (logging), `thiserror` (error types). Per-protocol crates are
named in each protocol spec. The canonical stack lives in
[tech-stack.md](../../10-architecture/tech-stack.md).

## 1. Scope

This file defines:

- The `ProtocolDriver` async trait — the read/write/capability contract.
- The shared value types (`TagSpec`, `Reading`, `Quality`, `Capabilities`, `WriteRequest`).
- The `DriverRegistry` keyed by the `devices.protocol` enum from
  [data-model.md](../../10-architecture/data-model.md#devices).
- Cargo **feature flags** that compile only the protocols a build needs (minimal attack surface).
- Connection lifecycle, retry/backoff, and offline detection.
- The **passive-by-default** write-gating rule.

## 2. The driver contract

- **PROTO-001** Every protocol **MUST** be implemented as a type that implements the
  `ProtocolDriver` trait below. The acquisition pipeline
  ([data-pipeline.md](../../10-architecture/data-pipeline.md)) interacts with drivers **only**
  through this trait — no protocol-specific code leaks into the pipeline.
- **PROTO-002** All trait methods are `async` (via `async-trait`) and **MUST** be cancellation-safe;
  a dropped poll future **MUST NOT** leave the connection in a torn state.

```rust
use async_trait::async_trait;

/// One configured field-device connection. Built by the DriverRegistry from a `devices` row.
#[async_trait]
pub trait ProtocolDriver: Send + Sync {
    /// Open the transport and perform any protocol handshake. Idempotent: calling
    /// `connect` on an already-connected driver re-establishes the session.
    async fn connect(&mut self) -> Result<(), DriverError>;

    /// Read a batch of tags in one round trip where the protocol allows it.
    /// Order of `Reading`s is not guaranteed; correlate by `tag_id`.
    async fn read_tags(&self, tags: &[TagSpec]) -> Result<Vec<Reading>, DriverError>;

    /// Write one tag value to the device. Passive-by-default: callers MUST have
    /// verified `device.writes_enabled` before invoking (see PROTO-030).
    async fn write_tag(&self, req: &WriteRequest) -> Result<(), DriverError>;

    /// Static description of what this driver/transport supports.
    fn capabilities(&self) -> Capabilities;

    /// Current connection health for offline detection (see PROTO-022).
    fn health(&self) -> ConnState;

    /// Close the transport cleanly. Default: drop the connection.
    async fn disconnect(&mut self) -> Result<(), DriverError> { Ok(()) }
}
```

### 2.1 Shared value types

```rust
/// Addressing + decode metadata for one tag, derived from the `tags` row.
pub struct TagSpec {
    pub tag_id: i64,
    /// Protocol-native address: Modbus register int, MQTT topic, OPC-UA NodeId,
    /// S7 area string, EtherNet/IP symbolic tag, DNP3 group/variation/index, BACnet object id.
    pub address: String,
    pub data_type: DataType,   // Int16 | Uint16 | Int32 | Float32 (extensible)
    pub endian: Endian,        // Big | Little | SwappedBig | SwappedLittle
    pub scale: f64,            // multiplier applied AFTER endian decode
}

/// One decoded, scaled engineering value ready for the pipeline.
pub struct Reading {
    pub tag_id: i64,
    pub value: f64,            // already endian-decoded and scaled
    pub quality: Quality,      // Good | Stale | Bad | CommFail
    pub ts_ms: i64,            // epoch ms UTC (DATA-004)
}

pub enum Quality { Good, Stale, Bad, CommFail }

pub struct WriteRequest {
    pub tag_id: i64,
    pub address: String,
    pub data_type: DataType,
    pub endian: Endian,
    pub value: f64,            // engineering value; driver un-scales + re-encodes
}

/// Static capability flags, surfaced in the Web UI and used by the pipeline scheduler.
pub struct Capabilities {
    pub protocol: &'static str,     // registry key, e.g. "modbus_tcp"
    pub supports_write: bool,
    pub supports_subscribe: bool,   // push model (MQTT, OPC-UA, DNP3 unsolicited)
    pub supports_discovery: bool,   // auto-discovery available
    pub max_batch: usize,           // max tags per read_tags round trip
}

pub enum ConnState { Connecting, Online, Offline, Disabled }
```

- **PROTO-010** `read_tags` **MUST** return values already **endian-decoded then scaled**
  (decode order endian → scale, mirroring [DATA-011](../../10-architecture/data-model.md#tags)
  and [MB-014](./modbus.md)). Threshold evaluation happens in the pipeline, not the driver.
- **PROTO-011** Every `Reading` **MUST** carry a `Quality`. A value that could not be read
  **MUST** be returned (or reported) as `Quality::CommFail`/`Bad`, never silently dropped, so
  the pipeline can distinguish "no data" from "zero".
- **PROTO-012** `ts_ms` **MUST** be epoch milliseconds UTC per
  [DATA-004](../../10-architecture/data-model.md#design-rules).

## 3. Driver registry

- **PROTO-020** A `DriverRegistry` **MUST** map each `devices.protocol` string to a driver
  factory. The key set **MUST** exactly match the enum in
  [data-model.md DATA-010](../../10-architecture/data-model.md#devices):

| Registry key | Protocol | Spec | Min tier |
|--------------|----------|------|----------|
| `modbus_tcp` | Modbus TCP | [modbus.md](./modbus.md) | Free |
| `modbus_rtu` | Modbus RTU | [modbus.md](./modbus.md) | Free |
| `mqtt` | MQTT | [mqtt.md](./mqtt.md) | Free |
| `opcua` | OPC-UA | [opcua.md](./opcua.md) | Professional |
| `s7` | Siemens S7 | [siemens-s7.md](./siemens-s7.md) | Enterprise |
| `ethernet_ip` | EtherNet/IP | [ethernet-ip.md](./ethernet-ip.md) | Enterprise |
| `dnp3` | DNP3 | [dnp3.md](./dnp3.md) | Enterprise |
| `bacnet` | BACnet/IP | [bacnet.md](./bacnet.md) | Enterprise |

```rust
type DriverFactory =
    Box<dyn Fn(&DeviceRow) -> Result<Box<dyn ProtocolDriver>, DriverError> + Send + Sync>;

pub struct DriverRegistry { factories: HashMap<&'static str, DriverFactory> }

impl DriverRegistry {
    /// Registers only the protocols compiled in via Cargo features (PROTO-021).
    pub fn with_enabled_features() -> Self { /* cfg-gated inserts */ }
    pub fn build(&self, dev: &DeviceRow) -> Result<Box<dyn ProtocolDriver>, DriverError> { /* … */ }
}
```

- **PROTO-021** Each protocol **MUST** sit behind a Cargo feature flag so a build can include
  only what it needs (minimal OT attack surface). Feature names match registry keys:
  `modbus`, `mqtt`, `opcua`, `s7`, `ethernet_ip`, `dnp3`, `bacnet`. Default features:
  `["modbus", "mqtt"]`. `build()` for a protocol whose feature is off **MUST** return a clear
  `DriverError::ProtocolNotCompiled(key)`.

## 4. Connection lifecycle, retry & offline detection

```mermaid
flowchart TD
    A[Disabled] -->|enable| B[Connecting]
    B -->|connect ok| C[Online]
    B -->|connect fail| D[Backoff]
    D -->|timer| B
    C -->|poll ok| C
    C -->|poll fail x N| E[Offline]
    E -->|reconnect ok| C
    E -->|backoff timer| B
    C -->|disable| A
    E -->|disable| A
```

The same diagram is mirrored at
[diagrams/protocol-abstraction.mmd](../../diagrams/protocol-abstraction.mmd) (class view).

- **PROTO-022** A device **MUST** be marked **offline** after `offline_after_failures`
  consecutive failed polls (default `3`). The Web UI and `/api/v1/devices` reflect this state;
  the device card shows **offline**. Recovery on the next successful poll flips it back online.
- **PROTO-023** Reconnect **MUST** use exponential backoff with jitter, bounded by
  `max_backoff_ms` (default base `500 ms`, cap `30_000 ms`). Backoff **MUST NOT** block other
  devices — each device polls on its own task (see
  [concurrency-model.md](../../10-architecture/concurrency-model.md)).
- **PROTO-024** A per-poll `timeout_ms` (default `3000`) **MUST** bound every `read_tags`
  call; a timeout counts as a failed poll toward PROTO-022.

## 5. Passive by default (write gating)

Per [CONVENTIONS.md §1](../../CONVENTIONS.md), Voltrus is **passive by default**: it never
writes to a field device unless an operator explicitly opts in for that device.

- **PROTO-030** `write_tag` **MUST NOT** be reachable unless the owning device has
  `writes_enabled = true` (stored in `devices.config_json`, default `false`). The pipeline /
  REST layer **MUST** reject write requests to a passive device with `403 WritesDisabled`
  **before** the driver is invoked.
- **PROTO-031** Enabling writes is a per-device action in the Web UI
  (**Devices → \<device\> → Settings → Allow control writes**) or `writes_enabled: true` in
  `config.yaml`. It **MUST** be audit-logged
  ([DATA-040](../../10-architecture/data-model.md#audit_log)).
- **PROTO-032** A driver whose `capabilities().supports_write == false` (e.g. a read-only
  MQTT subscription) **MUST** return `DriverError::WriteUnsupported` from `write_tag`.

## 6. Configuration surface

Devices are configured via the Web UI (**Devices → Add Device**) or `config.yaml`. The common
fields below map onto the `devices` table; protocol-specific extras live in `config_json`
(documented in each protocol spec).

```yaml
devices:
  - name: Main Power Meter
    protocol: modbus_tcp        # one of the PROTO-020 registry keys
    address: "192.168.1.100:502"
    interval_ms: 1000           # poll period
    enabled: true
    writes_enabled: false       # PROTO-030 passive by default
    offline_after_failures: 3   # PROTO-022
    timeout_ms: 3000            # PROTO-024
    # …protocol-specific keys + tags: see the relevant protocol spec
```

- **PROTO-040** Unknown `protocol` values **MUST** be rejected at config load with a clear
  error naming the valid keys (PROTO-020).

## 7. Error model

```rust
#[derive(thiserror::Error, Debug)]
pub enum DriverError {
    #[error("connect failed: {0}")] Connect(String),
    #[error("io timeout")] Timeout,
    #[error("transport: {0}")] Transport(String),
    #[error("decode: {0}")] Decode(String),
    #[error("writes disabled for device")] WritesDisabled,
    #[error("write unsupported by protocol")] WriteUnsupported,
    #[error("protocol not compiled: {0}")] ProtocolNotCompiled(&'static str),
}
```

- **PROTO-050** Drivers **MUST** map all transport/library errors into `DriverError`; the
  pipeline never sees a protocol-crate error type. `Connect`/`Timeout`/`Transport` count as
  poll failures (PROTO-022); `Decode` does not take a device offline (it is per-tag).

## Acceptance Criteria
- [ ] `PROTO-001` The pipeline references drivers only via `dyn ProtocolDriver`; no protocol crate is imported outside its driver module.
- [ ] `PROTO-010` `read_tags` returns endian-decoded, scaled values; decode order matches DATA-011.
- [ ] `PROTO-011` A failed single-tag read yields `Quality::CommFail`, not a dropped reading.
- [ ] `PROTO-020` `DriverRegistry` keys equal the `devices.protocol` enum exactly.
- [ ] `PROTO-021` Building with default features excludes opcua/s7/ethernet_ip/dnp3/bacnet symbols from the binary; requesting one returns `ProtocolNotCompiled`.
- [ ] `PROTO-022` A device goes offline after 3 consecutive failed polls and recovers on success.
- [ ] `PROTO-023` Reconnect backoff is exponential + jittered and capped at `max_backoff_ms`.
- [ ] `PROTO-030` A write to a device with `writes_enabled=false` is rejected `403` before the driver is called, and is audit-logged when enabled.
- [ ] `PROTO-040` An unknown `protocol` string fails config load with a message listing valid keys.
