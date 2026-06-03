---
title: MQTT Protocol Driver
status: stable
audience: claude-code
related:
  - ./00-protocol-abstraction.md
  - ../../10-architecture/data-model.md
  - ../config-reference.md
---

# MQTT Protocol Driver

> Publish/subscribe ingestion: Voltrus subscribes to broker topics and maps payloads to Tags.
> An implementation of the [ProtocolDriver](./00-protocol-abstraction.md) contract using a
> push (subscribe) model rather than polling.

> **Minimum tier:** Free — available on all tiers.

Suggested crate: [`rumqttc`](https://docs.rs/rumqttc) (async `AsyncClient` + `EventLoop`).
Registry key `mqtt`; Cargo feature `mqtt` (default-on).

## 1. Connection model

- **MQTT-001** The driver **MUST** connect to one broker per device using `address = "host:port"`
  (default port `1883`, or `8883` with TLS). `connect()` establishes the session and re-subscribes
  all mapped topics; on disconnect it reconnects with the shared backoff
  ([PROTO-023](./00-protocol-abstraction.md)).
- **MQTT-002** `capabilities().supports_subscribe` **MUST** be `true` and `max_batch` is not
  meaningful (push model). The pipeline treats the driver as event-driven: `read_tags` returns the
  **last received** value per requested tag (cached), and fresh values arrive asynchronously.
- **MQTT-003** Connection options live in `config_json`: `client_id` (default generated),
  `username`, `password`, `keep_alive_secs` (default `30`), `clean_session` (default `true`),
  and a `tls` block (`enabled`, `ca_cert`, `client_cert`, `client_key`, `insecure_skip_verify`).

## 2. Topic → tag mapping

| Field | Values | Meaning |
|-------|--------|---------|
| `topic` | string | MQTT topic to subscribe (wildcards `+`/`#` allowed) |
| `qos` | `0`/`1`/`2` | subscription QoS, default `0` |
| `payload` | `raw`/`json` | how to parse the message body |
| `json_path` | string | when `payload: json`, a dotted/JSONPath selector into the body |
| `name` | string | tag name |
| `data_type` | `Float32`/`Int32`/… | target numeric type |
| `scale` | float | multiplier applied after parse |
| `unit` | string | display unit |

- **MQTT-010** When `payload: raw`, the whole message body **MUST** be parsed as a number and
  multiplied by `scale`. When `payload: json`, the value at `json_path` **MUST** be extracted
  (e.g. `$.measurements.voltage` or `data.v`), then coerced to `data_type` and scaled.
- **MQTT-011** A topic with wildcards **MAY** fan out to multiple tags; the matched concrete topic
  is available as `${topic}` for templated tag names. A message failing parse/extract **MUST**
  yield `Quality::Bad` for that tag (PROTO-011), not crash the event loop.
- **MQTT-012** Decode order is **parse → scale → threshold** (threshold downstream), consistent
  with [MB-014](./modbus.md) / [DATA-011](../../10-architecture/data-model.md#tags).

## 3. QoS & writes

- **MQTT-020** Subscriptions honor the per-tag `qos`. The driver **MUST** support QoS 0/1/2 as
  offered by `rumqttc`.
- **MQTT-021** `write_tag` publishes to a configured `write_topic` (per tag, in `config_json`) and
  is gated by [PROTO-030](./00-protocol-abstraction.md) (`writes_enabled`). If no `write_topic` is
  set, `write_tag` **MUST** return `DriverError::WriteUnsupported`.

## 4. Configuration example

Configured via **Devices → Add Device** or `config.yaml`:

```yaml
devices:
  - name: Edge Gateway
    protocol: mqtt
    address: "broker.local:8883"
    interval_ms: 1000          # cache read cadence for the pipeline
    enabled: true
    writes_enabled: false
    config:
      client_id: voltrus-core-1
      username: voltrus
      password: "${MQTT_PASSWORD}"
      keep_alive_secs: 30
      tls:
        enabled: true
        ca_cert: /etc/voltrus/certs/ca.pem
    tags:
      - name: Tank_Level
        topic: site/a/tank1/level
        qos: 1
        payload: json
        json_path: $.level
        data_type: Float32
        scale: 1.0
        unit: "%"
        warning_threshold: 80
        critical_threshold: 95
      - name: Flow_Rate
        topic: site/a/pump1/flow
        qos: 0
        payload: raw
        data_type: Float32
        unit: "L/min"
```

## Acceptance Criteria
- [ ] `MQTT-001` Driver connects/subscribes and re-subscribes after reconnect with backoff.
- [ ] `MQTT-002` `read_tags` returns the last cached value per tag; new messages update the cache asynchronously.
- [ ] `MQTT-010` `payload: json` extracts `json_path`; `payload: raw` parses the whole body; both apply `scale`.
- [ ] `MQTT-011` A malformed payload yields `Quality::Bad` without killing the event loop.
- [ ] `MQTT-020` QoS 0/1/2 subscriptions function as configured.
- [ ] `MQTT-021` A write with no `write_topic` returns `WriteUnsupported`; with one it is gated by `writes_enabled`.
