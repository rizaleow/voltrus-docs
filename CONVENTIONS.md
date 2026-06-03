---
title: Documentation Conventions
status: stable
audience: claude-code
related:
  - ./README.md
  - ./GLOSSARY.md
---

# Documentation Conventions

> This file defines the rules every other doc in `docs/` follows. Read it once before
> implementing against any spec. It is the contract that keeps ~50 files coherent.

## 1. Purpose of these docs

These are **buildable specifications** for cloning the Voltrus ecosystem in **Rust**. They are
written for an LLM coding agent (Claude Code), not marketing. When a spec and the original
product appear to disagree, the spec wins — but flag the discrepancy.

Architecture invariants (never violate without an explicit decision record):

- **Single static binary** per product. No JVM, no Docker requirement, no external DB server.
- **Embedded SQLite** is the only datastore for Voltrus Core. (`rusqlite` bundled.)
- **Zero mandatory runtime dependencies.** A `$4` VPS or a Raspberry Pi must run it.
- **Passive by default.** No control writes to field devices unless explicitly opted in per device.
- **Offline-capable.** Air-gapped deployment is a first-class scenario (licensing, notifications, BI).

## 2. File anatomy

Every `.md` file starts with YAML front-matter:

```yaml
---
title: Human Readable Title
status: stable | draft | needs-research
audience: claude-code
related:
  - ../relative/path/to/related.md
---
```

Then an `# H1` matching the title, a one-line summary blockquote, then content.

## 3. Requirement IDs

Every normative requirement gets a stable ID so code, tests, and other docs can reference it.

- Format: `<AREA>-<NNN>` — zero-padded 3-digit, e.g. `CORE-001`, `MB-014`, `API-007`.
- IDs are **append-only and never reused.** If a requirement is removed, mark it `DEPRECATED`, do not recycle the number.
- Cite them in code as `// impl CORE-012` and in commit messages.

Area prefixes (authoritative list):

| Prefix | Area | Spec file |
|--------|------|-----------|
| `CORE` | Core SCADA behavior | `20-product-specs/core-scada.md` |
| `ARCH` | Architecture / runtime | `10-architecture/system-architecture.md` |
| `DATA` | Data model / schema | `10-architecture/data-model.md` |
| `PIPE` | Acquisition pipeline | `10-architecture/data-pipeline.md` |
| `CFG`  | Configuration | `30-technical-specs/config-reference.md` |
| `PROTO`| Protocol abstraction | `30-technical-specs/protocols/00-protocol-abstraction.md` |
| `MB`   | Modbus | `30-technical-specs/protocols/modbus.md` |
| `MQTT` | MQTT | `30-technical-specs/protocols/mqtt.md` |
| `OPCUA`| OPC-UA | `30-technical-specs/protocols/opcua.md` |
| `S7`   | Siemens S7 | `30-technical-specs/protocols/siemens-s7.md` |
| `EIP`  | EtherNet/IP | `30-technical-specs/protocols/ethernet-ip.md` |
| `DNP3` | DNP3 | `30-technical-specs/protocols/dnp3.md` |
| `BAC`  | BACnet | `30-technical-specs/protocols/bacnet.md` |
| `FLOW` | Data Flow Engine | `30-technical-specs/data-flow-engine.md` |
| `SCR`  | Screens / dashboards | `30-technical-specs/screens-dashboards.md` |
| `API`  | REST API | `30-technical-specs/rest-api.md` |
| `SDK`  | SDKs | `30-technical-specs/sdks.md` |
| `ANL`  | Analytics / SPC | `30-technical-specs/analytics-spc.md` |
| `NOTE` | Notifications / alarms | `30-technical-specs/notifications-alarms.md` |
| `AUTH` | Auth / RBAC | `30-technical-specs/auth-rbac.md` |
| `CMPL` | Compliance / security | `30-technical-specs/compliance-security.md` |
| `HUB`  | Multi-site hub | `30-technical-specs/multisite-hub.md` |
| `OEE`  | OEE / downtime | `30-technical-specs/oee-downtime.md` |
| `BI`   | BI integration | `30-technical-specs/bi-integration.md` |
| `BKP`  | Backup / restore | `30-technical-specs/backup-restore.md` |
| `LIC`  | Licensing / activation | `30-technical-specs/licensing-activation.md` |
| `DEP`  | Deployment | `30-technical-specs/deployment.md` |
| `CLI`  | CLI surface | `40-cli/cli-reference.md` |
| `RRED` | RustRED | `20-product-specs/rustred.md` |
| `PLC`  | Voltrus PLC | `20-product-specs/voltrus-plc.md` |
| `HMI`  | Voltrus HMI | `20-product-specs/voltrus-hmi.md` |
| `TOOL` | Standalone tools | `20-product-specs/tools-*.md` |

## 4. Requirement style

Use RFC-2119 keywords in **bold**: **MUST**, **MUST NOT**, **SHOULD**, **MAY**.

```
- **MB-014** The Modbus driver **MUST** apply `scale` to the raw register value before
  threshold evaluation. Endian conversion happens first. See [data-model.md](...).
```

Prefer tables for field/endpoint/config enumerations. Prefer fenced code blocks for schemas,
JSON/YAML payloads, and Rust signatures. Avoid prose where a table or code block is clearer.

## 5. Cross-linking

- Link with relative paths and the `.md` extension: `[data model](../10-architecture/data-model.md)`.
- When you reference a requirement, link to its file: `per [MB-014](protocols/modbus.md)`.
- No dangling "as mentioned above" — every reference is an explicit link.
- `related:` front-matter lists the 2–6 most relevant neighbor files (bidirectional where sensible).

## 6. Diagrams

- Author diagrams in **Mermaid**. Inline the diagram in the relevant `.md` **and** mirror the
  source as a standalone file in [`diagrams/`](./diagrams/) with the same content.
- Keep node labels short; put detail in the prose, not the diagram.
- Validate parse with: `npx -y @mermaid-js/mermaid-cli -i diagrams/<f>.mmd -o /tmp/<f>.svg`.

## 7. Rust crate guidance

When a subsystem maps cleanly to a crate, name it inline as a **suggestion**, not a mandate:

> Suggested crates: `axum` (HTTP), `tokio` (async runtime), `rusqlite` (bundled SQLite),
> `serde`/`serde_yaml` (config), `utoipa` (OpenAPI 3.1), `tokio-modbus`, `rumqttc` (MQTT),
> `wasmtime` (sandbox), `argon2` + `jsonwebtoken` (auth), `tracing` (logging).

The canonical stack lives in [tech-stack.md](./10-architecture/tech-stack.md); defer to it.

## 8. Acceptance criteria

Every technical spec ends with an `## Acceptance Criteria` section: a flat checklist of
testable statements, each tied to one or more requirement IDs. This is the "definition of done"
an implementer or reviewing agent checks against.

```
## Acceptance Criteria
- [ ] `MB-014` Scaled value matches `raw * scale` within float tolerance for Int16/Int32/Float32.
- [ ] `MB-021` Discovery on a /24 completes within the documented timeout budget.
```

## 9. Tier gating

Features are gated by license tier: **Free · Starter · Professional · Enterprise**. Each spec
states the **minimum tier** for its feature(s) in a callout near the top. The authoritative
matrix is [licensing-and-tiers.md](./00-overview/licensing-and-tiers.md).

## 10. Versioning provenance

The original shipped features incrementally (v0.17.0 … v0.39.0). Where a feature maps to a
known original version, note it (`Origin: v0.39.0`) so the build roadmap in
[90-build/roadmap-and-milestones.md](./90-build/roadmap-and-milestones.md) can order work.
