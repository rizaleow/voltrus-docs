---
title: Screens & Dashboards
status: stable
audience: claude-code
related:
  - ../10-architecture/data-model.md
  - ./rest-api.md
  - ../10-architecture/concurrency-model.md
  - ./auth-rbac.md
  - ../20-product-specs/voltrus-hmi.md
---

# Screens & Dashboards

> The core dashboard "Screen" system: operator-facing views composed of widgets bound to live
> [Tags](../GLOSSARY.md#tag) over SSE. Screens are stored in SQLite, edited in the web UI, and
> served at `http://localhost:3000`.

A [Screen](../GLOSSARY.md#screen) in Voltrus Core is **distinct** from the standalone
[Voltrus HMI](../20-product-specs/voltrus-hmi.md) product — HMI is a drag-and-drop panel designer
shipped separately. Core Screens are the built-in dashboard surface.

Screens persist to [`screens` / `screen_widgets`](../10-architecture/data-model.md#screens-screen_widgets).

## Widget types

- **SCR-001** A Screen widget **MUST** be one of these types:

| `widget_type` | Renders |
|---------------|---------|
| `gauge` | Radial/linear gauge of a single Tag against min/max. |
| `numeric` | Single current value with unit. |
| `trend` | Time-series line chart (historical query + live append). |
| `status` | Boolean/enumerated status indicator (color state). |
| `table` | Tabular view of multiple Tags or rows. |
| `alarm_list` | Live list of active/acked [Alarms](../GLOSSARY.md#alarm). |

## Live data binding

- **SCR-010** A widget **MUST** bind to data by referencing a `tag_id` (stored on the
  `screen_widgets` row). The widget renders that Tag's current value.
- **SCR-011** Live updates **MUST** be delivered over [SSE](../GLOSSARY.md#sse); the dashboard
  subscribes once and routes Tag updates to bound widgets. See the SSE stream in
  [rest-api.md](./rest-api.md) and the broadcast topology in
  [concurrency-model.md](../10-architecture/concurrency-model.md).
- **SCR-012** [Virtual Tags](../GLOSSARY.md#virtual-data-source) (flow outputs) **MUST** be
  bindable identically to device Tags.
- **SCR-013** A `trend` widget **MUST** seed from a historical query (`GET /api/v1/data`) and then
  append live SSE updates.

## Layout

- **SCR-020** `screens.layout_json` **MUST** describe widget placement on a grid (position + span).
- **SCR-021** `screen_widgets.props_json` **MUST** hold per-widget presentation config (ranges,
  colors, labels, decimals).
- **SCR-022** A Screen **MAY** set `is_responsive=1`; responsive canvases reflow widgets to the
  viewport. Non-responsive Screens use a fixed grid.

`screens.layout_json` shape:

```json
{
  "grid": { "cols": 12, "row_height": 80 },
  "widgets": [
    { "widget_id": 11, "x": 0, "y": 0, "w": 4, "h": 3 },
    { "widget_id": 12, "x": 4, "y": 0, "w": 8, "h": 3 }
  ]
}
```

`screen_widgets.props_json` shape (a `gauge`):

```json
{
  "title": "Tank Level",
  "min": 0,
  "max": 100,
  "unit": "%",
  "decimals": 1,
  "warn_at": 80,
  "crit_at": 95
}
```

## Operator features

- **SCR-030** An `alarm_list` widget **MUST** let an operator acknowledge an Alarm inline; the ack
  transitions the Alarm `state` to `acked` and records `acked_by`. See
  [notifications-alarms.md](./notifications-alarms.md).
- **SCR-031** A Screen **MAY** expose a recipe-loading control letting an operator load a named
  recipe (parameter set) for a process.

## RBAC

- **SCR-040** Authorization is enforced per [auth-rbac.md](./auth-rbac.md):

| Role | Screen capability |
|------|-------------------|
| Admin | Full: create/edit/delete Screens and widgets. |
| Operator | View Screens; acknowledge Alarms; load recipes. |
| Viewer | Read-only: view Screens; no ack, no recipe load, no edit. |

- **SCR-041** A Viewer's ack/recipe/edit requests **MUST** be rejected with `403`.

## REST

- **SCR-050** Screens **MUST** be manageable over the REST API. See [rest-api.md](./rest-api.md).

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/screens` | List Screens. |
| `POST` | `/api/v1/screens` | Create a Screen (`layout_json` + widgets). |
| `GET` | `/api/v1/screens/{id}` | Get one Screen with its widgets. |
| `PUT` | `/api/v1/screens/{id}` | Update layout/widgets. |
| `DELETE` | `/api/v1/screens/{id}` | Delete a Screen. |

## Acceptance Criteria
- [ ] `SCR-001` All 6 widget types (`gauge`, `numeric`, `trend`, `status`, `table`, `alarm_list`) render.
- [ ] `SCR-010` A widget bound to a `tag_id` shows that Tag's current value.
- [ ] `SCR-011` Tag updates arrive at bound widgets over SSE without a page reload.
- [ ] `SCR-012` A virtual (flow-output) Tag binds and updates like a device Tag.
- [ ] `SCR-013` A `trend` widget seeds from history then appends live points.
- [ ] `SCR-022` A responsive Screen reflows widgets to the viewport.
- [ ] `SCR-030` An Operator acks an Alarm from an `alarm_list` widget; `state=acked`, `acked_by` set.
- [ ] `SCR-040/041` A Viewer can view but receives `403` on ack/recipe/edit.
- [ ] `SCR-050` All `/api/v1/screens` CRUD endpoints respond per contract.
