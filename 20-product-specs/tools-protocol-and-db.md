---
title: Protocol Explorers & DB Tool Suite
status: stable
audience: claude-code
related:
  - ./tools-modbus-poll.md
  - ./core-scada.md
  - ../30-technical-specs/protocols/00-protocol-abstraction.md
  - ../00-overview/ecosystem-map.md
---

# Protocol Explorers & DB Tool Suite

> The free / companion tool suite: native macOS protocol explorers, terminal-based DB browsers,
> and small utilities. These are positioned as lead-gen **"Notes for Integrators"** tools that each
> complement [Voltrus Core](./core-scada.md). See [GLOSSARY](../GLOSSARY.md) for protocol terms.

> **Tier:** free companion tools (not Core tiers); see
> [ecosystem-map.md](../00-overview/ecosystem-map.md).

## Protocol explorers (macOS native)

Each explorer lets an integrator inspect a protocol before wiring it into a Core driver.

- **TOOL-100 Serial Terminal** — a raw serial console for debugging RS-232/RS-485 links. Complements
  Core's serial transports (Modbus RTU, DNP3-serial); see
  [protocols/modbus.md](../30-technical-specs/protocols/modbus.md).
- **TOOL-101 MQTT Client** — connect, subscribe, and publish to an
  [MQTT](../GLOSSARY.md#mqtt) broker; verify topics/payloads before configuring Core's MQTT driver.
  See [protocols/mqtt.md](../30-technical-specs/protocols/mqtt.md).
- **TOOL-102 S7 Explorer** — browse [Siemens S7](../GLOSSARY.md#siemens-s7) data blocks on
  S7-300/400/1200/1500 PLCs to find addresses for Core. See
  [protocols/siemens-s7.md](../30-technical-specs/protocols/siemens-s7.md).
- **TOOL-103 BACnet Explorer** — discover and browse [BACnet](../GLOSSARY.md#bacnet) building-automation
  devices and objects. See [protocols/bacnet.md](../30-technical-specs/protocols/bacnet.md).
- **TOOL-104 DNP3 Explorer** — monitor [DNP3](../GLOSSARY.md#dnp3) outstations on utility / water
  SCADA networks. See [protocols/dnp3.md](../30-technical-specs/protocols/dnp3.md).
- **TOOL-105 EtherNet/IP Explorer** — connect to Allen-Bradley
  [EtherNet/IP](../GLOSSARY.md#ethernet-ip) ControlLogix/CompactLogix **without RSLinx**. See
  [protocols/ethernet-ip.md](../30-technical-specs/protocols/ethernet-ip.md).
- **TOOL-106 BLE Inspector** — scan and inspect Bluetooth Low Energy sensors for edge data sources.

- **TOOL-110** Each protocol explorer **MUST** be read-only by default (passive discovery), aligning
  with Core's passive-by-default invariant ([CORE-003](./core-scada.md)).

## DB browsers (terminal-based, Web UI, FREE)

SQL clients with a built-in Web UI, complementing Core's data layer and BI export.

- **TOOL-120 PostgresUI** — terminal/Web UI client for PostgreSQL; pairs with Core BI egress to
  PostgreSQL sinks. See [bi-integration.md](../30-technical-specs/bi-integration.md).
- **TOOL-121 SQLui** — SQLite browser; useful for inspecting Core's `data.db`
  ([data-model.md](../10-architecture/data-model.md)) during development.
- **TOOL-122 MSSQLui** — terminal/Web UI client for Microsoft SQL Server.

- **TOOL-125** DB browsers **MUST** ship a single-binary terminal client with an optional embedded
  Web UI and **MUST** be free.

## Utilities

- **TOOL-130 PasteBin** — self-hosted private paste sharing for integrators to exchange config
  snippets/logs.
- **TOOL-131 MacTools** — a collection of CLI utilities for macOS integrator workflows.

## Positioning

- **TOOL-140** These tools are **lead-gen** "Notes for Integrators" utilities: each **SHOULD** point
  the integrator toward the matching Voltrus Core capability/spec it complements.

Defer crate choices to [tech-stack.md](../10-architecture/tech-stack.md).

## Acceptance Criteria
- [ ] `TOOL-100..106` Each protocol explorer connects to and browses its protocol's devices.
- [ ] `TOOL-110` Explorers are passive (read-only) by default.
- [ ] `TOOL-120..122` Each DB browser opens its database via terminal and an embedded Web UI, free of charge.
- [ ] `TOOL-125` DB browsers ship as single binaries.
- [ ] `TOOL-140` Each tool documents which Core spec/capability it complements.
