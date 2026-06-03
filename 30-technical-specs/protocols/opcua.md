---
title: OPC-UA Protocol Driver
status: stable
audience: claude-code
related:
  - ./00-protocol-abstraction.md
  - ../../10-architecture/data-model.md
  - ../config-reference.md
---

# OPC-UA Protocol Driver

> OPC Unified Architecture client: connect to a server, browse its address space, and subscribe
> to variable nodes mapped to Tags. An implementation of the
> [ProtocolDriver](./00-protocol-abstraction.md) contract.

> **Minimum tier:** Professional. Gated per
> [licensing-and-tiers.md](../../00-overview/licensing-and-tiers.md); building below tier returns
> `ProtocolNotCompiled`/feature-disabled.

Suggested crate: [`opcua`](https://docs.rs/opcua) (the `opcua::client` module). Registry key
`opcua`; Cargo feature `opcua` (off by default — [PROTO-021](./00-protocol-abstraction.md)).

## 1. Connection & security

- **OPCUA-001** The driver **MUST** connect using `address = "opc.tcp://host:port/path"`.
  Endpoint discovery (`GetEndpoints`) **SHOULD** be used to select a matching secure endpoint.
- **OPCUA-002** `config_json` carries security and auth:

| Key | Values | Meaning |
|-----|--------|---------|
| `security_policy` | `None`/`Basic256Sha256`/`Aes128Sha256RsaOaep`/`Aes256Sha256RsaPss` | message security |
| `security_mode` | `None`/`Sign`/`SignAndEncrypt` | |
| `auth` | `anonymous`/`username`/`certificate` | identity token type |
| `username`,`password` | string | when `auth: username` |
| `client_cert`,`client_key` | path | client application certificate (PKI) |
| `trust_server_cert` | bool | auto-trust server cert (default `false`) |

- **OPCUA-003** For production the driver **SHOULD** use `Basic256Sha256` + `SignAndEncrypt`;
  `security_policy: None` **MUST** require an explicit opt-in flag and a config-load warning.

## 2. Browsing the address space

- **OPCUA-010** The driver **MUST** support browsing from a starting NodeId (default `Objects`
  folder `i=85`) so the Web UI can present the server's tree for tag selection. Browse results
  expose `node_id`, `display_name`, `node_class`, and `data_type`.
- **OPCUA-011** A CLI/Web "browse" action **MAY** be offered: list child nodes under a NodeId for
  interactive mapping during **Devices → Add Device**.

## 3. NodeId → tag mapping

| Field | Values | Meaning |
|-------|--------|---------|
| `node_id` | string | OPC-UA NodeId, e.g. `ns=2;s=Channel1.Device1.Tag1` or `ns=3;i=1001` |
| `name` | string | Voltrus tag name |
| `data_type` | `Float32`/`Int32`/… | coercion target |
| `scale` | float | post-read multiplier |
| `unit` | string | display unit |
| `sampling_ms` | integer | server-side sampling interval (default = `interval_ms`) |

- **OPCUA-020** The driver **MUST** create a **Subscription** with **MonitoredItems** for each
  mapped `node_id` (push model), and **MUST** also support `read_tags` via the `Read` service for
  on-demand reads / the cached-last-value contract
  ([PROTO-010](./00-protocol-abstraction.md)). `capabilities().supports_subscribe = true`.
- **OPCUA-021** The OPC-UA `StatusCode` of each value **MUST** map to `Quality`
  (`Good`→`Good`, uncertain→`Stale`, bad→`Bad`). Decode order is **read → coerce → scale →
  threshold** (threshold downstream), per [DATA-011](../../10-architecture/data-model.md#tags).

## 4. Writes

- **OPCUA-030** `write_tag` uses the `Write` service and is gated by
  [PROTO-030](./00-protocol-abstraction.md) (`writes_enabled`). The engineering value is un-scaled
  and coerced to the node's source `data_type` before writing.

## 5. Configuration example

Configured via **Devices → Add Device** or `config.yaml`:

```yaml
devices:
  - name: Line 1 OPC Server
    protocol: opcua
    address: "opc.tcp://192.168.1.50:4840/UA/Server"
    interval_ms: 1000
    enabled: true
    writes_enabled: false
    config:
      security_policy: Basic256Sha256
      security_mode: SignAndEncrypt
      auth: username
      username: voltrus
      password: "${OPCUA_PASSWORD}"
      client_cert: /etc/voltrus/certs/client.der
      client_key: /etc/voltrus/certs/client.pem
      trust_server_cert: false
    tags:
      - name: Oven_Temp
        node_id: "ns=2;s=Line1.Oven.Temperature"
        data_type: Float32
        unit: "°C"
        sampling_ms: 500
        warning_threshold: 220
        critical_threshold: 250
      - name: Conveyor_Speed
        node_id: "ns=2;s=Line1.Conveyor.Speed"
        data_type: Float32
        unit: "m/s"
```

## Acceptance Criteria
- [ ] `OPCUA-001` Driver connects to an `opc.tcp://` endpoint and negotiates a secure endpoint.
- [ ] `OPCUA-003` `security_policy: None` requires explicit opt-in and emits a load-time warning.
- [ ] `OPCUA-010` Browsing from a NodeId returns child nodes with id/name/class/type for UI mapping.
- [ ] `OPCUA-020` Each mapped node has a MonitoredItem; `read_tags` also serves on-demand/cached reads.
- [ ] `OPCUA-021` StatusCode maps to `Quality`; values are coerced then scaled before reaching the pipeline.
- [ ] `OPCUA-030` Writes are gated by `writes_enabled` and coerce to the node's source type.
