---
title: Ecosystem Map
status: stable
audience: claude-code
related:
  - ./product-vision.md
  - ./licensing-and-tiers.md
  - ../20-product-specs/core-scada.md
  - ../20-product-specs/rustred.md
  - ../20-product-specs/voltrus-plc.md
  - ../20-product-specs/voltrus-hmi.md
  - ../20-product-specs/tools-modbus-poll.md
  - ../GLOSSARY.md
---

# Ecosystem Map

> Five products orbit one hub. **Voltrus Core** is the SCADA hub; **RustRED**, **Voltrus PLC**,
> **Voltrus HMI**, and **Modbus Poll** are companions that feed it, program for it, visualize it,
> or test it. Free macOS tools round out the engineer's toolkit.

## The five products

| Product | Role | Binary | Platform | License | Price |
|---------|------|--------|----------|---------|-------|
| [Voltrus Core](../20-product-specs/core-scada.md) | Hub SCADA: poll, store, alarm, dashboard, API | single static binary | Linux/macOS/Windows, ARM | perpetual, tiered | from `$249`/deployment |
| [RustRED](../20-product-specs/rustred.md) | Standalone Node-RED-style flow-automation runtime | separate binary | cross-platform | open source | AGPL-3.0 (free) |
| [Voltrus PLC](../20-product-specs/voltrus-plc.md) | IEC 61131-3 softPLC IDE + runtime | macOS app | macOS | perpetual | `$149` |
| [Voltrus HMI](../20-product-specs/voltrus-hmi.md) | Drag-drop operator-panel designer (38 SCADA symbols) | macOS app | macOS | perpetual | `$149` |
| [Modbus Poll](../20-product-specs/tools-modbus-poll.md) | Modbus TCP+RTU master/slave simulator | macOS app | macOS | perpetual | `$9.99` |

### Free companion tools (macOS)

Database browsers (**PostgresUI**, **SQLui**, **MSSQLui**), **Serial Terminal**, **MQTT Client**,
protocol explorers (**S7 Explorer**, **BACnet Explorer**, **DNP3 Explorer**, **EtherNet/IP
Explorer**), and **BLE Inspector**. These are utilities for the engineer's desk and have no
license tier; see [tools-protocol-and-db.md](../20-product-specs/tools-protocol-and-db.md).

## How they interrelate

```mermaid
flowchart TD
    subgraph paid["Voltrus paid products"]
        Core["Voltrus Core<br/>hub SCADA"]
        PLC["Voltrus PLC<br/>softPLC IDE $149"]
        HMI["Voltrus HMI<br/>panel designer $149"]
        MBP["Modbus Poll<br/>simulator $9.99"]
    end
    subgraph oss["Open source"]
        RustRED["RustRED<br/>flow runtime AGPL-3.0"]
    end
    subgraph free["Free macOS tools"]
        DBUI["DB browsers<br/>Postgres/SQL/MSSQL"]
        Explorers["Protocol explorers<br/>S7/BACnet/DNP3/EIP"]
        Misc["Serial · MQTT · BLE"]
    end

    Field["Field devices<br/>Modbus/MQTT/OPC-UA/…"]

    PLC -- "exposes tags" --> Core
    HMI -- "binds to tags" --> Core
    HMI -- "binds to tags" --> PLC
    Core -- "polls" --> Field
    RustRED -- "MQTT/HTTP feed" --> Core
    MBP -- "simulates devices" --> Core
    MBP -- "tests drivers" --> Field
```

The same diagram is mirrored at [diagrams/ecosystem.mmd](../diagrams/ecosystem.mmd).

## Data & integration relationships

| From → To | Relationship |
|-----------|--------------|
| Voltrus PLC → Voltrus Core | PLC programs run [scan-cycle](../GLOSSARY.md#scan-cycle) logic and **expose [Tags](../GLOSSARY.md#tag)** that Core polls/ingests |
| Voltrus HMI → Core / PLC | HMI panels **bind widgets to live Tags** served by Core (and by a PLC runtime) |
| Voltrus Core → Field devices | Core **polls** devices over its 7 protocols (passive by default) |
| RustRED → Voltrus Core | RustRED **feeds** Core over MQTT or HTTP as an external data producer |
| Modbus Poll → Core / Field | Modbus Poll **simulates devices** to exercise Core's drivers during development and commissioning |

## Critical distinction: Data Flow Engine vs RustRED

- **CORE-010** Voltrus Core's built-in [Data Flow Engine](../GLOSSARY.md#data-flow-engine) is an
  **in-core**, JSON-defined, low-code transform system (8 node types, 2 trigger types) that runs
  *inside* the Core binary on Core's Tags. See
  [data-flow-engine.md](../30-technical-specs/data-flow-engine.md).
- **CORE-011** [RustRED](../GLOSSARY.md#rustred) is a **separate, standalone, open-source
  (AGPL-3.0)** general-purpose flow runtime with its own node/wire model and WASM plugin
  sandboxing. It is **NOT** the Data Flow Engine; it integrates with Core only as an *external*
  producer over MQTT/HTTP (CORE-009 path above). See [rustred.md](../20-product-specs/rustred.md).

Treat these as two distinct systems in all specs and code: never conflate `FLOW` (in-core) with
`RRED` (standalone).

## Pricing at a glance

| Item | Price |
|------|-------|
| Voltrus Core | perpetual, from `$249`/deployment — tiers in [licensing-and-tiers.md](./licensing-and-tiers.md) |
| Voltrus PLC | `$149` perpetual |
| Voltrus HMI | `$149` perpetual |
| Modbus Poll | `$9.99` perpetual |
| RustRED | free (AGPL-3.0) |
| Free tools | free |
