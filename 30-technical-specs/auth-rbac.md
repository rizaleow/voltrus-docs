---
title: Authentication & RBAC
status: draft
audience: claude-code
related:
  - ../10-architecture/data-model.md
  - ./rest-api.md
  - ./compliance-security.md
  - ../40-cli/cli-reference.md
---

# Authentication & RBAC

> Authentication (local users, JWT sessions, and Enterprise SSO/SAML/LDAP) and authorization via
> four roles plus per-screen/per-action Custom roles. Local auth is the air-gapped default; no
> identity provider is required to run Voltrus. See [RBAC](../GLOSSARY.md#rbac).

> **Minimum tier: Free** for local auth, JWT, and the Admin/Operator/Viewer roles. Custom roles
> require **Professional+**; OIDC/SAML/LDAP require **Enterprise**. The matrix is authoritative in
> [licensing-and-tiers.md](../00-overview/licensing-and-tiers.md).

Suggested crates: `argon2` (Argon2id hashing), `jsonwebtoken` (JWT), `openidconnect` (OIDC),
`samael` (SAML 2.0), `ldap3` (LDAP). Defer to [tech-stack.md](../10-architecture/tech-stack.md).

## Local authentication (default)

Users live in the embedded SQLite [`users`](../10-architecture/data-model.md#users-roles-api_keys)
table. Passwords are hashed with **Argon2id** ([DATA-030](../10-architecture/data-model.md#users-roles-api_keys)).
An Admin creates and manages all local users.

- **AUTH-001** Local user passwords **MUST** be hashed with Argon2id; the plaintext **MUST NOT** be
  stored or logged. `users.source` for local users is `local`.
- **AUTH-002** On first boot with no users, the system **MUST** create an `admin` account with a
  random 16-character password, printed once to stdout/log, and **MUST NOT** persist the plaintext.
- **AUTH-003** The `--reset-admin-password` CLI flag **MUST** regenerate the admin password and
  print it once. See [cli-reference.md](../40-cli/cli-reference.md).
- **AUTH-004** Admins **MUST** be able to create, disable (`users.enabled=0`), and delete users and
  assign each a role; disabled users **MUST** be denied authentication.

## JWT sessions

After credential verification the server issues a signed JWT used as the session token (cookie or
`Authorization: Bearer`).

```yaml
auth:
  jwt_secret: "${JWT_SECRET}"   # HMAC signing secret; rotated invalidates sessions
  token_expire_hours: 24
```

- **AUTH-010** Session tokens **MUST** be JWTs signed with `auth.jwt_secret` (HS256) carrying at
  least `sub` (user id), `role`, and `exp`.
- **AUTH-011** `exp` **MUST** be set to `now + token_expire_hours` (default 24); expired tokens
  **MUST** be rejected with `401`.
- **AUTH-012** Changing `jwt_secret` **MUST** invalidate all existing sessions.

## SSO / OIDC (Enterprise)

OpenID Connect via authorization-code flow. Works with Keycloak, Auth0, Azure AD, or any OIDC
provider.

```yaml
auth:
  oidc:
    enabled: true
    issuer: "https://keycloak.corp.lan/realms/plant"
    client_id: "voltrus"
    client_secret: "${OIDC_SECRET}"
    redirect_uri: "https://voltrus.plant.lan/auth/oidc/callback"
```

```mermaid
sequenceDiagram
    participant U as Browser
    participant V as Voltrus Core
    participant I as OIDC Provider
    U->>V: GET /login (SSO)
    V->>U: 302 redirect to authorize URL
    U->>I: GET authorize (client_id, redirect_uri, state, nonce)
    I->>U: login + consent
    U->>I: credentials
    I->>U: 302 redirect_uri?code=...&state=...
    U->>V: GET redirect_uri?code=...
    V->>I: POST token (code, client_secret)
    I->>V: id_token + access_token
    V->>I: GET userinfo (access_token)
    I->>V: claims (sub, email, groups)
    V->>V: map groups to role, JIT provision user
    V->>U: Set-Cookie JWT session
```

The same diagram is mirrored at [diagrams/auth-sequence.mmd](../diagrams/auth-sequence.mmd).

- **AUTH-020** OIDC **MUST** use the authorization-code flow with `state` (CSRF) and `nonce`
  (replay) validation and **MUST** verify the `id_token` signature against the issuer's JWKS.
- **AUTH-021** On first OIDC login the user **MUST** be JIT-provisioned with `source=oidc`; group
  claims **MUST** map to a Voltrus role via configured mapping.

## SAML 2.0 (Enterprise)

```yaml
auth:
  saml:
    enabled: true
    idp_metadata_url: "https://idp.corp.lan/metadata"
    entity_id: "voltrus.plant.lan"
    acs_url: "https://voltrus.plant.lan/auth/saml/acs"
```

- **AUTH-030** SAML **MUST** consume IdP metadata from `idp_metadata_url`, validate signed
  assertions, and JIT-provision users with `source=saml`.

## LDAP (Enterprise)

```yaml
auth:
  ldap:
    enabled: true
    url: "ldaps://dc.corp.lan:636"
    base_dn: "ou=users,dc=corp,dc=lan"
    bind_dn: "cn=voltrus,ou=svc,dc=corp,dc=lan"
    bind_password: "${LDAP_BIND_PASSWORD}"
    group_role_map:
      "cn=scada-admins,ou=groups,dc=corp,dc=lan": "Admin"
      "cn=operators,ou=groups,dc=corp,dc=lan": "Operator"
```

- **AUTH-040** LDAP auth **MUST** bind with `bind_dn`/`bind_password`, search under `base_dn`, then
  re-bind as the user to verify credentials.
- **AUTH-041** LDAP group membership **MUST** map to a Voltrus role via `group_role_map`; matched
  users are JIT-provisioned with `source=ldap`.

## Roles & permissions

Roles live in [`roles`](../10-architecture/data-model.md#users-roles-api_keys); Custom-role grants
are encoded in `roles.permissions_json`
([DATA-032](../10-architecture/data-model.md#users-roles-api_keys)).

| Role | Capability |
|------|------------|
| Admin | Full access: users, devices, config, flows, screens, everything. |
| Operator | Dashboards, alarm acknowledgement, recipe loading. |
| Viewer | Read-only: view dashboards and data; no mutations. |
| Custom (Pro+) | Per-screen and per-action permissions from `permissions_json`. |

- **AUTH-050** Every API route **MUST** declare a required permission; the middleware **MUST** deny
  with `403` when the caller's role lacks it.
- **AUTH-051** Built-in roles Admin/Operator/Viewer **MUST** exist on every install; Operator
  includes `alarm:ack` and `recipe:load`, Viewer is read-only.
- **AUTH-052** Custom roles (**Professional+**) **MUST** resolve grants from `permissions_json` as a
  set of `resource:action`/per-screen entries; absence of a grant denies.

## API keys

Programmatic access uses bearer API keys, created in Settings → API Keys, hashed at rest in
[`api_keys`](../10-architecture/data-model.md#users-roles-api_keys).

- **AUTH-060** API keys **MUST** be presented as `Authorization: Bearer vt_sk_...` and matched by
  `prefix` then verified against `key_hash`; only the hash and prefix are stored
  ([DATA-031](../10-architecture/data-model.md#users-roles-api_keys)).
- **AUTH-061** The plaintext key **MUST** be shown exactly once at creation and never retrievable
  again. See [rest-api.md](./rest-api.md).
- **AUTH-062** An API key **MUST** inherit the owning user's role and permissions and be revocable
  (delete row) without affecting other keys.

## Acceptance Criteria
- [ ] `AUTH-001` Stored passwords are Argon2id; plaintext never appears in DB or logs.
- [ ] `AUTH-002/003` First boot prints a random 16-char admin password once; `--reset-admin-password` regenerates it.
- [ ] `AUTH-010/011` A valid login yields an HS256 JWT with `exp = now + token_expire_hours`; expired tokens get `401`.
- [ ] `AUTH-012` Rotating `jwt_secret` rejects previously issued tokens.
- [ ] `AUTH-020/021` OIDC code flow validates `state`/`nonce`/signature and JIT-provisions with group→role mapping.
- [ ] `AUTH-030` SAML validates signed assertions from IdP metadata and provisions `source=saml`.
- [ ] `AUTH-040/041` LDAP bind+search+rebind authenticates and maps group→role.
- [ ] `AUTH-050/052` A route's required permission is enforced; a Custom role missing a grant gets `403`.
- [ ] `AUTH-060/061` A `vt_sk_` key authenticates via prefix+hash and is shown only once at creation.
