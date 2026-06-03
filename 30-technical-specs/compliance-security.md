---
title: Compliance & Security
status: draft
audience: claude-code
related:
  - ./auth-rbac.md
  - ../10-architecture/data-model.md
  - ./data-flow-engine.md
  - ./deployment.md
  - ../10-architecture/tech-stack.md
---

# Compliance & Security

> Security posture and regulatory compliance: passive-by-default field access, an append-only RBAC
> audit trail, FDA 21 CFR Part 11 and IEC 62443 modes, WASM sandboxing of custom scripts, EDR
> compatibility, minimal attack surface via per-protocol compilation, and air-gapped operation.
> Builds on [auth-rbac.md](./auth-rbac.md). See [Audit trail](../GLOSSARY.md#audit-trail).

> **Minimum tier: Free** for the passive-by-default principle, WASM sandboxing, and air-gapped
> operation. The RBAC audit trail requires **Professional+**; CFR Part 11 and IEC 62443 modes
> require **Enterprise**. The matrix is authoritative in
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md).

Suggested crates: `wasmtime` (sandbox), `sha2`/`blake3` (checksum chaining), `argon2`/`jsonwebtoken`
(from [auth-rbac.md](./auth-rbac.md)). Defer to [tech-stack.md](../10-architecture/tech-stack.md).

## Passive by default

A core invariant ([CONVENTIONS §1](../CONVENTIONS.md)): Voltrus never writes to a field device
unless writes are explicitly opted in **per device**.

- **CMPL-001** No protocol driver **MUST** issue a write to a field device unless that device's
  config explicitly enables writes. Drivers default to read-only; see the protocol specs under
  [protocols/](./protocols/00-protocol-abstraction.md).
- **CMPL-002** Enabling writes on a device **MUST** be an audited action when the audit trail is
  active ([CMPL-010](#rbac-audit-trail-professional)).

## RBAC audit trail (Professional+)

An append-only, immutable log of who did what and when, with before/after values, stored in
[`audit_log`](../10-architecture/data-model.md#audit_log). Rows are never updatable or deletable
([DATA-040](../10-architecture/data-model.md#audit_log)).

- **CMPL-010** Every privileged action (user/role change, device write enable, config change, login,
  alarm ack) **MUST** append a row capturing `username`, `action`, `ts_ms`, `before_json`, and
  `after_json`.
- **CMPL-011** `audit_log` rows **MUST NOT** be modifiable or deletable; this is enforced by SQLite
  triggers and the app layer ([DATA-040](../10-architecture/data-model.md#audit_log)).
- **CMPL-012** The audit trail requires **Professional+**; below that tier privileged actions still
  function but are not retained in the immutable log.

## FDA 21 CFR Part 11 mode (Enterprise)

Electronic-records / electronic-signatures compliance for regulated (pharma/biotech) deployments.
See [FDA 21 CFR Part 11](../GLOSSARY.md#fda-21-cfr-part-11).

```yaml
compliance:
  cfr_part_11: true
  session_timeout_minutes: 15
  password_min_length: 12
  password_require_special: true
```

- **CMPL-020** When `cfr_part_11=true`, critical actions **MUST** require a re-authenticated
  electronic signature with a **reason code** captured into the audit trail.
- **CMPL-021** Audit-log records **MUST** carry an integrity checksum **chained** to the prior row
  (`checksum_i = H(row_i || checksum_{i−1})`), enabling tamper detection on the whole chain.
  The hash lands in `audit_log.signature`
  ([DATA-041](../10-architecture/data-model.md#audit_log)).
- **CMPL-022** Sessions **MUST** auto-logout after `session_timeout_minutes` of inactivity
  (default 15).
- **CMPL-023** Passwords **MUST** enforce `password_min_length` (default 12),
  `password_require_special`, and configurable rotation; reuse of the current password is rejected.
- **CMPL-024** An "authority to change" approval workflow **MUST** gate critical changes: a second
  authorized user approves before the change commits, both signatures recorded.

## IEC 62443 audit mode (Origin v0.22.0)

- **CMPL-030** An IEC 62443-aligned audit mode **MUST** be selectable, enabling the security event
  logging and least-privilege checks expected by the standard. See
  [IEC 62443](../GLOSSARY.md#iec-62443).

## WASM sandboxing of custom scripts

Custom scripts (function nodes, custom metrics) run inside a `wasmtime` sandbox with enforced CPU
and memory limits — they cannot touch the host filesystem, network, or process. Cross-linked from
[data-flow-engine.md](./data-flow-engine.md).

- **CMPL-040** User-supplied scripts **MUST** execute in a `wasmtime` sandbox with no host
  capabilities (no filesystem/network/process access) unless explicitly granted.
- **CMPL-041** Each execution **MUST** enforce a fuel/CPU limit and a memory limit; exceeding either
  **MUST** terminate the guest and record an error, never destabilizing the host.

## EDR compatibility

Voltrus's high-frequency SQLite writes can trip Endpoint Detection and Response scanners. See
[EDR](../GLOSSARY.md#edr) and [deployment.md](./deployment.md).

- **CMPL-050** The product **MUST** be able to emit an EDR exclusion list (paths: `data.db`, WAL/SHM
  files, archive dir) so security agents do not scan the hot write path. See
  [deployment.md](./deployment.md).

## Minimal attack surface

Protocols and optional subsystems compile in via Cargo features, so a deployment only links the
code it uses.

- **CMPL-060** Each protocol driver **MUST** be a separately compilable Cargo feature; a build with a
  protocol disabled **MUST NOT** link that driver's code. See
  [tech-stack.md](../10-architecture/tech-stack.md) and
  [protocols/](./protocols/00-protocol-abstraction.md).

## Air-gapped operation

- **CMPL-070** All security and compliance features — local auth, audit trail, CFR Part 11
  signatures, notifications, licensing — **MUST** function with no internet connectivity.

## Acceptance Criteria
- [ ] `CMPL-001/002` A device with writes disabled rejects all write attempts; enabling writes is audited.
- [ ] `CMPL-010/011` Privileged actions append immutable `audit_log` rows; UPDATE/DELETE on them fails.
- [ ] `CMPL-020` In CFR Part 11 mode, a critical action requires an e-signature with a reason code.
- [ ] `CMPL-021` Tampering with any audit row breaks the chained checksum verification.
- [ ] `CMPL-022/023` Idle sessions auto-logout at the configured timeout; password policy is enforced.
- [ ] `CMPL-024` A critical change is blocked until a second authorized user approves it.
- [ ] `CMPL-040/041` A custom script cannot access host FS/network and is killed on CPU/memory overrun.
- [ ] `CMPL-050` The product emits an EDR exclusion list covering the SQLite write path.
- [ ] `CMPL-060` Building with a protocol feature disabled produces a binary without that driver's code.
- [ ] `CMPL-070` All listed security features operate on an air-gapped host.
