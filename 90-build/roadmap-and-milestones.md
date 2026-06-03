---
title: Build Roadmap & Milestones
status: stable
audience: claude-code
related:
  - ../README.md
  - ./acceptance-criteria.md
  - ../10-architecture/data-model.md
  - ../00-overview/licensing-and-tiers.md
---

# Build Roadmap & Milestones

> The build order for the Rust clone, mapped to the original's version history (v0.17.0 → v0.39.0).
> Each milestone groups requirement areas, names the spec files to implement, and lists
> dependencies on prior milestones. Use the
> [context-loading guide](../README.md#context-loading-guide-for-claude-code) in the README to load
> only the specs a milestone needs.

This file is **meta** (no requirement-ID prefix of its own). It orders the work; the normative
requirements live in the linked specs.

## Milestone summary

| M | Theme | Origin | Depends on |
|---|-------|--------|-----------|
| M0 | Foundation | — | — |
| M1 | Acquisition | — | M0 |
| M2 | Alarms & Notifications | — | M1 |
| M3 | Data Flow Engine | v0.17.0 | M1, M2 |
| M4 | API & SDKs | — | M0, M1 |
| M5 | More protocols | — | M1 |
| M6 | Analytics & OEE | — | M1 |
| M7 | Compliance | v0.22.0 | M4 |
| M8 | Integration | v0.39.0 | M4, M6 |
| M9 | Ops | v0.25.0 / v0.36.0 / v0.38.0 | M0 |
| M10 | Licensing | — | M0 |
| M11 | Companion products | — | M1, M4 |

## M0 — Foundation

- **Goal:** a bootable single binary: schema, config, HTTP, embedded UI shell, local auth, CLI skeleton.
- **Specs:** [data-model.md](../10-architecture/data-model.md),
  [system-architecture.md](../10-architecture/system-architecture.md),
  [module-layout.md](../10-architecture/module-layout.md),
  [config-reference.md](../30-technical-specs/config-reference.md),
  [auth-rbac.md](../30-technical-specs/auth-rbac.md) (local auth only),
  [cli-reference.md](../40-cli/cli-reference.md) (skeleton).
- **Key requirement areas:** `DATA-001..051`, `ARCH-*`, `CFG-*`, `AUTH-*` (local), `CLI-001`.
- **Depends on:** nothing.

## M1 — Acquisition

- **Goal:** protocol abstraction + Modbus TCP/RTU driver, data pipeline, live store, SSE, basic Screens.
- **Specs:** [protocols/00-protocol-abstraction.md](../30-technical-specs/protocols/00-protocol-abstraction.md),
  [protocols/modbus.md](../30-technical-specs/protocols/modbus.md),
  [data-pipeline.md](../10-architecture/data-pipeline.md),
  [concurrency-model.md](../10-architecture/concurrency-model.md),
  [screens-dashboards.md](../30-technical-specs/screens-dashboards.md).
- **Key requirement areas:** `PROTO-*`, `MB-*`, `PIPE-*`, `SCR-*`.
- **Depends on:** M0.

## M2 — Alarms & Notifications

- **Goal:** thresholds, alarm lifecycle, and delivery channels (SMTP / webhook / push / SMS).
- **Specs:** [notifications-alarms.md](../30-technical-specs/notifications-alarms.md).
- **Key requirement areas:** `NOTE-*`; alarm tables `DATA-023/alarms`.
- **Depends on:** M1.

## M3 — Data Flow Engine

- **Goal (Origin v0.17.0):** 8 nodes, 2 triggers, expression engine, virtual sources, flow editor.
- **Specs:** [data-flow-engine.md](../30-technical-specs/data-flow-engine.md) (and
  [data-model.md](../10-architecture/data-model.md) `flows`/`flow_runs`).
- **Key requirement areas:** `FLOW-*`, virtual-tag handling (`DATA-011`, `is_virtual`).
- **Depends on:** M1 (tags/pipeline), M2 (alarm_out into notifications).

## M4 — API & SDKs

- **Goal:** REST API, OpenAPI 3.1, Python/TypeScript SDKs, API keys.
- **Specs:** [rest-api.md](../30-technical-specs/rest-api.md), [sdks.md](../30-technical-specs/sdks.md),
  [auth-rbac.md](../30-technical-specs/auth-rbac.md) (API keys).
- **Key requirement areas:** `API-*`, `SDK-*`, `AUTH-*` (keys, `DATA-031`).
- **Depends on:** M0, M1.

## M5 — More protocols

- **Goal:** MQTT, OPC-UA, S7, EtherNet/IP, DNP3, BACnet behind Cargo features.
- **Specs:** [protocols/mqtt.md](../30-technical-specs/protocols/mqtt.md),
  [protocols/opcua.md](../30-technical-specs/protocols/opcua.md),
  [protocols/siemens-s7.md](../30-technical-specs/protocols/siemens-s7.md),
  [protocols/ethernet-ip.md](../30-technical-specs/protocols/ethernet-ip.md),
  [protocols/dnp3.md](../30-technical-specs/protocols/dnp3.md),
  [protocols/bacnet.md](../30-technical-specs/protocols/bacnet.md).
- **Key requirement areas:** `MQTT-*`, `OPCUA-*`, `S7-*`, `EIP-*`, `DNP3-*`, `BAC-*`.
- **Depends on:** M1 (abstraction). Tier-gated per [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md).

## M6 — Analytics & OEE

- **Goal:** SPC / histogram / run-chart / custom metrics; OEE / downtime.
- **Specs:** [analytics-spc.md](../30-technical-specs/analytics-spc.md),
  [oee-downtime.md](../30-technical-specs/oee-downtime.md).
- **Key requirement areas:** `ANL-*`, `OEE-*`.
- **Depends on:** M1 (samples history).

## M7 — Compliance

- **Goal (Origin v0.22.0, IEC 62443):** RBAC, audit trail, CFR Part 11, SSO/SAML/LDAP.
- **Specs:** [auth-rbac.md](../30-technical-specs/auth-rbac.md),
  [compliance-security.md](../30-technical-specs/compliance-security.md).
- **Key requirement areas:** `AUTH-*` (roles/SSO), `CMPL-*`, `DATA-040/041`.
- **Depends on:** M4 (API auth surface).

## M8 — Integration

- **Goal (Origin v0.39.0):** Prometheus, BI query, Grafana, outbound webhooks, egress, multi-site hub.
- **Specs:** [bi-integration.md](../30-technical-specs/bi-integration.md),
  [multisite-hub.md](../30-technical-specs/multisite-hub.md).
- **Key requirement areas:** `BI-*`, `HUB-*`.
- **Depends on:** M4 (API), M6 (data to export), M1 (SSE for hub).

## M9 — Ops

- **Goal:** backup/restore; retention/compression (Origin v0.25.0); EDR (Origin v0.36.0);
  hardware cert (Origin v0.38.0); deployment.
- **Specs:** [backup-restore.md](../30-technical-specs/backup-restore.md),
  [deployment.md](../30-technical-specs/deployment.md) (EDR, hardware, edge/RPi),
  [data-pipeline.md](../10-architecture/data-pipeline.md) (retention/compression `DATA-022/023`).
- **Key requirement areas:** `BKP-*`, `DEP-*`, `PIPE-*` (retention), `DATA-060`.
- **Depends on:** M0.

## M10 — Licensing

- **Goal:** air-gapped activation, hardware fingerprint, tier gating.
- **Specs:** [licensing-activation.md](../30-technical-specs/licensing-activation.md),
  [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md).
- **Key requirement areas:** `LIC-*`, `CLI-006/007`.
- **Depends on:** M0; gates features delivered in M1–M9.

## M11 — Companion products

- **Goal:** RustRED, Voltrus PLC, Voltrus HMI, Modbus Poll, protocol/DB tools.
- **Specs:** [rustred.md](../20-product-specs/rustred.md),
  [voltrus-plc.md](../20-product-specs/voltrus-plc.md),
  [voltrus-hmi.md](../20-product-specs/voltrus-hmi.md),
  [tools-modbus-poll.md](../20-product-specs/tools-modbus-poll.md),
  [tools-protocol-and-db.md](../20-product-specs/tools-protocol-and-db.md).
- **Key requirement areas:** `RRED-*`, `PLC-*`, `HMI-*`, `TOOL-*`.
- **Depends on:** M1 (protocols, for PLC/HMI/Modbus Poll), M4 (API, for HMI tag discovery).

## Build order at a glance

```mermaid
flowchart LR
    M0 --> M1 --> M2 --> M3
    M0 --> M4
    M1 --> M4
    M1 --> M5
    M1 --> M6
    M4 --> M7
    M4 --> M8
    M6 --> M8
    M0 --> M9
    M0 --> M10
    M1 --> M11
    M4 --> M11
```
