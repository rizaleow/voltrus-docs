---
title: Glossary
status: stable
audience: claude-code
related:
  - ./CONVENTIONS.md
  - ./00-overview/product-vision.md
  - ./10-architecture/data-model.md
---

# Glossary

> Single source of truth for SCADA/OT and Voltrus-specific terminology. When a term is
> capitalized in a spec, it means the definition here. Link to anchors as `[Tag](../GLOSSARY.md#tag)`.

## Domain (SCADA / OT)

### SCADA
Supervisory Control and Data Acquisition. Software that polls field devices, stores time-series
telemetry, raises alarms, and presents operator dashboards. Voltrus is a lightweight SCADA.

### OT
Operational Technology — the hardware/software that monitors and controls physical processes
(as opposed to IT). OT networks are often air-gapped and security-sensitive.

### System Integrator (SI)
A firm that designs and deploys SCADA/automation for end customers. Voltrus's primary buyer;
the "keep the margin" positioning targets SIs reselling deployments.

### PLC
Programmable Logic Controller. Ruggedized industrial computer running control logic (often
IEC 61131-3). Voltrus PLC is a softPLC: a PLC runtime in software.

### HMI
Human-Machine Interface. The graphical operator panel showing process state. Voltrus HMI is a
designer for building these panels.

### Field device
A sensor, meter, inverter, or PLC out in the plant that Voltrus polls over a protocol.

### Register
An addressable memory location in a Modbus device. Mapped to a named [Tag](#tag) with type,
endian, scale, and unit. See [modbus.md](./30-technical-specs/protocols/modbus.md).

### Poll / Polling
Periodically reading values from a field device at a configured interval (`interval_ms`).

### Scan cycle
The PLC runtime's repeating read-inputs → execute-logic → write-outputs loop.

## Voltrus core concepts

### Tag
The fundamental unit of telemetry: a named, typed, unit-bearing value sourced from a device
register, a protocol variable, or a [Virtual Data Source](#virtual-data-source). The whole system
is sized in "max tags" (e.g. 10,000 tags at 1 Hz). See [data-model.md](./10-architecture/data-model.md).

### Device
A configured connection to one field device (address, protocol, unit id, poll interval) owning a
set of Tags. See [data-model.md](./10-architecture/data-model.md).

### Sample
A single timestamped value of a Tag persisted to SQLite. Subject to [retention](#retention-tier)
and [downsampling](#downsampling).

### Metric
A named measurable on a device, exposed via the API as `/api/v1/devices/{id}/metrics`. In
practice synonymous with a Tag's current value; "metrics" is the API-facing term.

### Virtual Data Source
A Tag whose value is produced by the [Data Flow Engine](#data-flow-engine) (a computed/derived
output) rather than read from a device. Appears in dashboards and the SSE stream like any Tag.

### Screen
A configurable dashboard view in Voltrus Core composed of widgets bound to live Tags. Managed via
`/api/v1/screens`. Distinct from the standalone [Voltrus HMI](#voltrus-hmi) product.

### Data Flow Engine
The in-core, JSON-defined, low-code pipeline system (8 node types, 2 trigger types) that
transforms tag data without scripting — e.g. "when tank > 80%, POST to Slack". See
[data-flow-engine.md](./30-technical-specs/data-flow-engine.md). **Not** the same as
[RustRED](#rustred).

### Alarm
A condition raised when a Tag crosses a `warning_threshold` (yellow) or `critical_threshold`
(red), or when a flow `alarm_out` fires. Has a lifecycle (active → acknowledged → cleared). See
[notifications-alarms.md](./30-technical-specs/notifications-alarms.md).

### Retention tier
A named time-bucket policy (e.g. `raw`, `hourly`, `daily`) defining how long Samples are kept and
what they downsample into. Configured under `retention.tiers` in `config.yaml`.

### Downsampling
Aggregating high-resolution Samples into coarser ones (raw → hourly → daily) to bound storage.

### Persist interval
`persist_interval_secs` — how often live in-memory values are flushed to SQLite (default 5s).

### Deadband
A minimum change threshold below which a new Sample is not written, reducing write volume.

### Engineering runtime
The 2-hour free runtime window included before a license is required for engineering work.

## Ecosystem products

### Voltrus Core
The single-binary SCADA dashboard. The hub of the ecosystem. See
[core-scada.md](./20-product-specs/core-scada.md).

### RustRED
A standalone, open-source (AGPL-3.0) Rust reimplementation of Node-RED — a general flow-automation
runtime with a node/wire model and WASM plugin sandboxing. Separate binary from Voltrus Core's
[Data Flow Engine](#data-flow-engine). See [rustred.md](./20-product-specs/rustred.md).

### Voltrus PLC
A macOS IDE + softPLC runtime for IEC 61131-3 Structured Text with AI-assisted programming. See
[voltrus-plc.md](./20-product-specs/voltrus-plc.md).

### Voltrus HMI
A drag-and-drop designer (38 SCADA symbols, themes, live binding) for building operator panels.
See [voltrus-hmi.md](./20-product-specs/voltrus-hmi.md).

### Modbus Poll
A macOS Modbus TCP+RTU master & slave simulator with device templates (PM5560, SMA, ABB). See
[tools-modbus-poll.md](./20-product-specs/tools-modbus-poll.md).

## Protocols

### Modbus
Register-based industrial protocol (TCP and RTU). No native authentication — a key OT security
concern Voltrus addresses. See [modbus.md](./30-technical-specs/protocols/modbus.md).

### MQTT
Lightweight publish/subscribe messaging. Voltrus can subscribe to topics and (RustRED) embed a broker.

### OPC-UA
OPC Unified Architecture — modern industrial interoperability standard with browse/subscribe.

### Siemens S7
Siemens proprietary protocol over ISO-on-TCP for S7-300/400/1200/1500 PLCs.

### EtherNet/IP
Allen-Bradley / ODVA protocol over CIP for ControlLogix / CompactLogix PLCs.

### DNP3
IEEE 1815 — protocol for utilities, water/wastewater, and electric SCADA outstations.

### BACnet
Building automation and control networks protocol (BACnet/IP).

## Security / compliance

### RBAC
Role-Based Access Control. Roles: Admin, Operator, Viewer, Custom. See
[auth-rbac.md](./30-technical-specs/auth-rbac.md).

### Audit trail
Append-only, immutable record of user/action/timestamp/before-after. Required for compliance modes.

### FDA 21 CFR Part 11
US FDA regulation for electronic records & signatures (pharma/biotech). Enterprise compliance mode.

### IEC 62443
Industrial cybersecurity standard; Voltrus has an audit mode aligned to it.

### EDR
Endpoint Detection and Response (security agents). Voltrus generates exclusion lists because its
high-frequency SQLite writes can trip EDR scanners. See [deployment.md](./30-technical-specs/deployment.md).

### Hardware fingerprint
A composite identifier of machine components used to bind a license. Fuzzy 3-of-5 matching
tolerates minor hardware changes. See [licensing-activation.md](./30-technical-specs/licensing-activation.md).

## Analytics / manufacturing

### SPC
Statistical Process Control — control charts (X-bar & R, CUSUM, EWMA, P/NP) to detect process drift.

### Cp / Cpk / Pp / Ppk
Process capability indices computed from histograms vs spec limits.

### Western Electric rules
Standard run-chart pattern rules for flagging non-random signals.

### OEE
Overall Equipment Effectiveness = Availability × Performance × Quality. See
[oee-downtime.md](./30-technical-specs/oee-downtime.md).

## Integration / interfaces

### SSE
Server-Sent Events — the one-way live stream pushing Tag updates to dashboards and the
[Multi-Site Hub](#multi-site-hub).

### Multi-Site Hub
A Voltrus instance that aggregates Tags from multiple remote Voltrus instances over SSE.

### Egress
Scheduled export of historical data (CSV/Parquet) to a filesystem path or S3-compatible bucket.

### BI connector
Read interfaces for business-intelligence tools: Prometheus `/metrics`, a BI query endpoint,
and a Grafana-compatible query endpoint. See [bi-integration.md](./30-technical-specs/bi-integration.md).
