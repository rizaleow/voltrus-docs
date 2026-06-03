---
title: Multi-Site Hub
status: stable
audience: claude-code
related:
  - ./rest-api.md
  - ../10-architecture/concurrency-model.md
  - ../10-architecture/data-model.md
  - ../00-overview/licensing-and-tiers.md
  - ../GLOSSARY.md
---

# Multi-Site Hub

> A Voltrus instance configured as a **hub** aggregates live Tags and Devices from multiple
> remote Voltrus instances (the "sites") over their [SSE](../GLOSSARY.md#sse) streams. Each site
> runs its own self-contained Voltrus Core; the hub is a read-only superset view across all of them.

> **Minimum tier:** Professional. Multi-site aggregation is a Pro+ feature; see
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md). The hub tier is checked on the
> aggregating instance only — sites may run any tier including Free.

Suggested crates are deferred to [tech-stack.md](../10-architecture/tech-stack.md); the hub reuses
the HTTP/SSE client stack of [rest-api.md](./rest-api.md).

## 1. Concept

```mermaid
flowchart TD
    HUB[Voltrus Hub<br/>aggregates all sites]
    A[Plant A - Jakarta<br/>Voltrus Core :3000]
    B[Plant B - Surabaya<br/>Voltrus Core :3000]
    A -->|SSE tags + devices| HUB
    B -->|SSE tags + devices| HUB
    HUB --> UI[Hub dashboards / API / alarms]
```

The same diagram is mirrored at [diagrams/multisite-hub.mmd](../diagrams/multisite-hub.mmd).

- A **site** is a remote Voltrus Core reachable over HTTP, authenticated with an API key.
- The **hub** holds one persistent SSE connection per site, ingesting Tag updates as they stream.
- The hub does **not** poll field devices itself; it has no [Devices](../GLOSSARY.md#device) of its
  own. Its Device/Tag inventory is discovered from the sites it connects to.
- Aggregation is **read-only and passive**: the hub never writes to sites or to field devices,
  consistent with the passive-by-default invariant in [CONVENTIONS.md](../CONVENTIONS.md).

## 2. Configuration

Hub mode is enabled by a `hub` block in `config.yaml`. Absence of the block means the instance is
an ordinary (non-hub) Voltrus Core.

```yaml
hub:
  sites:
    - {name: "Plant A - Jakarta", url: "http://192.168.1.100:3000", api_key: "site-a-api-key"}
    - {name: "Plant B - Surabaya", url: "http://192.168.2.100:3000", api_key: "site-b-api-key"}
```

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `hub.sites[].name` | string | yes | Human label; unique within the hub. Used to namespace devices/tags. |
| `hub.sites[].url` | string | yes | Base URL of the remote Voltrus Core (scheme + host + port). |
| `hub.sites[].api_key` | string | yes | API key (`vt_sk_…`) issued on the remote site granting read + SSE scope. |

- **HUB-001** A Voltrus instance **MUST** enter hub mode if and only if a non-empty `hub.sites`
  list is present in `config.yaml`.
- **HUB-002** `hub.sites[].name` **MUST** be unique within the hub; the hub **MUST** refuse to
  start on duplicate site names.
- **HUB-003** The hub **MUST NOT** persist field-device Samples of its own; its `samples` table is
  populated only from values received over site SSE streams, tagged with the originating site.
- **HUB-004** Hub configuration is cached in the `settings` table (key `hub`) per the data-model
  [settings](../10-architecture/data-model.md#settings) pattern; `config.yaml` remains the source
  of truth on startup.

## 3. Auto-discovery

On connect to each site, the hub enumerates the site's inventory and mirrors it into a
site-namespaced view.

- **HUB-010** For each configured site the hub **MUST** call `GET /api/v1/devices` and
  `GET /api/v1/devices/{id}/tags` (see [rest-api.md](./rest-api.md)) to discover that site's
  Devices and Tags at connection time and on reconnect.
- **HUB-011** Discovered Devices and Tags **MUST** be namespaced by site `name` so identifiers from
  different sites never collide (e.g. hub key `Plant A - Jakarta/inverter-1/ac_power`).
- **HUB-012** The hub **MUST** re-run discovery when a site reconnects after an outage, reconciling
  added/removed Devices and Tags without operator action.
- **HUB-013** Aggregated alarms from sites **SHOULD** be surfaced in the hub's alarm view, tagged
  with the originating site, without altering the site's own alarm lifecycle.

## 4. SSE aggregation

The hub consumes each site's live Tag stream as a long-lived SSE client.

- **HUB-020** The hub **MUST** open one SSE connection per site to the site's Tag stream endpoint
  (see [rest-api.md](./rest-api.md) SSE section), authenticated with the site's `api_key`.
- **HUB-021** Each site connection **MUST** run as an independent supervised task per the
  [concurrency-model.md](../10-architecture/concurrency-model.md) task topology; one site failing
  **MUST NOT** stall ingestion from the others.
- **HUB-022** On SSE disconnect the hub **MUST** reconnect with exponential backoff (capped), and
  **MUST** mark the site's Devices as offline (`voltrus_device_up`-style) while disconnected.
- **HUB-023** Incoming Tag values **MUST** update the hub's in-memory live state and be re-emitted on
  the hub's own SSE stream so hub dashboards and the hub API see a unified, cross-site feed.
- **HUB-024** The hub **MUST** expose per-site connection health (connected, last-event timestamp,
  reconnect count) via the API and the hub UI.

## 5. API surface

The hub serves the same [rest-api.md](./rest-api.md) endpoints; aggregated resources carry their
originating site.

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/v1/hub/sites` | List configured sites + live connection health. |
| `GET` | `/api/v1/hub/sites/{name}/status` | Detailed status for one site. |
| `GET` | `/api/v1/devices` | All Devices across all sites (site-namespaced). |
| `GET` | `/api/v1/devices/{id}/metrics` | Current values for an aggregated Device. |

- **HUB-030** Aggregated resources returned by the hub API **MUST** include the originating site
  `name` so clients can attribute every Device/Tag/alarm to its source.

## Acceptance Criteria
- [ ] `HUB-001` Presence of a non-empty `hub.sites` toggles hub mode; absence runs a normal Core.
- [ ] `HUB-002` Duplicate site names abort startup with a clear error.
- [ ] `HUB-003` The hub stores no self-polled Samples; all Samples trace to a site.
- [ ] `HUB-010/011` Connecting to a site discovers its Devices and Tags, namespaced by site name.
- [ ] `HUB-012` Reconnecting a site reconciles inventory changes automatically.
- [ ] `HUB-020/021` One SSE connection per site runs as an independent supervised task.
- [ ] `HUB-022` Site disconnect triggers backoff reconnect and marks that site's devices offline.
- [ ] `HUB-023` Site Tag updates appear on the hub's own SSE stream and unified API.
- [ ] `HUB-030` Every aggregated Device/Tag/alarm reports its originating site.
