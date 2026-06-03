---
title: Voltrus HMI — Operator Panel Designer
status: stable
audience: claude-code
related:
  - ./core-scada.md
  - ./voltrus-plc.md
  - ../30-technical-specs/screens-dashboards.md
  - ../00-overview/licensing-and-tiers.md
  - ../GLOSSARY.md
---

# Voltrus HMI — Operator Panel Designer

> A drag-and-drop [HMI](../GLOSSARY.md#hmi) designer for building operator panels, with a library
> of 38 SCADA symbols, responsive canvases, a theme editor, and live data binding. Separate
> perpetual product, **$149 lifetime**. See [GLOSSARY: Voltrus HMI](../GLOSSARY.md#voltrus-hmi).

> **Tier:** standalone product (not a Core tier), `$149` perpetual; see companion pricing in
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md).

## Distinction from Core Screens

- **HMI-001** Voltrus HMI is a **standalone designer** that **exports deployable panels**; it is
  **not** Voltrus Core [Screens](../GLOSSARY.md#screen), which are in-app dashboards managed via
  `/api/v1/screens`. See [screens-dashboards.md](../30-technical-specs/screens-dashboards.md) and
  [core-scada.md](./core-scada.md) ([CORE-031](./core-scada.md)).

| | Core Screens | Voltrus HMI |
|--|--------------|-------------|
| Where | inside Voltrus Core | separate designer product |
| Output | live in-app dashboard | exported, deployable panel |
| Editing | in Core web UI | dedicated drag-and-drop designer |
| Symbols | dashboard widgets | 38-symbol industrial library |

## Symbol library (38 SCADA symbols)

Representative symbols from the industrial widget library:

| Category | Symbols |
|----------|---------|
| Vessels | tanks, silos, hoppers, reactors |
| Rotating | pumps, motors, fans, compressors |
| Flow control | valves (gate/ball/check), actuators |
| Piping | pipes, elbows, tees, flanges |
| Instruments | gauges, meters, dials, level indicators |
| Discrete | switches, push buttons, indicator lamps |
| Display | numeric readouts, bar graphs, trend mini-charts |

- **HMI-010** The designer **MUST** ship a library of **38** SCADA symbols; each symbol **MUST**
  expose bindable properties (value, state, color, label) for live data binding.

## Responsive canvases & themes

- **HMI-020** A panel **MUST** support multiple responsive canvases (**desktop / tablet / mobile**)
  so one design renders across form factors.
- **HMI-021** The **theme editor** **MUST** let a designer define a reusable palette (colors,
  fonts, symbol styling) applied panel-wide.

## Live data binding

- **HMI-030** A widget **MUST** bind to a **tag source**: a [Tag](../GLOSSARY.md#tag) from
  [Voltrus Core](./core-scada.md) or [Voltrus PLC](./voltrus-plc.md).
- **HMI-031** Binding **MUST** support live updates (Core SSE / PLC tag stream) so symbols animate
  with current values.
- **HMI-032** Write-back from a control symbol (e.g. a button) **MUST** respect Core's
  passive-by-default rule ([CORE-003](./core-scada.md)) — only allowed on explicitly writable tags.

## Workflow & file format

Design operator panels → **export** → **deploy**.

- **HMI-040** A project **MUST** persist as a `.vhmi` **JSON** document containing canvases, placed
  symbols, bindings, and theme.
- **HMI-041** Export **MUST** produce a deployable panel artifact that renders against a configured
  Core/PLC tag source without requiring the designer at runtime.

## Tag-source integration

- **HMI-050** The designer **MUST** discover available tags from a connected Core instance
  (via [rest-api.md](../30-technical-specs/rest-api.md)) or a PLC tag table
  ([voltrus-plc.md](./voltrus-plc.md)) and present them for binding.

## Technology

- **HMI-060** Suggested implementation: a **Tauri** shell with a **web canvas** (HTML/SVG) renderer
  for symbols and bindings. Voltrus HMI is a **separate product** from Core. Defer toolchain to
  [tech-stack.md](../10-architecture/tech-stack.md).

Origin: standalone companion product (see
[roadmap-and-milestones.md](../90-build/roadmap-and-milestones.md), M11).

## Acceptance Criteria
- [ ] `HMI-001` HMI panels are distinct from Core Screens (exported artifact vs in-app dashboard).
- [ ] `HMI-010` The symbol palette contains 38 SCADA symbols, each with bindable properties.
- [ ] `HMI-020` One design renders correctly on desktop, tablet, and mobile canvases.
- [ ] `HMI-030/031` A symbol bound to a Core/PLC tag animates with live values.
- [ ] `HMI-032` A control symbol can write only to explicitly writable tags.
- [ ] `HMI-040/041` Saving produces a `.vhmi` JSON; export yields a runtime panel needing no designer.
- [ ] `HMI-050` The designer lists tags discovered from a connected Core or PLC source.
