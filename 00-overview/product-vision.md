---
title: Product Vision & Positioning
status: stable
audience: claude-code
related:
  - ./ecosystem-map.md
  - ./licensing-and-tiers.md
  - ../20-product-specs/personas-and-use-cases.md
  - ../GLOSSARY.md
---

# Product Vision & Positioning

> Voltrus is a lightweight, single-binary SCADA platform for System Integrators:
> *"Deploy SCADA monitoring for your clients. Keep the margin."*

## What Voltrus is

Voltrus Core is a complete SCADA monitoring stack shipped as **one static binary** with an
embedded [SQLite](../10-architecture/data-model.md) datastore and a built-in web UI. It polls
industrial [field devices](../GLOSSARY.md#field-device), stores time-series [Tags](../GLOSSARY.md#tag),
raises [Alarms](../GLOSSARY.md#alarm), and serves operator dashboards — with no JVM, no SQL
server, and no Docker requirement. It runs on a `$4` VPS or a Raspberry Pi.

Voltrus is sold as a **perpetual lifetime license** (from `$249` per deployment), not a
subscription. It is part of the **JoyoDigitama** parent brand — *"Tools for engineers who build
the physical world."* The company is Indonesia-based and ships an English-language global product.

## The problem

Incumbent SCADA stacks (Ignition, Wonderware/AVEVA, GE iFIX) are heavy: they require a JVM or a
Windows SQL Server, multi-GB installers, dedicated server hardware, and `$6,000+` license outlays
before a single tag is polled. For a [System Integrator](../GLOSSARY.md#system-integrator-si)
deploying monitoring for a small-to-mid client, that cost and operational weight destroy the
project margin and lock the SI into a vendor's subscription treadmill.

## The wedge: "keep the margin"

Voltrus targets the SI as primary buyer. A `$249` perpetual single-binary deployment replaces a
`$6,000+` stack, so the SI captures the difference as margin on every client install. No
per-seat subscription, no annual renewal hostage situation, no server-provisioning line item.

## Positioning requirements (normative)

- **CORE-001** Voltrus Core **MUST** ship as a single self-contained static binary per platform
  with **zero mandatory runtime dependencies** (no JVM, no external DB server, no Docker). See
  [CONVENTIONS.md §1](../CONVENTIONS.md) and [system-architecture.md](../10-architecture/system-architecture.md).
- **CORE-002** Voltrus Core **MUST** run within the resource envelope of a `$4`/month VPS or a
  Raspberry Pi class device; see the hardware matrix in
  [deployment.md](../30-technical-specs/deployment.md).
- **CORE-003** Voltrus Core **MUST** be **passive by default**: no control write reaches a field
  device unless control is explicitly opted in per device.
- **CORE-004** Licensing **MUST** be perpetual (lifetime) per deployment, **MUST NOT** be a
  recurring subscription, and **MUST** activate air-gapped via a
  [hardware fingerprint](../GLOSSARY.md#hardware-fingerprint). See
  [licensing-activation.md](../30-technical-specs/licensing-activation.md) and
  [licensing-and-tiers.md](./licensing-and-tiers.md).
- **CORE-005** Voltrus Core **MUST** be offline / air-gap capable as a first-class scenario:
  licensing, notifications, and BI all function without outbound internet.
- **CORE-006** Voltrus Core **SHOULD** harden unsecured [Modbus](../GLOSSARY.md#modbus) by adding
  an authentication and access-control layer in front of devices that have no native auth. See
  [modbus.md](../30-technical-specs/protocols/modbus.md).

## Differentiators

| # | Differentiator | What it means in practice |
|---|----------------|---------------------------|
| 1 | Lightweight / anti-bloat | One binary, embedded SQLite, MB-scale install — not a GB-scale JVM stack |
| 2 | Modbus security | Adds auth + access control on top of natively-unsecured Modbus (CORE-006) |
| 3 | Margin-focused SI model | `$249` perpetual replaces `$6K+` stacks; the SI keeps the spread |
| 4 | Single-binary deploy | `scp` one file, run it; no provisioning, no container orchestration |
| 5 | macOS-native companion tooling | [PLC](./ecosystem-map.md), [HMI](./ecosystem-map.md), and tools are native Mac apps for the engineer's desk |
| 6 | Edge / IoT-ready | Runs at the edge on ARM SBCs; offline-capable; passive by default |

## Strategy summary

- **Buyer:** System Integrators reselling monitoring deployments to end customers.
- **Pricing:** Perpetual per-deployment license from `$249`; four tiers
  (Free · Starter · Professional · Enterprise) — see [licensing-and-tiers.md](./licensing-and-tiers.md).
- **Moat:** Operational simplicity (single binary), price disruption, and an integrated ecosystem
  of macOS engineering tools around the Core hub — see [ecosystem-map.md](./ecosystem-map.md).
- **Brand:** JoyoDigitama — *"Tools for engineers who build the physical world."*

## Personas & use cases

Detailed buyer/user personas and field scenarios live in
[personas-and-use-cases.md](../20-product-specs/personas-and-use-cases.md).
