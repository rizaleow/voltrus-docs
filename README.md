---
title: Voltrus Clone — Specification Index
status: stable
audience: claude-code
related:
  - ./CONVENTIONS.md
  - ./GLOSSARY.md
  - ./90-build/roadmap-and-milestones.md
---

# Voltrus Clone — Product & Technical Specification

> A **buildable specification** for re-implementing the [Voltrus](https://voltrus.id/) ecosystem
> in **Rust**: a single-binary SCADA / industrial-automation platform for system integrators.
> These docs are written for an LLM coding agent. Read [CONVENTIONS.md](./CONVENTIONS.md) first.

## What Voltrus is (one paragraph)

Voltrus Core is a lightweight SCADA dashboard shipped as one static binary with an embedded
SQLite database and a web UI. It polls industrial field devices over 7 protocols (Modbus, MQTT,
OPC-UA, S7, EtherNet/IP, DNP3, BACnet), stores time-series tags, raises threshold alarms, runs a
low-code Data Flow Engine, serves a REST API + SDKs, and offers analytics, RBAC/compliance,
multi-site aggregation, BI connectors, and air-gapped licensing. Around it sit four companion
products: **RustRED** (open-source Node-RED-style flow runtime), **Voltrus PLC** (IEC 61131-3
softPLC IDE), **Voltrus HMI** (operator-panel designer), and **Modbus Poll** (simulator/tool).

## Architecture invariants (do not violate)

- Single static binary · embedded SQLite only · zero mandatory deps · passive by default ·
  offline-capable. Full list in [CONVENTIONS.md §1](./CONVENTIONS.md).

## Map of the spec

```mermaid
flowchart TD
    A[README index] --> B[00-overview]
    A --> C[10-architecture]
    A --> D[20-product-specs]
    A --> E[30-technical-specs]
    A --> F[40-cli]
    A --> G[90-build]
    C -->|keystone| C1[data-model.md]
    E --> E1[protocols/]
    E --> E2[data-flow-engine.md]
    E --> E3[rest-api.md]
    D --> D1[core-scada.md]
    D --> D2[rustred · plc · hmi · tools]
```

## Directory guide

| Path | Contents |
|------|----------|
| [`CONVENTIONS.md`](./CONVENTIONS.md) | Doc rules, requirement-ID scheme, invariants — **read first** |
| [`GLOSSARY.md`](./GLOSSARY.md) | SCADA/OT + Voltrus terminology, the source of truth for capitalized terms |
| [`00-overview/`](./00-overview/) | Vision, ecosystem map, licensing & tier matrix |
| [`10-architecture/`](./10-architecture/) | System architecture, tech stack, module layout, **data model**, pipeline, concurrency |
| [`20-product-specs/`](./20-product-specs/) | What & why per product (Core, RustRED, PLC, HMI, tools, personas) |
| [`30-technical-specs/`](./30-technical-specs/) | How: config, protocols, flow engine, screens, API, SDKs, analytics, notifications, auth, compliance, hub, OEE, BI, backup, licensing, deployment |
| [`40-cli/`](./40-cli/) | Full command-line surface |
| [`90-build/`](./90-build/) | Build roadmap (mapped to original v0.17→v0.39) + cross-cutting acceptance criteria |
| [`diagrams/`](./diagrams/) | Standalone Mermaid `.mmd` sources mirrored from the specs |

## Full file index

### 00 · Overview
- [product-vision.md](./00-overview/product-vision.md) — positioning, personas, "keep the margin"
- [ecosystem-map.md](./00-overview/ecosystem-map.md) — how the 5 products interrelate
- [licensing-and-tiers.md](./00-overview/licensing-and-tiers.md) — Free/Starter/Pro/Enterprise matrix + pricing

### 10 · Architecture
- [system-architecture.md](./10-architecture/system-architecture.md) — single-binary runtime
- [tech-stack.md](./10-architecture/tech-stack.md) — canonical Rust crate choices
- [module-layout.md](./10-architecture/module-layout.md) — Cargo workspace & crate boundaries
- [data-model.md](./10-architecture/data-model.md) — **keystone** SQLite schema
- [data-pipeline.md](./10-architecture/data-pipeline.md) — poll→persist→retention→archive
- [concurrency-model.md](./10-architecture/concurrency-model.md) — tokio task topology

### 20 · Product specs
- [core-scada.md](./20-product-specs/core-scada.md)
- [rustred.md](./20-product-specs/rustred.md)
- [voltrus-plc.md](./20-product-specs/voltrus-plc.md)
- [voltrus-hmi.md](./20-product-specs/voltrus-hmi.md)
- [tools-modbus-poll.md](./20-product-specs/tools-modbus-poll.md)
- [tools-protocol-and-db.md](./20-product-specs/tools-protocol-and-db.md)
- [personas-and-use-cases.md](./20-product-specs/personas-and-use-cases.md)

### 30 · Technical specs
- [config-reference.md](./30-technical-specs/config-reference.md)
- Protocols: [abstraction](./30-technical-specs/protocols/00-protocol-abstraction.md) ·
  [modbus](./30-technical-specs/protocols/modbus.md) ·
  [mqtt](./30-technical-specs/protocols/mqtt.md) ·
  [opcua](./30-technical-specs/protocols/opcua.md) ·
  [s7](./30-technical-specs/protocols/siemens-s7.md) ·
  [ethernet-ip](./30-technical-specs/protocols/ethernet-ip.md) ·
  [dnp3](./30-technical-specs/protocols/dnp3.md) ·
  [bacnet](./30-technical-specs/protocols/bacnet.md)
- [data-flow-engine.md](./30-technical-specs/data-flow-engine.md)
- [screens-dashboards.md](./30-technical-specs/screens-dashboards.md)
- [rest-api.md](./30-technical-specs/rest-api.md)
- [sdks.md](./30-technical-specs/sdks.md)
- [analytics-spc.md](./30-technical-specs/analytics-spc.md)
- [notifications-alarms.md](./30-technical-specs/notifications-alarms.md)
- [auth-rbac.md](./30-technical-specs/auth-rbac.md)
- [compliance-security.md](./30-technical-specs/compliance-security.md)
- [multisite-hub.md](./30-technical-specs/multisite-hub.md)
- [oee-downtime.md](./30-technical-specs/oee-downtime.md)
- [bi-integration.md](./30-technical-specs/bi-integration.md)
- [backup-restore.md](./30-technical-specs/backup-restore.md)
- [licensing-activation.md](./30-technical-specs/licensing-activation.md)
- [deployment.md](./30-technical-specs/deployment.md)

### 40 · CLI
- [cli-reference.md](./40-cli/cli-reference.md)

### 90 · Build
- [roadmap-and-milestones.md](./90-build/roadmap-and-milestones.md)
- [acceptance-criteria.md](./90-build/acceptance-criteria.md)

## Context-loading guide (for Claude Code)

Load only what a task needs — these files are designed for selective context.

| If you are building… | Read these |
|----------------------|-----------|
| Project skeleton | `CONVENTIONS`, `10-architecture/*`, `40-cli/cli-reference` |
| A protocol driver | `protocols/00-protocol-abstraction`, the specific protocol file, `data-model`, `data-pipeline` |
| The acquisition pipeline | `data-pipeline`, `concurrency-model`, `data-model`, `config-reference` |
| The Data Flow Engine | `data-flow-engine`, `data-model`, `notifications-alarms` |
| The REST API | `rest-api`, `auth-rbac`, `data-model`, relevant feature spec |
| Dashboards | `screens-dashboards`, `rest-api` (SSE), `data-model` |
| Auth / compliance | `auth-rbac`, `compliance-security`, `data-model` |
| Licensing | `licensing-activation`, `cli-reference`, `00-overview/licensing-and-tiers` |
| A companion product | the product spec in `20-product-specs/` + its referenced technical specs |

## Build order

Follow [90-build/roadmap-and-milestones.md](./90-build/roadmap-and-milestones.md). At a glance:
foundation (schema, config, HTTP, auth) → Modbus + pipeline + screens → alarms/notifications →
Data Flow Engine → REST API/SDKs → more protocols → analytics/OEE → compliance → BI/hub →
licensing/deployment → companion products.
