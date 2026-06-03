---
title: Licensing & Activation
status: stable
audience: claude-code
related:
  - ../00-overview/licensing-and-tiers.md
  - ../40-cli/cli-reference.md
  - ./deployment.md
  - ../GLOSSARY.md
---

# Licensing & Activation

> Air-gap-friendly, hardware-fingerprint licensing for Voltrus Core. Activation binds a
> [Polar.sh](https://polar.sh) license key to a machine's
> [hardware fingerprint](../GLOSSARY.md#hardware-fingerprint) with fuzzy 3-of-5 matching, and works
> fully offline. The feature→tier matrix in
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md) is gated by this license state.

> **Minimum tier:** N/A — licensing is the mechanism that enforces every other tier. Tier feature
> gating ties directly to the activated license; see
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md) (the matrix wins on any
> discrepancy).

Note: requirement IDs here use the `LIC-1xx` range; `LIC-001`..`LIC-004` are owned by
[licensing-and-tiers.md](../00-overview/licensing-and-tiers.md). Suggested crates are deferred to
[tech-stack.md](../10-architecture/tech-stack.md).

## 1. License keys

- **LIC-100** A license key **MUST** be a Polar.sh key of the form `polar_sh_key_…`. The key alone
  does not grant runtime; it must be **activated** and bound to hardware.

## 2. Hardware fingerprint

- **LIC-101** The fingerprint **MUST** be a composite of 5 stable machine components (e.g. CPU id,
  primary MAC, machine/board id, primary disk serial, OS install id). The exact set is documented in
  code; no single component is authoritative.
- **LIC-102** Activation binding **MUST** tolerate hardware change via **fuzzy 3-of-5 matching**: a
  license remains valid as long as at least 3 of the 5 components still match the bound fingerprint.

## 3. Offline (air-gapped) activation flow

```mermaid
sequenceDiagram
    participant S as Voltrus Server (air-gapped)
    participant P as Operator + Internet PC
    participant A as activate.voltrus.id (activation server)
    S->>S: ./voltrus --generate-request KEY
    Note over S: license-request.bin = fingerprint + key
    S-->>P: copy license-request.bin
    P->>A: upload license-request.bin
    A->>A: verify key, sign with private key
    A-->>P: license-activation.bin
    P-->>S: copy license-activation.bin
    S->>S: ./voltrus --import-activation license-activation.bin
    Note over S: verify signature (embedded public key) + bind hardware
    S->>S: ./voltrus --license-status
```

The same diagram is mirrored at
[diagrams/license-activation-sequence.mmd](../diagrams/license-activation-sequence.mmd).

Steps:

1. On the air-gapped server, generate a request:
   ```bash
   ./voltrus --generate-request polar_sh_key_xxxxxxxx
   # → license-request.bin   (hardware fingerprint + key)
   ```
2. Copy `license-request.bin` to an internet-connected PC and upload it to
   `https://activate.voltrus.id` → download `license-activation.bin`.
3. Copy `license-activation.bin` back to the server and import it:
   ```bash
   ./voltrus --import-activation license-activation.bin
   # verifies signature with the embedded public key, then binds to hardware
   ```
4. Check status:
   ```bash
   ./voltrus --license-status
   ```
   ```json
   {
     "status": "active",
     "license_key": "polar_sh_key_xxxxxxxx",
     "expires_at": "2099-12-31T23:59:59Z",
     "days_remaining": 26934
   }
   ```

- **LIC-110** `./voltrus --generate-request KEY` **MUST** write `license-request.bin` containing the
  local hardware fingerprint plus the supplied key; it **MUST NOT** require network access.
- **LIC-111** `./voltrus --import-activation <FILE>` **MUST** verify the activation signature against
  the **embedded public key**, confirm the activation matches this machine's fingerprint
  (per [LIC-102](#2-hardware-fingerprint)), and only then persist the bound license state.
- **LIC-112** `./voltrus --import-activation` **MUST** reject an activation whose signature fails or
  whose fingerprint matches fewer than 3 of 5 components, leaving prior license state unchanged.
- **LIC-113** `./voltrus --license-status` **MUST** print JSON with
  `{status, license_key, expires_at, days_remaining}`.
- **LIC-114** The whole offline flow **MUST** require zero outbound connectivity from the server; only
  the operator's separate internet PC contacts the activation server.

## 4. Quick online activation

- **LIC-120** `./voltrus --online-activate KEY` **MAY** be used when the server has internet: it
  performs the request→sign→import round-trip against `activate.voltrus.id` in one step, producing the
  same bound state as the offline flow.

## 5. Moving servers / re-binding

- **LIC-130** Because a license is bound to one fingerprint, moving to new hardware **MUST** require
  clearing the prior binding — by contacting support or using `activate.voltrus.id/admin` to release
  the key — before it can re-activate elsewhere.

## 6. Activation server contract (out of core scope)

The activation server is a **separate component**, not part of the Voltrus Core binary. Core only
needs to interoperate with its file contract:

| Direction | Artifact | Produced by | Consumed by |
|-----------|----------|-------------|-------------|
| in | `license-request.bin` (fingerprint + key) | core `--generate-request` | activation server |
| out | `license-activation.bin` (signed activation) | activation server (private key) | core `--import-activation` |

- **LIC-140** The activation server **MUST** sign `license-activation.bin` with a **private key**
  whose corresponding **public key is embedded in the Voltrus Core binary**; core verifies offline
  with that embedded key (per [LIC-111](#3-offline-air-gapped-activation-flow)). The private key
  never ships with core.

## 7. Tier gating

- **LIC-150** Runtime feature availability **MUST** be derived from the activated license's tier,
  enforcing the matrix in [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md). With no
  valid activation, the binary runs in the Free tier (and the 2-hour engineering runtime window per
  the [Engineering runtime](../GLOSSARY.md#engineering-runtime) glossary entry).

## Acceptance Criteria
- [ ] `LIC-100` Only `polar_sh_key_…` keys are accepted for activation.
- [ ] `LIC-101/102` Fingerprint is 5-component; license stays valid while ≥3 components match.
- [ ] `LIC-110` `--generate-request KEY` writes `license-request.bin` offline.
- [ ] `LIC-111/112` `--import-activation` verifies the embedded-public-key signature, binds on a
      3-of-5 match, and rejects bad signatures or <3 matches without altering state.
- [ ] `LIC-113` `--license-status` emits `{status, license_key, expires_at, days_remaining}` JSON.
- [ ] `LIC-114` The offline flow needs no outbound connectivity from the server.
- [ ] `LIC-120` `--online-activate KEY` yields the same bound state in one step.
- [ ] `LIC-130` Re-binding to new hardware requires clearing the prior binding.
- [ ] `LIC-140` Activation is signed by the server's private key and verified by the embedded public key.
- [ ] `LIC-150` Tier features follow the licensing-and-tiers matrix; no activation ⇒ Free tier.
