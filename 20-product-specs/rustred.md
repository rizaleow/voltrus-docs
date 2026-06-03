---
title: RustRED — Flow Automation Runtime
status: stable
audience: claude-code
related:
  - ./core-scada.md
  - ../30-technical-specs/data-flow-engine.md
  - ../GLOSSARY.md
  - ../00-overview/ecosystem-map.md
---

# RustRED — Flow Automation Runtime

> A standalone, open-source (**AGPL-3.0**) Rust reimplementation of Node-RED: a general-purpose
> flow-automation runtime with a node/wire message-passing model and WASM plugin sandboxing.
> See [GLOSSARY: RustRED](../GLOSSARY.md#rustred).

## Distinction from Voltrus Core's Data Flow Engine

RustRED is a **separate binary and separate repository** from Voltrus Core. It is not the
in-core [Data Flow Engine](../GLOSSARY.md#data-flow-engine).

| | [Data Flow Engine](../30-technical-specs/data-flow-engine.md) | RustRED |
|--|------------------|---------|
| Lives in | Voltrus Core binary | its own binary / repo |
| Scope | tag-data automation inside Core | general flow automation |
| Capacity | capped: 8 node types, 2 triggers | open node catalog, custom WASM nodes |
| Licensing | Core tier (Starter+) | AGPL-3.0, free |
| Model | JSON flows over Core Tags | Node-RED node/wire `msg` flows |

- **RRED-001** RustRED **MUST** ship as a separate single binary and **MUST NOT** be required for
  Voltrus Core to function. Cross-reference [data-flow-engine.md](../30-technical-specs/data-flow-engine.md).
- **RRED-002** RustRED **MUST** be licensed AGPL-3.0; Voltrus Core **MUST NOT** statically link it
  in a way that imposes AGPL on Core.

## Performance targets

Measured against Node-RED on the same reference flow.

| Metric | Node-RED | RustRED target |
|--------|----------|----------------|
| Binary size | n/a (Node + npm) | ~9.2 MB single binary |
| Resident memory | ~129 MB | ~17.2 MB (**7.5× less**) |
| CPU per workload | baseline | **2.4× less** |
| Messages/sec | baseline | **10× more** |

- **RRED-010** A default install **MUST** stay within ~17.2 MB resident RAM and ship as a
  ~9.2 MB **zero-dependency single binary** (no Node.js, no npm).

## Flow model

RustRED is a message-passing runtime. **Nodes** have typed **inputs** and **outputs**; **`msg`**
objects flow along **wires** connecting an output port to one or more input ports.

- **RRED-020** A flow **MUST** be a directed graph of nodes connected by wires; a node emits a
  `msg` on an output port, and the runtime **MUST** deliver a clone to every wired input port.
- **RRED-021** A `msg` **MUST** be a JSON-shaped object carrying at least `payload`, with
  additional properties preserved end-to-end (Node-RED `msg` semantics).
- **RRED-022** Node execution **SHOULD** be async over [`tokio`]; a slow node **MUST NOT** block
  unrelated branches of the graph.

## Built-in node types

Each maps to a Node-RED equivalent.

| Node | Direction | Purpose | Node-RED equivalent |
|------|-----------|---------|---------------------|
| `inject` | source | manual / timed `msg` injection | inject |
| `function` | transform | user logic (sandboxed, see WASM) | function |
| `http_in` | source | HTTP endpoint trigger | http in |
| `http_out` | sink | HTTP request / response | http request |
| `modbus` | source/sink | Modbus TCP/RTU read/write | node-red-contrib-modbus |
| `mqtt` | source/sink | publish/subscribe (built-in broker) | mqtt in / mqtt out |
| `postgres` | sink/source | SQL query / insert | node-red-contrib-postgres |
| `debug` | sink | inspect `msg` in editor | debug |
| `switch` | route | route `msg` by condition | switch |
| `change` | transform | set/move/delete `msg` properties | change |

- **RRED-030** The `mqtt` node **MUST** support both connecting to an external broker and using the
  **built-in broker** (`rumqttd`); see [protocols/mqtt.md](../30-technical-specs/protocols/mqtt.md).
- **RRED-031** The `modbus` node **MUST** support TCP and RTU master operations; see
  [protocols/modbus.md](../30-technical-specs/protocols/modbus.md).
- **RRED-032** The `postgres` node **MUST** use parameterized queries (no string interpolation of
  `msg` values).

## Custom node sandboxing (WASM)

- **RRED-040** Custom and `function` nodes **MUST** execute inside a **WASM** sandbox
  (`wasmtime`); host capabilities (network, fs, time) **MUST** be explicitly granted per node.
- **RRED-041** Sandboxing **MUST** prevent supply-chain attacks: a malicious node **MUST NOT**
  reach the host filesystem, network, or other nodes' state without a declared capability.
- **RRED-042** The binary **MUST** be compilable with **only the needed protocol nodes** (Cargo
  features) to minimize attack surface — mirrors per-protocol feature compilation in Core.

## Node-RED compatibility

- **RRED-050** RustRED **MUST** import a Node-RED `flows.json`, mapping recognized node types to
  their RustRED equivalents and reporting unmapped nodes rather than failing the whole import.

## Flow editor UI

- **RRED-060** RustRED **MUST** serve a Node-RED-style **canvas editor** over HTTP (`axum`): a
  palette of node types, drag-to-place nodes, drag-to-connect wires, a deploy action, and a debug
  sidebar showing `debug`-node output.
- **RRED-061** The editor **MUST** be embedded in the binary (no external web server) and **MAY**
  be disabled via config for headless deployments.

## Deployment

- **RRED-070** RustRED **MUST** deploy as a single binary with the flow file alongside it;
  protocol nodes are protocol-native (Modbus TCP/RTU, MQTT broker, PostgreSQL) and require no
  external bridges.

Suggested crates (defer to [tech-stack.md](../10-architecture/tech-stack.md)): `tokio`, `axum`
(editor UI), `rumqttc`/`rumqttd` (MQTT client + broker), `tokio-modbus`, `tokio-postgres`,
`wasmtime` (sandbox).

## Acceptance Criteria
- [ ] `RRED-001/002` RustRED builds as a separate AGPL-3.0 binary; Core runs without it.
- [ ] `RRED-010` Default resident RAM ≤ ~17.2 MB; binary ≤ ~9.2 MB; no Node.js/npm at runtime.
- [ ] `RRED-020/021` A wired flow delivers cloned `msg` objects (with preserved properties) to all downstream inputs.
- [ ] `RRED-030` The `mqtt` node works against both an external broker and the embedded `rumqttd` broker.
- [ ] `RRED-040/041` A `function`/custom node cannot touch fs/network without a declared capability (sandbox escape test fails).
- [ ] `RRED-042` Building with a protocol feature off excludes that node from the binary.
- [ ] `RRED-050` A representative Node-RED `flows.json` imports, mapping known nodes and listing unmapped ones.
- [ ] `RRED-060` The canvas editor places nodes, draws wires, deploys, and shows debug output.
