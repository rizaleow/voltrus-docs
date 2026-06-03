---
title: Voltrus PLC — IDE & softPLC Runtime
status: stable
audience: claude-code
related:
  - ./core-scada.md
  - ./voltrus-hmi.md
  - ../30-technical-specs/protocols/00-protocol-abstraction.md
  - ../00-overview/licensing-and-tiers.md
  - ../GLOSSARY.md
---

# Voltrus PLC — IDE & softPLC Runtime

> A native macOS PLC IDE plus an embedded [softPLC](../GLOSSARY.md#plc) runtime for **IEC 61131-3
> Structured Text**, with AI-assisted programming. Separate perpetual product, **$149 lifetime**,
> **v1.0**. See [GLOSSARY: Voltrus PLC](../GLOSSARY.md#voltrus-plc).

> **Tier:** standalone product (not a Core tier), `$149` perpetual; see companion pricing in
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md).

## Scope

- **PLC-001** v1.0 **MUST** support IEC 61131-3 **Structured Text (ST)** as the authoring language.
- **PLC-002** The other IEC 61131-3 languages — Ladder Diagram (LD), Function Block Diagram (FBD),
  Sequential Function Chart (SFC), Instruction List (IL) — are **roadmap** and **MAY** be added
  post-v1.0; v1.0 **MUST NOT** block on them.

## softPLC runtime

The runtime executes a classic [scan cycle](../GLOSSARY.md#scan-cycle).

- **PLC-010** Each scan **MUST** run **read inputs → execute ST program → write outputs** in order.
- **PLC-011** The runtime **MUST** maintain a **tag/variable table** holding input, output, and
  internal variables with IEC types (`BOOL`, `INT`, `REAL`, …).
- **PLC-012** Execution **MUST** be **cyclic** at a configurable **scan rate** (e.g. 10–1000 ms);
  the runtime **MUST** report scan overrun when a cycle exceeds its budget.
- **PLC-013** Inputs **MUST** be sampled into an image at cycle start and outputs flushed at cycle
  end (consistent process image — no mid-scan I/O tearing).

## Multi-driver I/O

- **PLC-020** The runtime **MUST** map variables to physical I/O via multiple drivers (Modbus and
  others), reusing the protocol abstraction in
  [protocols/00-protocol-abstraction.md](../30-technical-specs/protocols/00-protocol-abstraction.md)
  and [protocols/modbus.md](../30-technical-specs/protocols/modbus.md).
- **PLC-021** An **I/O mapping config** **MUST** bind each ST variable to a driver address
  (e.g. Modbus register), direction, type, scale, and endian.

## AI-assisted programming

- **PLC-030** The IDE **SHOULD** offer LLM-assisted ST authoring: completion, scaffold generation,
  and explain/fix of compile errors. AI assistance **MUST** be optional and **MUST NOT** be
  required to compile or run a program.
- **PLC-031** AI features **MUST** degrade gracefully offline (the [air-gapped](../CONVENTIONS.md)
  scenario): the IDE and runtime **MUST** remain fully usable with AI disabled.

## Project structure & file formats

Proposed formats (defer final layout to implementation):

| Artifact | Format | Purpose |
|----------|--------|---------|
| `*.vplc` | JSON/TOML | project manifest: targets, scan rate, file list |
| `*.st` | text | Structured Text source files |
| `io-map.yaml` | YAML | variable ↔ driver-address bindings (PLC-021) |

- **PLC-040** A `.vplc` project **MUST** be self-describing: opening it **MUST** restore source
  files, the variable table, the I/O map, and scan settings without external state.

## Relationship to Core & HMI

- **PLC-050** Voltrus PLC runs the **control logic** and **exposes its tags**; Voltrus Core **MAY**
  poll those tags as a device, and [Voltrus HMI](./voltrus-hmi.md) widgets **MAY** bind to them.
  See [core-scada.md](./core-scada.md) and [voltrus-hmi.md](./voltrus-hmi.md).
- **PLC-051** Tags exposed to Core **MUST** be exposed over a Core-supported protocol (e.g. Modbus
  TCP server), so Core treats the PLC as an ordinary [field device](../GLOSSARY.md#field-device).
- **PLC-052** Per Core's passive-by-default invariant
  ([CORE-003](./core-scada.md)), Core **MUST NOT** write PLC tags unless the binding is explicitly
  marked writable.

## Technology

- **PLC-060** Voltrus PLC is a **separate product** from Core. Suggested split: a **Rust** core
  runtime (scan engine, ST interpreter/compiler, drivers) wrapped by a native macOS UI
  (**Swift** or **Tauri**). Defer crate/toolchain choices to
  [tech-stack.md](../10-architecture/tech-stack.md).

Origin: v1.0 of a standalone companion product (see
[roadmap-and-milestones.md](../90-build/roadmap-and-milestones.md), M11).

## Acceptance Criteria
- [ ] `PLC-001/002` ST programs compile and run; LD/FBD/SFC/IL are documented as roadmap, not shipped.
- [ ] `PLC-010/013` A scan executes read→execute→write with a consistent process image (no mid-scan tearing).
- [ ] `PLC-012` Scan rate is configurable and overruns are reported.
- [ ] `PLC-020/021` A variable maps to a Modbus register via the I/O map and reflects live I/O.
- [ ] `PLC-031` The IDE and runtime work fully with AI disabled / offline.
- [ ] `PLC-040` Reopening a `.vplc` restores sources, variable table, I/O map, and scan settings.
- [ ] `PLC-050/052` Core polls PLC tags as a device and cannot write them unless explicitly writable.
