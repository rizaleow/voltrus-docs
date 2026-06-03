---
title: Notifications & Alarms
status: draft
audience: claude-code
related:
  - ../10-architecture/data-model.md
  - ./data-flow-engine.md
  - ./screens-dashboards.md
  - ./bi-integration.md
  - ./rest-api.md
---

# Notifications & Alarms

> The alarm lifecycle (threshold crossing → active → acknowledged → cleared) and four fully
> on-premise notification channels — Email, Webhook, Web Push, and email-to-SMS — plus
> configurable outbound webhooks. **Zero cloud dependency:** every channel works air-gapped given
> only an internal SMTP relay or HTTP reachability. See [Alarm](../GLOSSARY.md#alarm).

> **Minimum tier: Free** for Email/Webhook/Push and the alarm lifecycle. SMS requires
> **Professional+**; outbound webhooks require **Starter+** (Origin: v0.39.0). The matrix is
> authoritative in [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md).

Suggested crates: `lettre` (SMTP), `reqwest` (webhook/push HTTP), `web-push` (VAPID),
`tokio` (async dispatch), `serde`/`serde_json`. Defer to
[tech-stack.md](../10-architecture/tech-stack.md).

## Alarm lifecycle

A [Tag](../GLOSSARY.md#tag) carries `warning_threshold` (yellow) and `critical_threshold` (red)
([tags schema](../10-architecture/data-model.md#tags)). On each evaluated sample the engine compares
the value against these bounds and drives the [alarms](../10-architecture/data-model.md#alarms)
state machine. Acknowledgement happens from the dashboard alarm panel
([screens-dashboards.md](./screens-dashboards.md)) or the REST API.

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Warning : value >= warning_threshold
    Normal --> Critical : value >= critical_threshold
    Warning --> Critical : value >= critical_threshold
    Critical --> Warning : value < critical_threshold
    Warning --> Active : raise instance
    Critical --> Active : raise instance
    Active --> Acked : operator ack
    Acked --> Cleared : value back in band
    Active --> Cleared : value back in band (auto)
    Cleared --> Normal : settle
    Cleared --> [*]
```

The same diagram is mirrored at [diagrams/alarm-state.mmd](../diagrams/alarm-state.mmd).

- **NOTE-001** On the first sample crossing `warning_threshold` (severity `warning`) or
  `critical_threshold` (severity `critical`) with no open alarm for that tag, the engine **MUST**
  insert an `alarms` row in state `active` with `raised_at` set and the crossing `value`.
- **NOTE-002** While an alarm is open and the value escalates from `warning` to `critical`, the row
  `severity` **MUST** be promoted to `critical` (no second row); de-escalation **MUST NOT** demote
  an already-`critical` open alarm.
- **NOTE-003** An operator ack **MUST** set `state=acked`, `acked_at`, and `acked_by`
  (username). Ack requires the `alarm:ack` permission (Operator+, see
  [auth-rbac.md](./auth-rbac.md)).
- **NOTE-004** When the value returns within band (below `warning_threshold` minus an optional
  deadband), the engine **MUST** set `state=cleared` and `cleared_at`. An alarm **MAY** clear
  directly from `active` (auto-clear) without ack.
- **NOTE-005** A notification dispatch **MUST** fire on the `active` transition for every enabled
  channel; channels are best-effort and **MUST NOT** block alarm state persistence.
- **NOTE-006** A flow `alarm_out` node ([data-flow-engine.md](./data-flow-engine.md)) **MAY** raise
  an alarm directly; it follows the same lifecycle and table.

## Notification channels

All channels read their config from the [`settings`](../10-architecture/data-model.md#settings)
key/value store. Each channel is independently enable-able.

### Email (SMTP)

```yaml
notifications:
  email:
    enabled: true
    host: smtp.internal.lan
    port: 587
    from: "voltrus@plant.lan"
    username: "voltrus"
    password: "${SMTP_PASSWORD}"
    use_tls: true            # STARTTLS on 587; implicit TLS on 465
    recipients: ["ops@plant.lan"]
```

- **NOTE-010** The SMTP channel **MUST** support STARTTLS (port 587) and implicit TLS (port 465)
  per `use_tls`, and **MUST** work against an internal relay with no internet access.
- **NOTE-011** A failed send **MUST** be retried with exponential backoff and logged; it **MUST NOT**
  crash the dispatcher.

### Webhook

A webhook fires an HTTP `POST` on an alarm via the Data Flow Engine `http_out` node — see
[data-flow-engine.md](./data-flow-engine.md). Common destinations are Slack, Microsoft Teams, and
PagerDuty incoming-webhook URLs.

- **NOTE-020** The alarm webhook **MUST** reuse the `http_out` node so headers, body templating, and
  retry semantics are shared with user flows.
- **NOTE-021** The body **MUST** be a JSON template exposing alarm fields (`tag`, `device`,
  `severity`, `value`, `raised_at`) so a Slack/Teams/PagerDuty payload can be shaped without code.

### Web Push (VAPID)

Browser push via the Web Push API with VAPID, working on Chrome, Safari, and Firefox including
mobile. Users subscribe from notification settings; the subscription (endpoint + keys) is stored per
user.

```yaml
notifications:
  web_push:
    enabled: true
    vapid_subject: "mailto:ops@plant.lan"
    vapid_public_key: "BPx...base64url..."
    vapid_private_key: "${VAPID_PRIVATE_KEY}"
```

- **NOTE-030** VAPID keys **MUST** be generated once and stored in
  [`settings`](../10-architecture/data-model.md#settings); the public key is served to the browser
  for `pushManager.subscribe`.
- **NOTE-031** Each push **MUST** be signed with the VAPID private key and sent to the subscriber's
  endpoint; a `404`/`410` response **MUST** prune the dead subscription.
- **NOTE-032** Push delivery **MUST** function offline as long as the browser can reach the Voltrus
  host's push relay path; there is no third-party push gateway dependency for same-LAN clients.

### SMS via carrier email gateways (Professional+)

SMS uses carrier email-to-SMS gateways over the existing SMTP channel — no external SMS service,
preserving air-gapped operation. The recipient phone number is mapped to a carrier gateway address.

| Carrier | Gateway address |
|---------|-----------------|
| AT&T | `number@txt.att.net` |
| Verizon | `number@vtext.com` |
| T-Mobile | `number@tmomail.net` |

- **NOTE-040** SMS **MUST** be gated to **Professional+** and **MUST** send through the configured
  SMTP relay using the carrier gateway address; no cloud SMS provider is contacted.
- **NOTE-041** Each SMS recipient config **MUST** pair a number with one of the supported carrier
  gateways; the message body is truncated to the gateway's length limit.

## Outbound webhooks (Starter+, Origin v0.39.0)

A first-class outbound webhook subsystem (distinct from per-alarm `http_out`) delivers events to
external systems with retry and filtering. Cross-linked from
[bi-integration.md](./bi-integration.md).

`POST /api/v1/integration/webhooks/outbound`:

```json
{
  "url": "https://hooks.example.lan/voltrus",
  "events": ["alarm", "tag_change"],
  "headers": { "X-Token": "shared-secret" },
  "device_filter": [12, 17],
  "retry": { "max_attempts": 6, "base_ms": 500, "factor": 2.0 }
}
```

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/integration/webhooks/outbound` | Create an outbound webhook |
| `GET` | `/api/v1/integration/webhooks/outbound` | List outbound webhooks |
| `PUT` | `/api/v1/integration/webhooks/outbound/{id}` | Update |
| `DELETE` | `/api/v1/integration/webhooks/outbound/{id}` | Delete |
| `POST` | `/api/v1/integration/webhooks/outbound/{id}/test` | Send a synthetic test payload |

- **NOTE-050** Outbound webhooks **MUST** be gated to **Starter+** and support the event types
  `alarm` and `tag_change`.
- **NOTE-051** Delivery **MUST** retry with exponential backoff (`base_ms · factor^attempt`) up to
  `max_attempts`, then mark the delivery failed and log it.
- **NOTE-052** `headers` **MUST** be merged into every outbound request, enabling shared-secret or
  bearer authentication at the receiver.
- **NOTE-053** When `device_filter` is non-empty, only events for those `device_id`s **MUST** be
  delivered.
- **NOTE-054** `/{id}/test` **MUST** send a representative synthetic payload of each subscribed event
  type and return the receiver's status code without persisting a real event.

## Acceptance Criteria
- [ ] `NOTE-001/002` A value crossing warning then critical yields one alarm row promoted to `critical`.
- [ ] `NOTE-003` Ack sets `state=acked`, `acked_at`, `acked_by` and requires `alarm:ack` permission.
- [ ] `NOTE-004` Return-to-band sets `state=cleared`/`cleared_at`, including auto-clear from `active`.
- [ ] `NOTE-005` A channel failure does not block alarm persistence; the row is committed regardless.
- [ ] `NOTE-010` SMTP send succeeds via STARTTLS (587) and implicit TLS (465) against an internal relay.
- [ ] `NOTE-020/021` An alarm webhook posts a Slack/Teams/PagerDuty-shaped JSON body via `http_out`.
- [ ] `NOTE-030/031` A subscribed browser receives a VAPID push; a `410` endpoint is pruned.
- [ ] `NOTE-040/041` SMS to an AT&T/Verizon/T-Mobile gateway sends via SMTP and is Professional-gated.
- [ ] `NOTE-050/051` An outbound webhook retries with exponential backoff up to `max_attempts`.
- [ ] `NOTE-053/054` `device_filter` restricts deliveries; `/{id}/test` returns receiver status without persisting an event.
