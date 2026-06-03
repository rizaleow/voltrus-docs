---
title: Analytics & Statistical Process Control
status: draft
audience: claude-code
related:
  - ./rest-api.md
  - ./data-flow-engine.md
  - ../10-architecture/data-model.md
  - ./oee-downtime.md
---

# Analytics & Statistical Process Control

> Server-side Statistical Process Control (SPC) over historical [Samples](../GLOSSARY.md#sample):
> control charts, histograms with capability indices, run charts with Western Electric signal
> detection, and user-defined custom calculation metrics. All math runs in-core over SQLite;
> no external compute. See [SPC](../GLOSSARY.md#spc) and [Cp/Cpk](../GLOSSARY.md#cp-cpk-pp-ppk).

> **Minimum tier: Professional.** SPC and custom metrics are gated; the matrix is authoritative in
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md). Free/Starter return `402`.

Suggested crates: `statrs` (distributions, normal CDF/inverse-CDF, descriptive stats),
`serde`/`serde_json` (payloads), the in-core expression engine from
[data-flow-engine.md](./data-flow-engine.md) for custom metrics. Defer the canonical list to
[tech-stack.md](../10-architecture/tech-stack.md).

## Overview

All endpoints read time-ranged [Samples](../10-architecture/data-model.md#samples) for one or
more `tag_id`s, compute statistics in memory, and return JSON for the dashboard to render. Charts
do not persist results unless materialized as a [Virtual Data Source](../GLOSSARY.md#virtual-data-source)
via a custom metric. The HTTP envelope, auth, and error shape follow [rest-api.md](./rest-api.md).

- **ANL-001** Every analytics endpoint **MUST** accept `tag_id`, `from` (epoch ms), `to`
  (epoch ms), and an optional `tier` (default `raw`) and read only matching
  [Samples](../10-architecture/data-model.md#samples).
- **ANL-002** Analytics requests **MUST** be rejected with `402 Payment Required` below the
  **Professional** tier.
- **ANL-003** Computation **MUST** be pure-functional over the fetched sample vector — no writes to
  `samples` — except custom-metric materialization ([ANL-040](#custom-calculation-metrics)).
- **ANL-004** A request whose window contains fewer than the chart's minimum sample count
  **MUST** return `422` with `{ "error": "insufficient_samples", "need": N }`.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/analytics/spc` | SPC charts: X-bar & R, CUSUM, EWMA, P-chart, NP-chart |
| `GET` | `/api/v1/analytics/histogram` | Histogram with normal curve + Cp/Cpk/Pp/Ppk capability indices |
| `GET` | `/api/v1/analytics/run-chart` | Run charts with Western Electric signal detection rules |
| `GET` | `/api/v1/analytics/custom-metrics` | List custom calculation metrics |
| `POST` | `/api/v1/analytics/custom-metrics` | Create a metric from tag formulas |
| `PUT` | `/api/v1/analytics/custom-metrics/{id}` | Update a custom metric |
| `DELETE` | `/api/v1/analytics/custom-metrics/{id}` | Delete a custom metric |

## SPC control charts — `GET /api/v1/analytics/spc`

Query params: `tag_id`, `from`, `to`, `chart` ∈ `xbar_r | cusum | ewma | p | np`,
`subgroup_size` (n, default 5), plus chart-specific params below.

- **ANL-010** The response **MUST** include the plotted series, the center line (CL), the upper
  control limit (UCL), the lower control limit (LCL), and the index of every out-of-control point.

### X-bar & R chart

Partition the ordered samples into k subgroups of size n (`subgroup_size`). For subgroup j:

- subgroup mean `x̄_j = (1/n) Σ x_ji`
- subgroup range `R_j = max(x_ji) − min(x_ji)`

Grand statistics over k subgroups:

- `x̄̄ = (1/k) Σ x̄_j` (X-bar center line)
- `R̄ = (1/k) Σ R_j` (R center line)

Control limits use the standard SPC constants A2, D3, D4 (a function of n):

```text
X-bar:  UCL = x̄̄ + A2·R̄    CL = x̄̄    LCL = x̄̄ − A2·R̄
R:      UCL = D4·R̄         CL = R̄     LCL = D3·R̄   (D3 = 0 for n ≤ 6)
```

- **ANL-011** The driver **MUST** embed the A2/D3/D4 constant table for n ∈ 2..=10 (and d2 for σ
  estimation). For n outside the table return `422`.

| n | A2 | D3 | D4 | d2 |
|---|------|------|-------|-------|
| 2 | 1.880 | 0 | 3.267 | 1.128 |
| 3 | 1.023 | 0 | 2.574 | 1.693 |
| 4 | 0.729 | 0 | 2.282 | 2.059 |
| 5 | 0.577 | 0 | 2.114 | 2.326 |
| 6 | 0.483 | 0 | 2.004 | 2.534 |
| 7 | 0.419 | 0.076 | 1.924 | 2.704 |
| 8 | 0.373 | 0.136 | 1.864 | 2.847 |
| 9 | 0.337 | 0.184 | 1.816 | 2.970 |
| 10 | 0.308 | 0.223 | 1.777 | 3.078 |

The process sigma estimate is `σ̂ = R̄ / d2` (used by the capability indices below).

### CUSUM chart

Cumulative-sum chart for small persistent shifts. Given target `μ0` (default = sample mean),
standard deviation `σ` (default = σ̂), slack `k` (default `0.5·σ`, in value units), and decision
interval `h` (default `5·σ`):

```text
C⁺_i = max(0, C⁺_{i−1} + (x_i − μ0) − k)      C⁺_0 = 0
C⁻_i = max(0, C⁻_{i−1} − (x_i − μ0) − k)      C⁻_0 = 0
signal when C⁺_i > h  or  C⁻_i > h
```

- **ANL-012** CUSUM **MUST** plot both `C⁺` and `C⁻` series and flag indices where either exceeds
  `h`. Params `k`, `h`, `target` are accepted as overrides.

### EWMA chart

Exponentially Weighted Moving Average, sensitive to small shifts. With smoothing `λ` (default 0.2,
range 0..1), target `μ0`, and `σ`:

```text
z_i = λ·x_i + (1 − λ)·z_{i−1}      z_0 = μ0
σ_zi = σ · sqrt( (λ / (2 − λ)) · (1 − (1 − λ)^{2i}) )
UCL_i = μ0 + L·σ_zi      LCL_i = μ0 − L·σ_zi      (L default 3)
```

- **ANL-013** EWMA limits **MUST** be computed per-point (time-varying `σ_zi`) and asymptote to
  `μ0 ± L·σ·sqrt(λ/(2−λ))`. Accept `lambda` and `L` overrides.

### P-chart and NP-chart (attribute charts)

For pass/fail attribute data, each subgroup j has `n_j` units and `d_j` defectives. Average
fraction defective `p̄ = Σ d_j / Σ n_j`.

```text
P-chart  (fraction p_j = d_j / n_j):
    CL = p̄
    UCL_j = p̄ + 3·sqrt( p̄(1 − p̄) / n_j )      LCL_j = max(0, p̄ − 3·sqrt(p̄(1−p̄)/n_j))
NP-chart (count, requires constant n):
    CL = n·p̄
    UCL = n·p̄ + 3·sqrt( n·p̄(1 − p̄) )           LCL = max(0, n·p̄ − 3·sqrt(n·p̄(1−p̄)))
```

- **ANL-014** P-chart limits are per-subgroup when `n_j` varies; NP-chart **MUST** reject variable
  `n` with `422`. Defective/total counts come from a boolean/threshold predicate on the tag
  (param `defect_when`, default `value == 0`).

## Histogram & capability — `GET /api/v1/analytics/histogram`

Query params: `tag_id`, `from`, `to`, `bins` (default by Sturges: `ceil(log2(N) + 1)`),
`lsl`, `usl` (lower/upper spec limits, optional), `target` (optional).

- **ANL-020** The response **MUST** include bin edges, counts, the overlaid fitted normal curve
  `N(μ, σ)` (sample mean and sample standard deviation), and — when both `lsl` and `usl` are
  supplied — the four capability indices.

Let `μ` = sample mean, `σ_within = σ̂ = R̄/d2` (short-term, from rational subgroups of size n),
`σ_overall = s` (long-term sample standard deviation over all points):

```text
Cp  = (USL − LSL) / (6·σ_within)
Cpk = min( (USL − μ)/(3·σ_within), (μ − LSL)/(3·σ_within) )
Pp  = (USL − LSL) / (6·σ_overall)
Ppk = min( (USL − μ)/(3·σ_overall), (μ − LSL)/(3·σ_overall) )
```

- **ANL-021** Cp/Cpk **MUST** use within-subgroup sigma `σ_within`; Pp/Ppk **MUST** use overall
  sigma `σ_overall`. The distinction is load-bearing — do not conflate them.
- **ANL-022** The fitted normal curve **MUST** use `statrs::distribution::Normal` for the PDF and
  scale it to histogram area (`N · bin_width`).

## Run charts & Western Electric rules — `GET /api/v1/analytics/run-chart`

Query params: `tag_id`, `from`, `to`, `rules` (CSV subset of `1..8`, default all).

The run chart plots raw points against a center line `x̄` and zones at ±1σ, ±2σ, ±3σ (σ = σ̂).
Zones: A = 2σ..3σ, B = 1σ..2σ, C = 0..1σ, each above and below the center line.

- **ANL-030** The endpoint **MUST** evaluate the eight Western Electric / Nelson rules and return,
  per rule, the violating point indices. See [Western Electric rules](../GLOSSARY.md#western-electric-rules).

| Rule | Signal |
|------|--------|
| 1 | One point beyond zone A (> 3σ from center). |
| 2 | Nine points in a row on the same side of the center line. |
| 3 | Six points in a row steadily increasing or decreasing. |
| 4 | Fourteen points in a row alternating up and down. |
| 5 | Two of three consecutive points in zone A or beyond, same side. |
| 6 | Four of five consecutive points in zone B or beyond, same side. |
| 7 | Fifteen points in a row within zone C (above and below). |
| 8 | Eight points in a row on both sides with none in zone C. |

- **ANL-031** Rule evaluation **MUST** operate on a single ordered pass and be O(N); each rule is a
  bounded sliding-window check.

## Custom calculation metrics

Custom metrics define a formula over one or more tags, evaluated on demand or materialized as a
[Virtual Data Source](../GLOSSARY.md#virtual-data-source). They reuse the **same expression engine**
as the Data Flow Engine — see the function node in
[data-flow-engine.md](./data-flow-engine.md) — so operators, math functions, and tag references are
identical across both surfaces.

`POST /api/v1/analytics/custom-metrics` body:

```json
{
  "name": "Power Factor",
  "formula": "kw / sqrt(kw*kw + kvar*kvar)",
  "inputs": { "kw": 12, "kvar": 13 },
  "unit": "",
  "materialize": false,
  "interval_ms": 5000
}
```

- **ANL-040** `inputs` **MUST** map each free variable in `formula` to an existing `tag_id`. Unknown
  variables or tag ids return `422`.
- **ANL-041** The `formula` **MUST** be parsed and validated by the shared expression engine on
  write; a parse error returns `422` with the offending span.
- **ANL-042** When `materialize=true`, the metric **MUST** create a virtual tag
  (`tags.is_virtual=1`) whose value is computed every `interval_ms` and written to `samples` like any
  tag; deleting the metric removes the virtual tag. See
  [data-model.md](../10-architecture/data-model.md#tags).
- **ANL-043** `GET` lists metrics; `PUT` revalidates the formula and re-binds inputs; `DELETE`
  removes the metric and any materialized virtual tag. All four mutate under RBAC write permission.

## Acceptance Criteria
- [ ] `ANL-001` Each chart endpoint honors `tag_id`/`from`/`to`/`tier` and reads only matching samples.
- [ ] `ANL-002` A Starter-tier token receives `402` from every analytics endpoint.
- [ ] `ANL-010/011` X-bar & R limits match `x̄̄ ± A2·R̄` and `D4·R̄`/`D3·R̄` for n ∈ 2..=10 within tolerance.
- [ ] `ANL-012` CUSUM flags a sustained 1σ shift via `C⁺`/`C⁻` crossing `h`.
- [ ] `ANL-013` EWMA limits are time-varying and asymptote to `μ0 ± L·σ·sqrt(λ/(2−λ))`.
- [ ] `ANL-014` NP-chart rejects variable subgroup size with `422`; P-chart limits track per-subgroup `n_j`.
- [ ] `ANL-020/021` Cp/Cpk use within-subgroup sigma and Pp/Ppk use overall sigma; values differ when the process drifts.
- [ ] `ANL-030` Each of the 8 Western Electric rules returns correct violating indices on a crafted fixture series.
- [ ] `ANL-040/041` A formula referencing an unknown tag/variable is rejected at create time with `422`.
- [ ] `ANL-042` A materialized metric appears as a virtual tag and produces samples at `interval_ms`; deletion removes it.
