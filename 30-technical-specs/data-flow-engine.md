---
title: Data Flow Engine
status: stable
audience: claude-code
related:
  - ../10-architecture/data-model.md
  - ./rest-api.md
  - ./notifications-alarms.md
  - ../20-product-specs/rustred.md
  - ../GLOSSARY.md
---

# Data Flow Engine

> The in-core, JSON-defined, low-code pipeline system that transforms Tag data without scripting:
> 8 node types, 2 trigger types, an expression engine, and optional WASM-sandboxed custom scripts.
> Flow outputs become [Virtual Data Sources](../GLOSSARY.md#virtual-data-source) that appear in
> dashboards and the SSE stream. Every run is logged to SQLite.

> **Minimum tier: Starter.** · Origin: v0.17.0.

The Data Flow Engine is **distinct** from [RustRED](../20-product-specs/rustred.md), the standalone
open-source Node-RED-style runtime. RustRED is a separate binary with its own node/wire model; the
Data Flow Engine lives inside Voltrus Core and operates directly on Tags. See
[GLOSSARY: Data Flow Engine](../GLOSSARY.md#data-flow-engine) vs [RustRED](../GLOSSARY.md#rustred).

Suggested crates: `serde_json` (definitions), `wasmtime` (script sandbox), an embedded expression
evaluator. Defer to [tech-stack.md](../10-architecture/tech-stack.md).

## Node types

- **FLOW-001** The engine **MUST** support these 8 node types:

| Node | Purpose |
|------|---------|
| `filter` | Pass or drop the message based on conditions on Tag values. |
| `transform` | Map/rename/rescale values into a new shape. |
| `threshold` | Emit an event when a value crosses a configured threshold (rising/falling). |
| `lookup` | Resolve a value against reference/external data (table, map, or external source). |
| `expression` | Evaluate a math/logic expression (see [expression engine](#expression-engine)). |
| `data_source_out` | Write the result to a [Virtual Data Source](../GLOSSARY.md#virtual-data-source) Tag. |
| `http_out` | HTTP `POST` to a URL / webhook. |
| `alarm_out` | Raise an [Alarm](../GLOSSARY.md#alarm). |

## Trigger types

- **FLOW-002** A flow **MUST** declare exactly one trigger. Two trigger types are supported:

| Trigger | Fires when |
|---------|-----------|
| `modbus` | A matching device/metric (Tag) updates. Matches by `device_id` + `metric`/`tag`. |
| `timer` | A fixed interval elapses (`interval_secs`). |

The trigger type is persisted in [`flows.trigger_type`](../10-architecture/data-model.md#flows-flow_runs).
(The key is `modbus` for historical reasons; it matches any device-sourced Tag update.)

## Expression engine

- **FLOW-010** The expression engine (v2) **MUST** support:
  - **Dot notation** to reference Tag fields: `tank.level`, `pump.status`.
  - **Comparisons**: `==`, `!=`, `<`, `<=`, `>`, `>=`.
  - **Logical operators**: `&&`, `||`, `!`.
  - **Arithmetic**: `+ - * / %` with standard precedence and parentheses.
  - **Multi-argument functions**.
  - **Built-ins**: `if(cond, a, b)`, `clamp(x, lo, hi)`, `round(x, ndigits)`, `avg(...)`.

```text
if(tank.level > 80, clamp(tank.level, 0, 100), 0)
round(avg(line1.kw, line2.kw, line3.kw), 1)
```

## Flow outputs as Virtual Data Sources

- **FLOW-020** A `data_source_out` node **MUST** create/update a Tag with
  [`is_virtual=1`](../10-architecture/data-model.md#tags) and `flow_id` set to the owning flow.
- **FLOW-021** Virtual Tags **MUST** appear in dashboards and the SSE stream identically to
  device-sourced Tags. See [screens-dashboards.md](./screens-dashboards.md) and
  [rest-api.md](./rest-api.md).

## Execution logging

- **FLOW-030** Every flow execution **MUST** append a row to
  [`flow_runs`](../10-architecture/data-model.md#flows-flow_runs) with `started_at`, `duration_us`,
  `status` (`ok`/`error`), and a per-node trace in `log_json`.
- **FLOW-031** Run history **MUST** be queryable via the REST API (see [REST CRUD](#rest-crud)).

## Flow definition

- **FLOW-040** A flow definition **MUST** be stored as JSON in
  [`flows.definition_json`](../10-architecture/data-model.md#flows-flow_runs). The shape is a node
  list plus directed wiring between node ids.

Example — *"when tank > 80%, POST to Slack"* (a `threshold` feeding an `http_out`):

```json
{
  "name": "tank-high-slack",
  "trigger": { "type": "modbus", "device_id": 3, "metric": "tank_level" },
  "nodes": [
    {
      "id": "n1",
      "type": "threshold",
      "config": { "input": "tank_level", "op": ">", "value": 80, "edge": "rising" }
    },
    {
      "id": "n2",
      "type": "http_out",
      "config": {
        "url": "https://hooks.slack.com/services/T000/B000/XXXX",
        "method": "POST",
        "body": { "text": "Tank level high: {{tank_level}}%" }
      }
    }
  ],
  "wires": [ { "from": "n1", "to": "n2" } ]
}
```

## Node graph

```mermaid
flowchart LR
    TRIG[modbus trigger\ntank_level] --> THR{threshold\n> 80%}
    THR -->|crossed| EXPR[expression\npct = level / cap * 100]
    EXPR --> HTTP[http_out\nPOST Slack webhook]
    THR -->|crossed| ALRM[alarm_out\ncritical]
    EXPR --> DSO[data_source_out\nvirtual tag: tank_pct]
    DSO --> SSE[SSE stream + dashboard]
```

The same diagram is mirrored at [diagrams/data-flow-engine.mmd](../diagrams/data-flow-engine.mmd).

## WASM custom scripts

- **FLOW-050** Custom scripts **MUST** run inside a `wasmtime` sandbox with enforced CPU (fuel /
  epoch interruption) and memory limits; a script exceeding limits **MUST** be terminated and the
  run marked `error`. Origin: v0.25.0+.
- **FLOW-051** Sandboxed scripts **MUST NOT** access the host filesystem or network except through
  explicit engine-provided host functions (e.g. emit value, log).

## Node-RED importer

- **FLOW-060** The engine **MUST** import a Node-RED `flows.json`, converting compatible nodes into
  Voltrus Tags + flow rules and reporting unsupported nodes rather than failing silently. Origin:
  v0.32.0. This is an import path only; runtime semantics remain Voltrus-native (not RustRED).

## Web UI flow editor

- **FLOW-070** The web UI **MUST** provide a visual flow editor supporting: dragging nodes from a
  palette onto a canvas, an inline configuration sidebar per selected node, flow testing against
  live or sample data, and a minimap for large graphs.

## REST CRUD

- **FLOW-080** Flows **MUST** be manageable over the REST API. See [rest-api.md](./rest-api.md).

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/flows` | List flows. |
| `POST` | `/api/v1/flows` | Create a flow from a `definition_json`. |
| `GET` | `/api/v1/flows/{id}` | Get one flow. |
| `PUT` | `/api/v1/flows/{id}` | Update a flow. |
| `DELETE` | `/api/v1/flows/{id}` | Delete a flow. |
| `POST` | `/api/v1/flows/{id}/start` | Enable execution. |
| `POST` | `/api/v1/flows/{id}/stop` | Disable execution. |
| `POST` | `/api/v1/flows/{id}/test` | Dry-run against sample/live input, no persistence. |
| `GET` | `/api/v1/flows/{id}/run-history` | List recent `flow_runs` for this flow. |

## Acceptance Criteria
- [ ] `FLOW-001` All 8 node types (`filter`, `transform`, `threshold`, `lookup`, `expression`, `data_source_out`, `http_out`, `alarm_out`) are implemented.
- [ ] `FLOW-002` A flow with a `modbus` trigger fires on matching Tag update; a `timer` trigger fires on interval.
- [ ] `FLOW-010` The expression engine evaluates dot notation, comparisons, logical/arithmetic ops, and `if/clamp/round/avg`.
- [ ] `FLOW-020` A `data_source_out` node creates a Tag with `is_virtual=1` and the correct `flow_id`.
- [ ] `FLOW-021` A virtual Tag streams over SSE and renders on a dashboard like a device Tag.
- [ ] `FLOW-030` Each execution appends a `flow_runs` row with `duration_us`, `status`, and `log_json`.
- [ ] `FLOW-040` The "tank > 80% → Slack" example loads, validates, and runs end-to-end.
- [ ] `FLOW-050` A runaway WASM script is killed by the CPU/memory limit and the run is marked `error`.
- [ ] `FLOW-060` A Node-RED `flows.json` imports, mapping supported nodes and reporting unsupported ones.
- [ ] `FLOW-070` The flow editor supports drag-from-palette, inline config, testing, and minimap.
- [ ] `FLOW-080` All listed `/api/v1/flows` endpoints (CRUD + start/stop/test/run-history) respond per contract.
