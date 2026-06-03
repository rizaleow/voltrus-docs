---
title: OEE & Downtime Tracking
status: stable
audience: claude-code
related:
  - ../10-architecture/data-model.md
  - ./rest-api.md
  - ./analytics-spc.md
  - ../00-overview/licensing-and-tiers.md
  - ../GLOSSARY.md
---

# OEE & Downtime Tracking

> Per-machine [OEE](../GLOSSARY.md#oee) computation and downtime tracking. Machines move through a
> small set of states; state transitions are logged, downtime is attributed to configurable reason
> codes, and OEE is reported per shift, day, and week.

> **Minimum tier:** Starter. OEE and downtime tracking are available from Starter upward; see
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md).

Suggested crates are deferred to [tech-stack.md](../10-architecture/tech-stack.md).

## 1. Machine states

A machine (modeled as a [Device](../GLOSSARY.md#device)) is, at any instant, in exactly one state.

| State | Counts as | Meaning |
|-------|-----------|---------|
| `Running` | uptime / productive | Producing good or scrap parts at speed. |
| `Idle` | downtime (planned/unplanned) | Powered, not producing (starved/blocked/no order). |
| `Faulted` | downtime (unplanned) | Stopped by a fault/alarm. |
| `Setup` | downtime (planned) | Changeover / tooling / job setup. |
| `Maintenance` | downtime (planned) | Planned or corrective maintenance. |

- **OEE-001** A machine **MUST** be in exactly one of `Running`, `Idle`, `Faulted`, `Setup`,
  `Maintenance` at any time; the first observed state opens the first interval.
- **OEE-002** A state change **MUST** close the current interval (set `ended_at`) and open a new one
  atomically, so logged intervals tile the timeline with no gaps or overlaps.
- **OEE-003** State **MAY** be driven by a bound [Tag](../GLOSSARY.md#tag) (e.g. a status register),
  by an [Alarm](../GLOSSARY.md#alarm) transition (`Faulted`), or set manually via the API.

## 2. OEE formula

OEE is the product of three factors, each in `[0, 1]`:

```text
OEE          = Availability × Performance × Quality

Availability = Run Time / Planned Production Time
             = Run Time / (Run Time + Unplanned Downtime)

Performance  = (Ideal Cycle Time × Total Count) / Run Time
             = Total Count / (Run Time / Ideal Cycle Time)

Quality      = Good Count / Total Count
```

Where:

| Term | Definition |
|------|-----------|
| Planned Production Time | Shift length minus planned stops (`Setup`, `Maintenance`, planned `Idle`). |
| Run Time | Time in `Running`. |
| Unplanned Downtime | Time in `Faulted` and unplanned `Idle`. |
| Ideal Cycle Time | Fastest sustainable seconds-per-part for the product on that machine. |
| Total Count | Parts produced (good + scrap) in the window. |
| Good Count | Parts passing quality. |

- **OEE-010** OEE and its three factors **MUST** be computed over an explicit time window (shift,
  day, or week) from logged state intervals plus production counts.
- **OEE-011** Each factor **MUST** be clamped to `[0, 1]`; OEE is their product. A window with zero
  Planned Production Time returns `null` (undefined), not `0`.
- **OEE-012** `Ideal Cycle Time`, `Total Count`, and `Good Count` inputs **MUST** be supplied per
  machine (from bound Tags or posted production records); when absent, `Performance`/`Quality`
  return `null` and OEE degrades to Availability only, flagged as partial.

## 3. Downtime reason codes

Downtime intervals can be annotated with a configurable reason code for Pareto analysis.

| Field | Type | Notes |
|-------|------|-------|
| `code` | string | Stable short key (e.g. `MAT_STARVE`, `TOOL_CHANGE`). |
| `label` | string | Display label. |
| `category` | string | `planned` \| `unplanned`. |
| `applies_to` | string[] | States this reason is valid for (`Idle`, `Faulted`, `Setup`, `Maintenance`). |

- **OEE-020** Reason codes **MUST** be configurable (CRUD via the API) and stored as JSON in the
  [settings](../10-architecture/data-model.md#settings) table (key `oee_reasons`).
- **OEE-021** A downtime interval **MAY** carry a `reason_code`; uncategorized downtime **MUST** be
  reported under a reserved `UNCATEGORIZED` bucket.

## 4. Data model

Follows the [data-model.md](../10-architecture/data-model.md) patterns: `INTEGER PRIMARY KEY`,
epoch-ms UTC timestamps ([DATA-004](../10-architecture/data-model.md)), JSON config in `TEXT`.

### `machine_states` (state-transition log)

| Column | Type | Notes |
|--------|------|-------|
| `id` | INTEGER PK | |
| `device_id` | INTEGER FK→devices | machine |
| `state` | TEXT NOT NULL | `Running` \| `Idle` \| `Faulted` \| `Setup` \| `Maintenance` |
| `reason_code` | TEXT | nullable; references a configured reason `code` |
| `started_at` | INTEGER NOT NULL | epoch ms |
| `ended_at` | INTEGER | null while current/open |
| `note` | TEXT | optional operator note |

- **OEE-030** Index **MUST** be `(device_id, started_at)`; window reports are range scans per machine.
- **OEE-031** At most one open interval (`ended_at IS NULL`) **MUST** exist per `device_id`.

### `production_counts`

| Column | Type | Notes |
|--------|------|-------|
| `id` | INTEGER PK | |
| `device_id` | INTEGER FK→devices | |
| `ts_ms` | INTEGER NOT NULL | epoch ms |
| `good_count` | INTEGER NOT NULL | |
| `total_count` | INTEGER NOT NULL | good + scrap |
| `ideal_cycle_s` | REAL | seconds/part for the active product |

### `shifts`

| Column | Type | Notes |
|--------|------|-------|
| `id` | INTEGER PK | |
| `name` | TEXT NOT NULL | e.g. `Shift A` |
| `start_local` | TEXT | `HH:MM` local start |
| `end_local` | TEXT | `HH:MM` local end |

- **OEE-032** Shift definitions **MUST** support shifts crossing midnight; window boundaries are
  resolved to epoch-ms UTC for queries while displaying in the configured local timezone.

## 5. Reporting

- **OEE-040** The system **MUST** report OEE per-shift, per-day, and per-week for any machine, each
  including Availability, Performance, Quality, a downtime breakdown by reason code, and the
  underlying Run/Down time totals.
- **OEE-041** Per-day and per-week reports **MUST** aggregate constituent shift windows rather than
  recomputing from a flat timeline, so totals reconcile with per-shift figures.

## 6. REST endpoints

Under `/api/v1/oee`; auth and conventions per [rest-api.md](./rest-api.md).

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/v1/oee/machines/{device_id}/state` | Current state + open interval. |
| `POST` | `/api/v1/oee/machines/{device_id}/state` | Set state (`state`, optional `reason_code`, `note`). |
| `GET` | `/api/v1/oee/machines/{device_id}/states` | State-transition log (`from`, `to`). |
| `POST` | `/api/v1/oee/machines/{device_id}/counts` | Post a production count record. |
| `GET` | `/api/v1/oee/report` | OEE report (`device_id`, `period=shift\|day\|week`, `from`, `to`). |
| `GET` | `/api/v1/oee/reasons` / `POST` `/api/v1/oee/reasons` | List / create downtime reason codes. |
| `GET` | `/api/v1/oee/shifts` / `POST` `/api/v1/oee/shifts` | List / create shift definitions. |

- **OEE-050** `POST /state` **MUST** apply [OEE-002](#1-machine-states) transition semantics (close
  prior interval, open new) and reject an unknown `reason_code` for the target state.

## Acceptance Criteria
- [ ] `OEE-001/002` A machine has exactly one open interval; transitions tile the timeline gaplessly.
- [ ] `OEE-010/011` OEE = Availability × Performance × Quality with each factor clamped to `[0,1]`.
- [ ] `OEE-011` Zero Planned Production Time yields `null` OEE, not `0`.
- [ ] `OEE-012` Missing counts degrade gracefully to Availability-only, flagged partial.
- [ ] `OEE-020/021` Reason codes are configurable; uncategorized downtime maps to `UNCATEGORIZED`.
- [ ] `OEE-030/031` `machine_states` is indexed `(device_id, started_at)` with one open interval max.
- [ ] `OEE-032` Shifts crossing midnight report correctly across the UTC boundary.
- [ ] `OEE-040` Per-shift, per-day, per-week reports return all three factors + reason breakdown.
- [ ] `OEE-050` `POST /state` enforces transition semantics and validates reason codes.
