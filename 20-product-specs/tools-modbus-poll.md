---
title: Modbus Poll (macOS)
status: stable
audience: claude-code
related:
  - ../30-technical-specs/protocols/modbus.md
  - ./tools-protocol-and-db.md
  - ../30-technical-specs/deployment.md
  - ../00-overview/licensing-and-tiers.md
---

# Modbus Poll (macOS)

> A native macOS [Modbus](../GLOSSARY.md#modbus) TCP + RTU **master and slave/simulator** tool,
> **$9.99 one-time**. Used to test and simulate devices during Voltrus Core driver development.
> See [GLOSSARY: Modbus Poll](../GLOSSARY.md#modbus-poll).

> **Tier:** standalone product, `$9.99` perpetual; see companion pricing in
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md).

## Modes

- **TOOL-001** Modbus Poll **MUST** provide a **master mode**: connect to and **poll** a Modbus
  device (TCP or RTU), reading and writing coils/registers. See
  [protocols/modbus.md](../30-technical-specs/protocols/modbus.md).
- **TOOL-002** Modbus Poll **MUST** provide a **slave/simulator mode**: **emulate** a Modbus device
  serving a configurable register map, so a Core driver can be developed without real hardware.
- **TOOL-003** Both modes **MUST** support **Modbus TCP and Modbus RTU** (serial).

## Device templates

- **TOOL-010** The simulator **MUST** ship register-map templates for common devices so testers can
  emulate realistic behavior:

| Template | Device type |
|----------|-------------|
| `PM5560` | Schneider PowerLogic power meter |
| `SMA` | SMA solar inverter |
| `ABB` | ABB drive / meter |

## UI

- **TOOL-020** The UI **MUST** include a **register table view** showing live coil/register values
  with address, type, and engineering value.
- **TOOL-021** The UI **MUST** support **read** and **write** of individual registers/coils.
- **TOOL-022** The UI **MUST** provide **logging** of requests/responses for protocol debugging.

## CLI simulator

- **TOOL-030** Modbus Poll **MUST** ship a headless CLI simulator entrypoint
  `./modbus-sim --port <PORT>` (e.g. `./modbus-sim --port 5020`) that serves a register map on the
  given TCP port — this is the command referenced in Core deployment/troubleshooting docs. See
  [deployment.md](../30-technical-specs/deployment.md).

## Relationship to Core

- **TOOL-040** Modbus Poll is a developer/integrator tool: it lets a Core driver author validate
  scaling, endianness, and unit-id handling against a simulated device before touching real
  hardware. It mirrors the semantics in
  [protocols/modbus.md](../30-technical-specs/protocols/modbus.md)
  (decode order endian→scale per [MB-014](../30-technical-specs/protocols/modbus.md)).

Suggested crate: `tokio-modbus` (defer to [tech-stack.md](../10-architecture/tech-stack.md)).

## Acceptance Criteria
- [ ] `TOOL-001/002` Master mode polls a live device; slave mode emulates one serving a register map.
- [ ] `TOOL-003` Both TCP and RTU transports work in both modes.
- [ ] `TOOL-010` PM5560, SMA, and ABB templates load and serve representative registers.
- [ ] `TOOL-020/021/022` Register table shows live values; read/write and request logging work.
- [ ] `TOOL-030` `./modbus-sim --port 5020` serves a register map a Core Modbus driver can poll.
