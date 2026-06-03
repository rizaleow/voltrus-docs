---
title: REST API
status: stable
audience: claude-code
related:
  - ./auth-rbac.md
  - ../10-architecture/data-model.md
  - ./config-reference.md
  - ./sdks.md
  - ./data-flow-engine.md
  - ./screens-dashboards.md
---

# REST API

> The HTTP contract for Voltrus Core: authenticated JSON endpoints for devices, metrics, historical
> data, alarms, flows, and screens, plus an SSE live stream and an OpenAPI 3.1 description that the
> SDKs are generated from.

> **Minimum tier: Starter+ for API access.** The web UI works on all tiers; programmatic API access
> (API keys + these endpoints) requires Starter or higher. See
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md).

Suggested crates: `axum` (HTTP), `utoipa` (OpenAPI 3.1), `tokio`. Defer to
[tech-stack.md](../10-architecture/tech-stack.md).

## Authentication

- **API-001** API requests **MUST** authenticate with an API key passed as a Bearer token:

  ```http
  Authorization: Bearer vt_sk_abc123...
  ```

- **API-002** API keys are generated in the web UI under **Settings → API Keys** and shown in
  plaintext exactly once. Only the hash + a `prefix` are stored; see
  [`api_keys`](../10-architecture/data-model.md#users-roles-api_keys) and
  [auth-rbac.md](./auth-rbac.md).
- **API-003** A request with a missing/invalid/revoked key **MUST** return `401`. A key whose owner
  lacks permission for the action **MUST** return `403` (RBAC per [auth-rbac.md](./auth-rbac.md)).

## Endpoints

- **API-010** The core API surface, all under `/api/v1`:

| Method | Path | Description | Min tier |
|--------|------|-------------|----------|
| `GET` | `/api/v1/devices` | List devices with current status. | Starter |
| `GET` | `/api/v1/devices/{id}/metrics` | Current metric (Tag) values for a device. | Starter |
| `GET` | `/api/v1/data` | Historical / aggregated time-series query. | Starter |
| `GET` | `/api/v1/alarms` | List alarms with filtering. | Starter |
| `GET` | `/api/v1/flows` | List flows. | Starter |
| `POST` | `/api/v1/flows` | Create a flow. See [data-flow-engine.md](./data-flow-engine.md). | Starter |
| `GET` | `/api/v1/screens` | List screens. | Starter |
| `POST` | `/api/v1/screens` | Create a screen. See [screens-dashboards.md](./screens-dashboards.md). | Starter |
| `GET` | `/api/v1/stream` | SSE live Tag/alarm stream. See [SSE](#sse-live-stream). | Starter |

### Historical data query

- **API-020** `GET /api/v1/data` **MUST** accept these query parameters:

| Param | Type | Description |
|-------|------|-------------|
| `device_id` | int | Device to query. |
| `metric` | string | Metric/Tag name. |
| `start` | ISO 8601 | Inclusive range start (e.g. `2026-06-01T00:00:00Z`). |
| `end` | ISO 8601 | Exclusive range end. |
| `aggregation` | string | `avg` \| `min` \| `max` (omit for raw samples). |
| `interval` | string | Bucket size when aggregating (e.g. `1h`, `15m`). |

- **API-021** Timestamps in requests are ISO 8601; timestamps in responses **MUST** be ISO 8601 UTC
  (storage is epoch-ms per [DATA-004](../10-architecture/data-model.md)).

## Request / response examples

Current metrics:

```bash
curl -H "Authorization: Bearer vt_sk_abc123" \
  http://localhost:3000/api/v1/devices/3/metrics
```

```json
{
  "device_id": 3,
  "metrics": [
    { "metric": "tank_level", "value": 82.4, "unit": "%",  "ts": "2026-06-03T09:15:02Z" },
    { "metric": "pump_kw",    "value": 11.2, "unit": "kW", "ts": "2026-06-03T09:15:02Z" }
  ]
}
```

Aggregated history (hourly average over a day):

```bash
curl -H "Authorization: Bearer vt_sk_abc123" \
  "http://localhost:3000/api/v1/data?device_id=3&metric=tank_level&start=2026-06-02T00:00:00Z&end=2026-06-03T00:00:00Z&aggregation=avg&interval=1h"
```

```json
{
  "device_id": 3,
  "metric": "tank_level",
  "aggregation": "avg",
  "interval": "1h",
  "points": [
    { "ts": "2026-06-02T00:00:00Z", "value": 79.8 },
    { "ts": "2026-06-02T01:00:00Z", "value": 80.5 }
  ]
}
```

Alarm list with filtering:

```bash
curl -H "Authorization: Bearer vt_sk_abc123" \
  "http://localhost:3000/api/v1/alarms?state=active&severity=critical"
```

```json
{
  "alarms": [
    {
      "id": 91, "device_id": 3, "metric": "tank_level",
      "severity": "critical", "state": "active",
      "value": 96.1, "raised_at": "2026-06-03T09:14:58Z"
    }
  ]
}
```

## SSE live stream

- **API-030** `GET /api/v1/stream` **MUST** return a `text/event-stream` pushing Tag-value updates
  and alarm events as they occur (one-way). See [SSE](../GLOSSARY.md#sse),
  [screens-dashboards.md](./screens-dashboards.md), and
  [concurrency-model.md](../10-architecture/concurrency-model.md).

```text
event: tag
data: {"tag_id":42,"metric":"tank_level","value":82.4,"ts":"2026-06-03T09:15:02Z"}

event: alarm
data: {"id":91,"state":"active","severity":"critical","metric":"tank_level"}
```

## CORS

- **API-040** Cross-origin browser access **MUST** be governed by `cors.allowed_origins`. See
  [config-reference.md](./config-reference.md#cors). An origin not on the allow-list is rejected.

## OpenAPI 3.1

- **API-050** The server **MUST** serve a machine-readable OpenAPI 3.1 document at
  `/api/openapi.json` (generated from the handlers via `utoipa`).
- **API-051** The binary **MUST** support dumping the spec to a file for offline tooling:

  ```bash
  voltrus --dump-openapi > openapi.json
  ```

- **API-052** Interactive docs (Swagger UI) **MUST** be served at `/api/docs`.
- **API-053** The OpenAPI document is the source of truth for the generated SDKs; see
  [sdks.md](./sdks.md).

## Additional namespaced endpoints

These live in their own specs but share this API surface, auth, and OpenAPI document:

- **API-060** Analytics/SPC endpoints — see [analytics-spc.md](./analytics-spc.md).
- **API-061** BI connector endpoints (Prometheus `/metrics`, BI query, Grafana-compatible) — see
  [bi-integration.md](./bi-integration.md).
- **API-062** EDR exclusion and hardware (`hw`) endpoints — see [deployment.md](./deployment.md).

## Acceptance Criteria
- [ ] `API-001/003` A valid `Bearer vt_sk_...` authenticates; missing/invalid → `401`, unauthorized → `403`.
- [ ] `API-010` All listed `/api/v1` endpoints respond per the table.
- [ ] `API-020` `GET /api/v1/data` honors `device_id`, `metric`, `start`, `end`, `aggregation`, `interval`.
- [ ] `API-021` Response timestamps are ISO 8601 UTC.
- [ ] `API-030` `GET /api/v1/stream` emits `tag` and `alarm` SSE events live.
- [ ] `API-040` An origin absent from `cors.allowed_origins` is rejected.
- [ ] `API-050/051/052` `/api/openapi.json`, `--dump-openapi`, and `/api/docs` all work.
- [ ] `API-053` The generated SDKs build against the served OpenAPI document.
