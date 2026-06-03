---
title: Personas & Use Cases
status: stable
audience: claude-code
related:
  - ./core-scada.md
  - ../00-overview/licensing-and-tiers.md
  - ../30-technical-specs/protocols/00-protocol-abstraction.md
  - ../90-build/roadmap-and-milestones.md
---

# Personas & Use Cases

> Who buys and operates Voltrus, and the concrete scenarios the specs must satisfy. Each use case
> maps **scenario → protocols/features/tiers → specs to implement**. See
> [core-scada.md](./core-scada.md) and the tier matrix in
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md).

## Personas

| Persona | Role | Goal |
|---------|------|------|
| **System Integrator (SI)** | Primary buyer; resells deployments | "Keep the margin" — deploy fast, perpetual license, no per-seat cloud fees. See [GLOSSARY: SI](../GLOSSARY.md#system-integrator-si). |
| **Industrial / OT Engineer** | Deploys & configures | Wire up devices, tags, alarms, flows reliably on constrained hardware. |
| **Plant Operator** | Day-to-day monitoring | Watch dashboards, acknowledge [Alarms](../GLOSSARY.md#alarm), respond to events. |
| **Compliance Officer** | Pharma / regulated industry | Prove FDA 21 CFR Part 11 controls: e-signatures, immutable audit trail. |

- **CORE-100** Every shipped feature **MUST** trace to at least one persona's goal above; features
  with no persona owner are out of scope.
- **CORE-101** The default UX **MUST** serve the **Plant Operator** read-only path (dashboards +
  alarm ack) without exposing engineering/config surfaces unless the role permits, per
  [auth-rbac.md](../30-technical-specs/auth-rbac.md).

## Use cases

Each row: scenario → protocols/features → minimum tier → specs to implement.

### UC1 — Power / energy monitoring
- **Scenario:** poll power meters (e.g. PM5560) across a facility for kW/kWh/PF trending.
- **Protocols/features:** [Modbus TCP](../30-technical-specs/protocols/modbus.md), Tags, Screens, Alarms.
- **Tier:** Free (Modbus TCP) → Starter (REST/Backup).
- **Specs:** [protocols/modbus.md](../30-technical-specs/protocols/modbus.md),
  [data-pipeline.md](../10-architecture/data-pipeline.md),
  [screens-dashboards.md](../30-technical-specs/screens-dashboards.md),
  [notifications-alarms.md](../30-technical-specs/notifications-alarms.md).

### UC2 — Solar inverter monitoring
- **Scenario:** poll SMA/ABB inverters for yield, DC/AC power, fault codes.
- **Protocols/features:** [Modbus TCP](../30-technical-specs/protocols/modbus.md) or
  [MQTT](../30-technical-specs/protocols/mqtt.md), analytics trends.
- **Tier:** Free → Professional (Analytics).
- **Specs:** [protocols/modbus.md](../30-technical-specs/protocols/modbus.md),
  [protocols/mqtt.md](../30-technical-specs/protocols/mqtt.md),
  [analytics-spc.md](../30-technical-specs/analytics-spc.md).

### UC3 — Water / wastewater
- **Scenario:** monitor remote pump stations and outstations on a utility SCADA network.
- **Protocols/features:** [DNP3](../30-technical-specs/protocols/dnp3.md), Alarms, Multi-Site Hub.
- **Tier:** Enterprise (DNP3).
- **Specs:** [protocols/dnp3.md](../30-technical-specs/protocols/dnp3.md),
  [multisite-hub.md](../30-technical-specs/multisite-hub.md),
  [notifications-alarms.md](../30-technical-specs/notifications-alarms.md).

### UC4 — Building automation
- **Scenario:** read HVAC/BMS points (temperature, setpoints, occupancy) from BACnet/IP devices.
- **Protocols/features:** [BACnet](../30-technical-specs/protocols/bacnet.md), Screens.
- **Tier:** Enterprise (BACnet).
- **Specs:** [protocols/bacnet.md](../30-technical-specs/protocols/bacnet.md),
  [screens-dashboards.md](../30-technical-specs/screens-dashboards.md).

### UC5 — Manufacturing OEE
- **Scenario:** compute line OEE and track downtime reasons from machine signals.
- **Protocols/features:** [Modbus](../30-technical-specs/protocols/modbus.md) /
  [S7](../30-technical-specs/protocols/siemens-s7.md) /
  [EtherNet/IP](../30-technical-specs/protocols/ethernet-ip.md),
  [OEE](../GLOSSARY.md#oee)/downtime, SPC.
- **Tier:** Starter (OEE) → Enterprise (S7/EtherNet-IP) / Professional (SPC).
- **Specs:** [oee-downtime.md](../30-technical-specs/oee-downtime.md),
  [analytics-spc.md](../30-technical-specs/analytics-spc.md),
  [protocols/siemens-s7.md](../30-technical-specs/protocols/siemens-s7.md),
  [protocols/ethernet-ip.md](../30-technical-specs/protocols/ethernet-ip.md).

### UC6 — Multi-site aggregation
- **Scenario:** an SI rolls up Tags from many remote single-site deployments into one hub view.
- **Protocols/features:** [Multi-Site Hub](../GLOSSARY.md#multi-site-hub) over
  [SSE](../GLOSSARY.md#sse), BI export.
- **Tier:** Professional (Multi-Site Hub).
- **Specs:** [multisite-hub.md](../30-technical-specs/multisite-hub.md),
  [bi-integration.md](../30-technical-specs/bi-integration.md),
  [rest-api.md](../30-technical-specs/rest-api.md).

### UC7 — Edge gateway on Raspberry Pi
- **Scenario:** deploy Core on a $4 VPS / RPi as an offline edge gateway with periodic egress.
- **Protocols/features:** any driver, Backup, [Egress](../GLOSSARY.md#egress), air-gapped licensing.
- **Tier:** Free/Starter.
- **Specs:** [deployment.md](../30-technical-specs/deployment.md),
  [backup-restore.md](../30-technical-specs/backup-restore.md),
  [licensing-activation.md](../30-technical-specs/licensing-activation.md),
  [bi-integration.md](../30-technical-specs/bi-integration.md).

- **CORE-110** Every use case above **MUST** be buildable from the linked specs alone; if a use case
  needs behavior no spec defines, that gap **MUST** be filed as a new requirement.

## Compliance scenario (Pharma CFR Part 11)

- **CORE-120** For the Compliance Officer persona, Core in Enterprise compliance mode **MUST**
  satisfy FDA 21 CFR Part 11 (e-signatures + immutable [audit trail](../GLOSSARY.md#audit-trail)),
  per [compliance-security.md](../30-technical-specs/compliance-security.md) and
  [DATA-040/041](../10-architecture/data-model.md).

## Acceptance Criteria
- [ ] `CORE-100` Every feature traces to a persona goal; orphan features are flagged.
- [ ] `CORE-101` Operator role sees dashboards + alarm ack without engineering surfaces.
- [ ] `CORE-110` Each of UC1–UC7 is satisfiable from its linked specs.
- [ ] `CORE-120` The CFR Part 11 scenario is satisfied in Enterprise compliance mode.
