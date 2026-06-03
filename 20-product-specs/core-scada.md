---
title: Voltrus Core — Product Spec
status: stable
audience: claude-code
related:
  - ../10-architecture/system-architecture.md
  - ../00-overview/licensing-and-tiers.md
  - ../10-architecture/data-model.md
  - ./personas-and-use-cases.md
  - ../90-build/roadmap-and-milestones.md
---

# Voltrus Core — Product Spec

> The product-level "what & why" for Voltrus Core, the flagship single-binary SCADA platform.
> This file is an **index into the technical specs**: each capability gets 1–2 lines and a link to
> the spec that defines *how* to build it. The "how" lives in [`30-technical-specs/`](../30-technical-specs/),
> never here. See [GLOSSARY: Voltrus Core](../GLOSSARY.md#voltrus-core).

## What Voltrus Core is

Voltrus Core is a lightweight [SCADA](../GLOSSARY.md#scada) dashboard shipped as **one static
binary** with an **embedded SQLite** datastore and a built-in web UI on **port 3000**. It polls
industrial [field devices](../GLOSSARY.md#field-device) over 7 protocols, stores time-series
[Tags](../GLOSSARY.md#tag), raises threshold [Alarms](../GLOSSARY.md#alarm), runs a low-code
[Data Flow Engine](../GLOSSARY.md#data-flow-engine), serves a REST API + SDKs, and provides
analytics, RBAC/compliance, multi-site aggregation, BI connectors, and air-gapped licensing. It is
positioned for [System Integrators](../GLOSSARY.md#system-integrator) who resell deployments and
"keep the margin" — see [personas-and-use-cases.md](./personas-and-use-cases.md).

## Architecture invariants

These are non-negotiable; the full statement lives in
[system-architecture.md](../10-architecture/system-architecture.md) and
[CONVENTIONS.md §1](../CONVENTIONS.md).

- **CORE-001** Voltrus Core **MUST** ship as a single static binary per platform (linux/win/arm),
  with **no JVM, no Docker requirement, and no external database server**. See
  [system-architecture.md](../10-architecture/system-architecture.md).
- **CORE-002** The only datastore **MUST** be one embedded SQLite file; see
  [data-model.md](../10-architecture/data-model.md) ([DATA-001](../10-architecture/data-model.md)).
- **CORE-003** Voltrus Core **MUST** be **passive by default** — no control write reaches a field
  device unless that device is explicitly opted into control. See
  [protocols/00-protocol-abstraction.md](../30-technical-specs/protocols/00-protocol-abstraction.md).
- **CORE-004** Voltrus Core **MUST** run offline / air-gapped: licensing, notifications, and BI
  export **MUST** all function without outbound internet. See
  [licensing-activation.md](../30-technical-specs/licensing-activation.md).
- **CORE-005** The web UI **MUST** be embedded in the binary and served on a configurable port
  (default `3000`); cold start **MUST** be under one second on a `$4` VPS or Raspberry Pi.

## Capability inventory

Each capability is product-level; follow the link for the buildable spec.

| Capability | What it does | Technical spec |
|------------|--------------|----------------|
| Acquisition pipeline | Poll → decode → persist → retention/archive for all Tags | [data-pipeline.md](../10-architecture/data-pipeline.md) |
| 7 protocols | Modbus, MQTT, OPC-UA, S7, EtherNet/IP, DNP3, BACnet drivers behind a common abstraction | [protocols/00-protocol-abstraction.md](../30-technical-specs/protocols/00-protocol-abstraction.md) |
| Data Flow Engine | In-core low-code automation: 8 node types, 2 triggers, "when tank > 80% POST Slack" | [data-flow-engine.md](../30-technical-specs/data-flow-engine.md) |
| Screens / dashboards | In-app dashboard views of live Tags with SSE updates | [screens-dashboards.md](../30-technical-specs/screens-dashboards.md) |
| REST API + OpenAPI | Versioned `/api/v1` surface, OpenAPI 3.1, API keys | [rest-api.md](../30-technical-specs/rest-api.md) |
| Python / TypeScript SDKs | Generated client libraries over the OpenAPI contract | [sdks.md](../30-technical-specs/sdks.md) |
| Analytics / SPC | Control charts, histograms, run charts, custom metrics, capability indices | [analytics-spc.md](../30-technical-specs/analytics-spc.md) |
| Notifications & alarms | Threshold alarm lifecycle + SMTP / webhook / push / SMS delivery | [notifications-alarms.md](../30-technical-specs/notifications-alarms.md) |
| RBAC | Roles (Admin/Operator/Viewer/Custom), API-key auth, SSO | [auth-rbac.md](../30-technical-specs/auth-rbac.md) |
| Compliance / security | Audit trail, FDA 21 CFR Part 11, IEC 62443 audit mode | [compliance-security.md](../30-technical-specs/compliance-security.md) |
| Multi-site hub | Aggregate Tags from remote instances over SSE | [multisite-hub.md](../30-technical-specs/multisite-hub.md) |
| OEE / downtime | Availability × Performance × Quality, downtime tracking | [oee-downtime.md](../30-technical-specs/oee-downtime.md) |
| BI connectors | Prometheus exporter, BI query endpoint, Grafana-compatible query, scheduled egress | [bi-integration.md](../30-technical-specs/bi-integration.md) |
| Backup / restore | Consistent online-backup archives, restore, retention/compression | [backup-restore.md](../30-technical-specs/backup-restore.md) |
| Licensing | Air-gapped, hardware-fingerprint, perpetual, tier-gated activation | [licensing-activation.md](../30-technical-specs/licensing-activation.md) |
| Deployment | Edge / RPi / VPS deployment, EDR exclusions, hardware certification | [deployment.md](../30-technical-specs/deployment.md) |
| CLI | Full command surface (start, backup, config, discover, license, edr, hw, egress) | [cli-reference.md](../40-cli/cli-reference.md) |

- **CORE-010** Every capability above **MUST** be reachable from the embedded web UI, the
  [REST API](../30-technical-specs/rest-api.md), or the [CLI](../40-cli/cli-reference.md) as noted
  in its spec; the product surface is the union of those three.

## Tier-gated feature summary

> **Tier:** Voltrus Core spans **Free → Enterprise** (per
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md)). The matrix in that file is the
> single source of truth; the summary below is a convenience index only.

| Tier | Headline capabilities (cumulative) |
|------|------------------------------------|
| **Free** | Modbus TCP + MQTT polling, Screens, embedded UI, ~1,000 Tags |
| **Starter** | + REST API, Backup/Restore, OEE, Data Flow Engine, Outbound Webhooks, ~5,000 Tags |
| **Professional** | + OPC-UA, Analytics/SPC, Multi-Site Hub, BI/Prometheus/Grafana, SMS, Custom RBAC, ~8,000 Tags |
| **Enterprise** | + S7 / EtherNet/IP / DNP3 / BACnet, CFR Part 11, SSO (SAML/OIDC/LDAP), RTSP video, ~10,000 Tags |

- **CORE-020** Tier gating **MUST** be enforced exactly as in
  [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md) ([LIC-003](../00-overview/licensing-and-tiers.md));
  configuring a feature above the active tier **MUST** be refused with a tier-upgrade error
  ([LIC-011](../00-overview/licensing-and-tiers.md)).

## What this product is *not*

- **CORE-030** Voltrus Core's [Data Flow Engine](../GLOSSARY.md#data-flow-engine) is **not**
  [RustRED](./rustred.md): the engine is the in-core, capped (8-node/2-trigger), JSON-defined
  pipeline; RustRED is a separate standalone open-source runtime. See
  [data-flow-engine.md](../30-technical-specs/data-flow-engine.md) and [rustred.md](./rustred.md).
- **CORE-031** Voltrus Core's [Screens](../GLOSSARY.md#screen) are **not**
  [Voltrus HMI](./voltrus-hmi.md): Screens are in-app dashboards; HMI is a standalone panel
  designer that exports deployable panels. See
  [screens-dashboards.md](../30-technical-specs/screens-dashboards.md) and [voltrus-hmi.md](./voltrus-hmi.md).

Origin: feature set tracks the original v0.17.0 → v0.39.0 line; build order in
[roadmap-and-milestones.md](../90-build/roadmap-and-milestones.md).

## Acceptance Criteria
- [ ] `CORE-001` `cargo build --release` produces one static binary per target with no external runtime deps.
- [ ] `CORE-002` A fresh run creates exactly one SQLite file and no other datastore.
- [ ] `CORE-003` A device defaults to read-only; a control write is refused unless control is opted in.
- [ ] `CORE-004` Activation, notification dispatch, and BI egress each succeed with no network route to the internet.
- [ ] `CORE-005` The web UI is served on port 3000 and cold start is < 1s on a $4 VPS / RPi reference target.
- [ ] `CORE-010` Every capability row resolves to an existing technical spec and is reachable via UI, API, or CLI.
- [ ] `CORE-020` Each tier exposes exactly the features in the matrix; over-tier configuration is refused.
- [ ] `CORE-030/031` Data Flow Engine ≠ RustRED and Screens ≠ HMI are documented and enforced as distinct surfaces.
