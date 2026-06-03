---
title: Licensing & Tiers
status: stable
audience: claude-code
related:
  - ./product-vision.md
  - ./ecosystem-map.md
  - ../30-technical-specs/licensing-activation.md
  - ../30-technical-specs/deployment.md
  - ../CONVENTIONS.md
---

# Licensing & Tiers

> The authoritative feature→tier matrix for Voltrus Core. This table is the **single source of
> truth** that every other spec's "minimum tier" callout cites. Licensing is **perpetual**
> (lifetime), per deployment, from `$249`, with air-gapped hardware-fingerprint activation.

## Tiers

| Tier | Positioning | Price (perpetual, per deployment) |
|------|-------------|-----------------------------------|
| **Free** | Evaluation / hobby / tiny edge install | `$0` |
| **Starter** | Single-site SI deployment, core monitoring + API | from `$249` |
| **Professional** | Multi-site, analytics, BI, advanced protocols | higher tier |
| **Enterprise** | Compliance, SSO, utility/industrial protocols, video | top tier |

- **LIC-001** A license **MUST** be perpetual (lifetime) for the version line it activates and
  **MUST NOT** be a recurring subscription. See
  [licensing-activation.md](../30-technical-specs/licensing-activation.md).
- **LIC-002** Activation **MUST** work air-gapped, binding to a
  [hardware fingerprint](../GLOSSARY.md#hardware-fingerprint) with fuzzy 3-of-5 component
  matching; no outbound internet is required to run a licensed deployment.
- **LIC-003** Tier gating **MUST** be enforced from the matrix below. Each feature spec states its
  minimum tier in a callout and links here; **this file is the single source of truth** — on any
  discrepancy, the matrix in this file wins.
- **LIC-004** A higher tier **MUST** include every feature of all lower tiers (tiers are
  cumulative; "Pro+" means Professional and Enterprise, "Ent" means Enterprise only).

## Feature → tier matrix (authoritative)

`Yes` = included in that tier; `No` = not available. Tiers are cumulative (LIC-004).

| Feature | Free | Starter | Professional | Enterprise |
|---------|:----:|:-------:|:------------:|:----------:|
| **Protocols** | | | | |
| Modbus TCP | Yes | Yes | Yes | Yes |
| MQTT | Yes | Yes | Yes | Yes |
| OPC-UA | No | No | Yes | Yes |
| Siemens S7 | No | No | No | Yes |
| Allen-Bradley EtherNet/IP | No | No | No | Yes |
| DNP3 | No | No | No | Yes |
| BACnet | No | No | No | Yes |
| **Integration & ops** | | | | |
| REST API | No | Yes | Yes | Yes |
| Backup & Restore | No | Yes | Yes | Yes |
| OEE / Downtime | No | Yes | Yes | Yes |
| Outbound Webhooks | No | Yes | Yes | Yes |
| Data Flow Engine (8 nodes / 2 triggers) | No | Yes | Yes | Yes |
| **Advanced** | | | | |
| SMS Notifications | No | No | Yes | Yes |
| Analytics (SPC / Histograms) | No | No | Yes | Yes |
| Multi-Site Hub | No | No | Yes | Yes |
| PDF Reporting | No | No | Yes | Yes |
| Prometheus Exporter | No | No | Yes | Yes |
| BI Query Endpoint | No | No | Yes | Yes |
| Grafana Integration | No | No | Yes | Yes |
| Scheduled Data Export | No | No | Yes | Yes |
| Custom RBAC | No | No | Yes | Yes |
| **Enterprise** | | | | |
| RTSP Video | No | No | No | Yes |
| FDA 21 CFR Part 11 | No | No | No | Yes |
| SSO (SAML / OIDC / LDAP) | No | No | No | Yes |

- **LIC-010** The [Data Flow Engine](../GLOSSARY.md#data-flow-engine) is gated at **Starter+** and
  is capped at **8 node types and 2 trigger types**; see
  [data-flow-engine.md](../30-technical-specs/data-flow-engine.md).
- **LIC-011** Enterprise-only protocols (S7, EtherNet/IP, DNP3, BACnet) and OPC-UA (Pro+)
  **MUST** be refused with a tier-upgrade error when configured on an insufficient tier.

## Tag & hardware limits by tier

Tag ceilings scale with tier and the underlying hardware. The full sizing table (CPU/RAM/disk vs
max tags and sample rate) lives in the hardware matrix in
[deployment.md](../30-technical-specs/deployment.md).

| Tier | Approx. max [Tags](../GLOSSARY.md#tag) |
|------|----------------------------------------|
| Free | ~1,000 |
| Starter | up to ~5,000 |
| Professional | up to ~8,000 |
| Enterprise | up to ~10,000 |

- **LIC-020** The effective tag ceiling **MUST** be `min(tier limit, hardware limit)`; see
  [DATA-012](../10-architecture/data-model.md) and
  [deployment.md](../30-technical-specs/deployment.md).

## Companion product pricing

These are separate products with their own perpetual licenses (not Core tiers); see
[ecosystem-map.md](./ecosystem-map.md).

| Product | Price (perpetual) |
|---------|-------------------|
| [Voltrus PLC](../20-product-specs/voltrus-plc.md) | `$149` |
| [Voltrus HMI](../20-product-specs/voltrus-hmi.md) | `$149` |
| [Modbus Poll](../20-product-specs/tools-modbus-poll.md) | `$9.99` |
| [RustRED](../20-product-specs/rustred.md) | free (AGPL-3.0) |

## How other specs cite this file

A feature spec states its gate as a callout, for example:

> **Tier:** Professional+ (per [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md))

- **LIC-030** Every tier callout in any spec **MUST** match a row in the matrix above. If they
  diverge, the matrix here is authoritative and the spec **MUST** be corrected.
