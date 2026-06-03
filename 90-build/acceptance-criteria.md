---
title: Cross-Cutting Acceptance Criteria
status: stable
audience: claude-code
related:
  - ./roadmap-and-milestones.md
  - ../10-architecture/system-architecture.md
  - ../10-architecture/data-model.md
  - ../00-overview/licensing-and-tiers.md
  - ../30-technical-specs/rest-api.md
---

# Cross-Cutting Acceptance Criteria

> The system-wide "definition of done" — checklists that span multiple specs. This **complements**
> the per-file `## Acceptance Criteria` sections; it does **not** duplicate them. It aggregates only
> the **cross-cutting** invariants. Each item references the owning spec(s). This file is **meta**
> (no requirement-ID prefix).

## (a) Architecture invariants

Owner: [system-architecture.md](../10-architecture/system-architecture.md),
[CONVENTIONS.md §1](../CONVENTIONS.md), [core-scada.md](../20-product-specs/core-scada.md).

- [ ] Single static binary builds for **linux / windows / arm** with no external runtime deps
  ([CORE-001](../20-product-specs/core-scada.md)).
- [ ] No JVM, no Docker requirement, no external DB server; the only datastore is one embedded
  SQLite file ([CORE-002](../20-product-specs/core-scada.md), [DATA-001](../10-architecture/data-model.md)).
- [ ] **Cold start < 1s** and the product runs on a **$4 VPS / Raspberry Pi** reference target
  ([CORE-005](../20-product-specs/core-scada.md), [deployment.md](../30-technical-specs/deployment.md)).
- [ ] The web UI is embedded and served on port 3000 ([CORE-005](../20-product-specs/core-scada.md)).

## (b) Security baseline

Owner: [auth-rbac.md](../30-technical-specs/auth-rbac.md),
[compliance-security.md](../30-technical-specs/compliance-security.md),
[protocols/00-protocol-abstraction.md](../30-technical-specs/protocols/00-protocol-abstraction.md),
[rustred.md](../20-product-specs/rustred.md).

- [ ] **Passive by default**: no control write reaches a device unless explicitly opted in
  ([CORE-003](../20-product-specs/core-scada.md)).
- [ ] Passwords are **Argon2id** hashed ([DATA-030](../10-architecture/data-model.md)).
- [ ] API keys are stored **hashed**, plaintext shown once ([DATA-031](../10-architecture/data-model.md)).
- [ ] The **audit trail is immutable** — UPDATE/DELETE on `audit_log` fails
  ([DATA-040](../10-architecture/data-model.md)).
- [ ] **WASM sandbox limits** hold for RustRED custom nodes (no fs/network without capability)
  ([RRED-040/041](../20-product-specs/rustred.md)).
- [ ] **Per-protocol feature compilation**: a driver excluded by Cargo feature is absent from the
  binary ([protocols/00-protocol-abstraction.md](../30-technical-specs/protocols/00-protocol-abstraction.md),
  [RRED-042](../20-product-specs/rustred.md)).

## (c) Data integrity

Owner: [data-model.md](../10-architecture/data-model.md),
[data-pipeline.md](../10-architecture/data-pipeline.md),
[backup-restore.md](../30-technical-specs/backup-restore.md).

- [ ] All timestamps are **epoch-ms UTC** in every table ([DATA-004](../10-architecture/data-model.md)).
- [ ] SQLite runs in **WAL** mode with `synchronous=NORMAL` ([DATA-003](../10-architecture/data-model.md)).
- [ ] Backups are **consistent** snapshots via the SQLite online-backup API while running
  ([DATA-060](../10-architecture/data-model.md), [backup-restore.md](../30-technical-specs/backup-restore.md)).
- [ ] **Retention / downsampling** is correct: raw→hourly→daily rolls per tier with no data loss in
  retained windows ([DATA-022/023](../10-architecture/data-model.md),
  [data-pipeline.md](../10-architecture/data-pipeline.md)).

## (d) API contract

Owner: [rest-api.md](../30-technical-specs/rest-api.md), [sdks.md](../30-technical-specs/sdks.md),
[cli-reference.md](../40-cli/cli-reference.md).

- [ ] The **OpenAPI 3.1** document validates and `./voltrus --dump-openapi` emits it
  ([CLI-008](../40-cli/cli-reference.md)).
- [ ] **Python and TypeScript SDKs generate** from the OpenAPI contract and round-trip a request
  ([sdks.md](../30-technical-specs/sdks.md)).
- [ ] **SSE** delivers live Tag updates to dashboards and the Multi-Site Hub
  ([screens-dashboards.md](../30-technical-specs/screens-dashboards.md),
  [multisite-hub.md](../30-technical-specs/multisite-hub.md)).

## (e) Tier gating

Owner: [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md),
[licensing-activation.md](../30-technical-specs/licensing-activation.md).

- [ ] Every feature is gated exactly as in the authoritative matrix; configuring a feature above the
  active tier is **refused with a tier-upgrade error**
  ([LIC-003/011](../00-overview/licensing-and-tiers.md), [CORE-020](../20-product-specs/core-scada.md)).
- [ ] The effective tag ceiling is `min(tier limit, hardware limit)`
  ([LIC-020](../00-overview/licensing-and-tiers.md), [DATA-012](../10-architecture/data-model.md)).
- [ ] Air-gapped activation binds to the hardware fingerprint (fuzzy 3-of-5)
  ([LIC-002](../00-overview/licensing-and-tiers.md),
  [licensing-activation.md](../30-technical-specs/licensing-activation.md)).

## (f) Docs / code traceability

Owner: [CONVENTIONS.md §3/§8](../CONVENTIONS.md), this file,
[roadmap-and-milestones.md](./roadmap-and-milestones.md).

- [ ] Every requirement ID (`<AREA>-NNN`) has an **implementation** (cited `// impl <ID>`) and at
  least one **test** asserting it.
- [ ] No requirement ID is reused; removed requirements are marked `DEPRECATED`
  ([CONVENTIONS.md §3](../CONVENTIONS.md)).
- [ ] Each spec's per-file `## Acceptance Criteria` items map 1:1 to requirement IDs in that spec.
- [ ] Every milestone in [roadmap-and-milestones.md](./roadmap-and-milestones.md) is "done" only when
  its referenced specs' acceptance criteria pass.
