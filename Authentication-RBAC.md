# 🔐 Authentication & RBAC


*Logins, sessions, roles/permissions, per-user Fabric scoping and 2FA.
Split out of [Architecture](Architecture) so this one topic is easier to
search — start there for the rest (UniFi integration, audit log,
notifications, HTTP hardening).*

Every page requires a valid session except `/login`, `/login/totp`,
`/login/webauthn/options` + `/login/webauthn/verify`, the
`/auth/oidc/...` endpoints, `/healthz`, and static assets — enforced by one ASGI middleware,
`app.auth.middleware.require_auth`, registered in `app/main.py` before the
security-headers middleware so CSP etc. still land on a redirect-to-login
response.

### No accounts are ever auto-created

Every `User` row is created inside ucc first, through **Users** —
never by LDAP or OIDC. `auth_provider` (`local`/`ldap`/`oidc`) only
decides *how* an existing account proves who it is:

- **`local`**: a password stored here, argon2id-hashed.
- **`ldap`**: `username` doubles as the LDAP username. `authenticate`
  does search-then-bind: a service account searches for the DN by
  username (filter-escaped), a *second*, independent connection binds as
  that DN with the entered password. Empty password rejected before the
  bind step — many directories treat that as a successful
  "unauthenticated bind". `AppSettings.ldap_tls_verify` (on by default)
  controls cert verification for `ldaps://`/StartTLS — `ldap3.Server`
  defaults to *no* verification without an explicit `Tls` object, so
  `app.auth.ldap` always passes one; turning it off is an explicit
  opt-out for a directory with a known self-signed cert.
- **`oidc`**: redirected to the provider (Authlib, auth-code flow); on
  callback, matched by comparing `username` against a configurable claim
  (`oidc_username_claim`, default `email`). Matching by `email` refuses a
  login whose ID token/userinfo says `email_verified: false` (audit-logged
  as a denied `user.login`) — otherwise anyone able to register that
  address at the provider could sign in as the ucc account; a provider that
  doesn't send `email_verified` at all (Entra ID) is unaffected. No account created/updated
  from provider claims. Login button reads "Log in with OIDC" unless
  `oidc_provider_name` names the real provider.

`/login` is shared by `local`/`ldap`; `check_password` looks the
username up and branches internally. An `oidc` account hitting the
password form gets the same generic wrong-password message.

**Login is two steps**: `GET /login` collects only the username (+ OIDC
button if enabled), then `/login/password?username=...` offers a
passkey *or* password — a passkey there signs straight in, no password
ever submitted, GitHub/Google-style. `username` travels as a plain query
param, not a secret, trusted for nothing beyond "whose passkeys to
offer" — real auth is the password form (still `POST /login`) or
WebAuthn. The passkey button always shows on step two regardless of
whether the account has one or exists at all — enumeration-resistance
(`_resolve_webauthn_login_user`'s docstring). A passkey used this way
needs no further factor — already *is* one — straight to `_finish_login`,
same endpoint a post-password TOTP/passkey confirmation lands at.

### Sessions are server-side rows, not a signed cookie

`UserSession` is a DB row per login; the cookie carries an opaque random
token, only its SHA-256 is stored — a DB leak alone doesn't hand over a
live session. Revocable immediately: disabling a user, a password reset,
or "log out everywhere" all mark rows revoked. Sessions slide
(`SESSION_IDLE_TIMEOUT`, 12h, extended per request) up to an absolute
cap (`SESSION_ABSOLUTE_MAX`, 30 days).

The middleware runs outside FastAPI's DI, opening a DB session via
`request.app.state.db_session_factory` — same pattern `app/tasks/jobs.py`
uses, so tests can point it at their own SQLite engine.

Two *signed but stateless* values exist, both `itsdangerous.
URLSafeTimedSerializer` keyed by `SECRET_KEY`, 5-minute expiry, neither
granting a session alone: the pending-2FA ticket for the gap between
"password/LDAP passed" and "second factor confirmed" (also read by
WebAuthn login — same mid-login state regardless of which factor), and
the WebAuthn challenge ticket for one ceremony's challenge. `SECRET_KEY`
also signs the OIDC-flow session cookie.

### RBAC: custom roles, a fixed permission set

An admin defines named `Role`s and picks exactly which of the fixed
`Permission`s each grants, then assigns **one role per user**.
Resource-grained, not per-object:

| Permission | Allows |
|---|---|
| `fabric.view` | List and open Fabrics and everything synced under them; request an immediate sync |
| `fabric.manage` | Add, edit (incl. replacing the API key), disable and delete Fabrics |
| `update.run` | *Reserved* — ucc can't run updates (Site Manager has no endpoint for it) |
| `update.override` | Allow a release whatever its AI risk level (its pending updates become GO), or withdraw that |
| `release.manage` | Ask for a re-assessment, set or clear a manual risk level, schedule "Re-assess releases" |
| `ai.access` | Reach the AI assistant at all (each tool is still gated separately) |
| `scheduling.view` / `.manage` | See / create, edit and run scheduled tasks |
| `notification.view` / `.manage` | See / edit notification rules and templates |
| `audit.view` | Read and export the audit log |
| `settings.view` / `.manage` | See / change Settings (retention, LDAP/OIDC/syslog/SMTP, AI providers); `settings.view` also opens the Status page |
| `user.manage` | Users, roles and sessions |
| `user.impersonate` | Sign in as another account |

A `MANAGE` permission always also grants the matching `VIEW`
(`_MANAGE_IMPLIES_VIEW`) — otherwise `fabric.manage` without
`fabric.view` would 403 on every Fabric page (GETs gate at the *view*
level, state-changing routes add their own). `update.run`,
`update.override` and `release.manage` are independent of
`fabric.manage` and of each other — overriding the AI safety gate is a
deliberately bigger decision than running an update the policy accepts.

> [!IMPORTANT]
> Permissions themselves are resource-grained rather than per-object: a role
> grants `fabric.view`, not "view Fabric X". *Which* Fabrics an account may
> use those permissions on is a separate, orthogonal, opt-in layer — see
> "Fabric scoping" below. Nothing else is per-object: nothing is "private"
> to whoever created it, and scheduled tasks are not owned by their author.

### Time-limited per-user permissions: on top of the role, not instead of it

**Users → edit a user → Temporary permissions** grants one `Permission`
directly to *this account*, expiring after a chosen number of hours
(`TemporaryPermissionGrant`, up to `MAX_GRANT_HOURS` — 30 days) — "this
user gets `update.override` for 2 hours," no role edit, no disposable role.

`User.has_permission` checks the *union* of the role's own permissions
and currently-active temporary grants (`active_temporary_permissions`, a
plain in-memory filter — no query, no background job). Like
`Role.permission_grants`, `temporary_permission_grants` is
`lazy="selectin"` on `User`, so every session-resolving request already
has what it needs; an expired grant just stops counting the instant
`expires_at` passes, same as a session's own expiry. `role_has_permission`
(the role-only check `app/web/routes/users.py` uses to simulate "would this
account still have `user.manage` if its role changed?") deliberately
never considers temporary grants — those are per-user, not per-role, so
there is nothing for a role-only check to see.

A grant can also be ended early (`revoked_at`) from the same page. Both
the grant and the revoke are audit-logged
(`user.temporary_permission.grant`/`.revoke`).

### Impersonate: signing in as another account

**Users → "Sign in as"** (`user.impersonate`, `app/web/routes/impersonation.py`)
lets an admin act as any other account without knowing its password — for
reproducing what a restricted role actually sees, or helping someone
without asking for their credentials.

- **How the session swap works**: starting it doesn't touch the admin's
  own session row at all. It creates a brand-new `UserSession` for the
  target account (tagged `impersonator_id`), points the browser's session
  cookie at that new session, and stashes the admin's own raw session
  token in a second, signed, httponly cookie (`impersonation_return`) —
  unreadable/untamperable in the browser in between.
- **Ending it is folded into the ordinary "log out" button**, not a
  separate control: logging out of an impersonated session restores the
  admin's own original session instead of signing out entirely — like
  closing a `su` shell. A full, ordinary logout only happens if the return
  cookie is missing/expired or the original session no longer validates.
- **Guardrails**: an admin can't impersonate themselves, can't start a
  second impersonation on top of one already active (stop first), and can
  never impersonate an account that itself holds `user.impersonate` — no
  admin-on-admin impersonation and no impersonation chains. A disabled
  account can't be impersonated either. Impersonating also never widens
  the admin's own access: the target may not hold any (effective,
  temporary grants included) permission the admin lacks, and a
  Fabric-restricted admin can only impersonate an account whose own Fabric
  scope lies inside theirs — never an unrestricted one. Such an attempt is
  a 403 and its own `user.impersonate.denied` audit entry.
- **Audit trail**: starting and stopping are their own entries
  (`user.impersonate.start`/`.stop`) naming both accounts. Every action
  taken *during* the impersonated session is audit-logged exactly like
  normal, under the impersonated account — `request.state.impersonator`
  is available to any call site that wants to additionally record who was
  really driving (the topbar banner below uses it purely for display).
- **UI**: the header shows the impersonated account's name with the
  admin's own name alongside it in a colored tag, so it's never ambiguous
  which account is "you" right now.

### Fabric scoping: which Fabrics an account may see

An orthogonal layer on top of the permission matrix — permissions decide
*what* an account may do, this decides *in which Fabrics*.

- **Model**: `UserFabricAccess`, a plain many-to-many join of `users` ×
  `fabrics`. One row = "this account may see this Fabric and everything
  synced under it" (consoles, sites, devices).
- **Default**: **zero rows = unrestricted**, sees every Fabric. One or
  more rows restricts to exactly those Fabrics, so "unrestricted" can never
  be reached by accident from a partial grant.
- **Where it's set**: Users page (`user.manage`), a checkbox list —
  account administration, not a new `Permission`. Audit-logged
  (`user.fabric_access.update`). An admin can't change **their own**
  scope, mirroring the self-role-change guard.
- **Enforcement**: one service, `app/services/access_scope.py`, used
  everywhere — the Fabric list and detail pages, the inventory panel,
  scheduling targets, Dashboard counts, the live-update WebSocket and the
  AI assistant's tools. Out of scope reads as **404, never 403** (a 403
  confirms the row exists).
- **"All Fabrics"**: **refused outright as a scheduling target** for a
  restricted account (server-side at create/edit, not just hidden) — a
  stored schedule outlives the scope that created it.
- **Not affected**: the **audit log** — `audit.view` stays global (a
  partial security trail would be worse than none). Scheduled tasks are
  scope-checked when written, never when they fire.

### Guardrails against locking everyone out

- **Self-protection**: can't deactivate, delete, or change the role of your own account.
- **Last-admin protection**: `count_active_users_with_permission` checks,
  before committing, whether a change would leave *nobody* holding
  `user.manage`. The **role**-level check (editing a role to drop
  `user.manage`) is the one that bites in practice.

### Brute-force lockout, shared by password and TOTP

Both the password/LDAP-bind step and the TOTP-code step increment
`failed_login_attempts`/`locked_until`: **5 failures locks the account
for 15 minutes**, reset on any success.

### Generic failure messages, except for lockout

Nonexistent username, wrong password, inactive account, `oidc` account
hitting the password form — all render the identical "Invalid username
or password" (no enumeration). **Locked-out** gets a distinct message.

### TOTP: opt-in, self-service, with recovery codes

`local`/`ldap` only, not `oidc`. Self-service enrollment — only the
owner can scan the QR (confirmed by entering a real code before
anything persists). Rendered as inline SVG, not `<img src="data:...">`, so no `img-src` CSP exception needed.

Eight one-time recovery codes generated at enrollment (shown once,
argon2-hashed), regenerated wholesale on TOTP disable+re-enable or via
"Regenerate recovery codes" — which needs a fresh *TOTP* code, not a
recovery code, so one leaked code can't relearn the batch.

### WebAuthn/passkeys: a second factor alongside (or instead of) TOTP

`app.auth.webauthn` wraps py_webauthn — derives RP id/origin from the
live `Request`, not a config value (same reasoning as OIDC's redirect
URI: getting either wrong fails the ceremony, no sensible static
default), around one `WebAuthnCredential` row per authenticator
(credential id, public key, signature counter, device type,
`backed_up`). `local`/`ldap` only, same restriction as TOTP.

Both the RP origin and OIDC's redirect URI need `request.url.scheme`
correct — `ProxyHeadersMiddleware` (outermost in `app.main`) must
correct it from `X-Forwarded-Proto` first behind a reverse proxy, or
both derive "http" regardless of what the browser used, and WebAuthn
fails with "Unexpected client data origin". See `TRUSTED_PROXY_IPS`.

Both ceremonies (registration, login second-factor) follow the same
shape: a `GET .../options` route generates a challenge, hands back
browser-ready JSON, stashes it in a short-lived signed cookie (5 min,
`purpose` "register"/"authenticate" so one can't replay as the other);
`webauthn.js` decodes it, drives `navigator.credentials.create()`/
`.get()`, submits as a normal form POST to `.../verify` — no fetch round
trip once the ceremony completes. A non-advancing signature counter is
the spec's clone-detection signal and hard-fails; two authenticators
both stuck at count 0 (common for counter-less platform passkeys) is
accepted — py_webauthn only flags a **decrease or non-increase from a
previously nonzero count**.

A passkey works two ways, both ending at `_finish_login`: **primary**,
from step two of login, before any password check; or **second
factor**, when `POST /login` routes an account with TOTP or a
registered passkey to `/login/totp` instead of finishing directly (that
page shows the TOTP form only if enabled, and a passkey button whenever
one exists). `_resolve_webauthn_login_user` distinguishes the two
contexts for the shared options/verify routes — a `pending_totp` ticket
present means second-factor; its absence + a `username` value means
primary (WebAuthn's own cryptographic proof establishes identity either way).

### Role-enforced TOTP: real-time, not just a login-time redirect

`Role.require_totp` mandates a second factor — TOTP, or a registered
passkey, either satisfies it — for everyone holding a given role.
`app.auth.middleware` checks the *current* session's user's *current* role
and *current* `totp_enabled`/passkey state on **every request** (a cheap
in-memory pre-check, `_needs_second_factor_check`, keeps the extra
passkey-count query off the hot path for accounts that don't need it), so
toggling the flag on takes effect on the next request of every affected
user. A blocked user may reach exactly `GET`/`POST /account/totp/enroll`,
`GET /account/webauthn/register/options` + `POST .../verify`, the account
page they're linked from, and `/logout`; everything else redirects to the
TOTP enrollment page (or, for an `HX-Request`, sends `HX-Redirect` so htmx
navigates the whole page) — registering a passkey there satisfies the
block exactly like enrolling TOTP would.

By contrast `User.must_change_password` only steers `_finish_login`'s
post-login redirect (`app/web/routes/auth.py`), so an already-logged-in
user is unaffected until they log out and back in.

OIDC accounts are unconditionally exempt from `require_totp`, since TOTP
isn't offered to them at all.

### OIDC's "session" is unrelated to the app's own

Authlib's Starlette integration stashes `state`/`nonce` across the redirect
to and from the provider in Starlette's own `SessionMiddleware`
(`app/main.py`, cookie `oidc_flow`, `SameSite=Lax` since `Strict` would
drop it on the provider's redirect back, 10-minute expiry). A completed
OIDC login then creates a real session via the same `create_session` path
local/LDAP logins use.

A fresh OIDC client is registered from current `AppSettings` on every login
attempt rather than once at startup, since issuer/client ID/secret are
editable at runtime; the cost is one extra discovery-document fetch per
login.

### Bootstrapping the first account

`scripts/create_admin.py` is the one way into a fresh deployment: creates
(or reuses) an "Administrator" role with every permission and a `local`
account with a prompted password. A CLI script, not an unauthenticated
"first-run setup" page.

`scripts/reset_account.py` is the same idea for an account already
locked out (forgotten password, lost TOTP device) — console-only, able
to bypass a locked account's second factor precisely because it needs shell access.

### Per-IP login rate limiting, alongside per-account lockout

`check_rate_limit` caps **30 attempts / 5 minutes** per source IP on
both `POST /login` and `POST /login/totp` — a Redis `INCR`+`EXPIRE`
fixed-window counter, same Redis *server* Celery uses but shares nothing
else with the queue. High by design: blunts credential stuffing/
enumeration at scale without locking out a shared office/VPN IP.

### Per-user UI language (i18n)

Each account has its own UI language (**My account → Language**),
self-service, defaulting to the deployment's own configured default if
never chosen (`User.locale` is nullable — `NULL` means "use the default,"
not a stored code) — `DEFAULT_LANGUAGE` in `.env`, English (`en`) unless
set otherwise; `scripts/setup.py` asks for this on a fresh install. See
[Installation](Installation)'s env var table.
`app.i18n` deliberately isn't `gettext`/Babel — a flat JSON file per
locale is the lowest-friction format for a translator with no Python
tooling, and there's no other i18n need (dates already render in
`Settings.tz`, not per-locale).

**Adding a language needs no code change** — drop a new
`app/i18n/locales/<code>.json` file:

```json
{
  "meta": { "code": "xx", "label": "Native name" },
  "strings": { "nav.dashboard": "...", "...": "..." }
}
```

`meta.code` must match the filename stem (mismatch skips + logs the
whole file rather than silently registering under the wrong code).
Doesn't need every key: `translate()` falls back key-by-key to English,
then the literal key, so a partial translation degrades to readable
English, never a blank/crash. Picked up on next process restart (parsed
once at first use, per process) — no migration, no Settings toggle.

Wired in three places: `app.auth.middleware` sets `request.state.locale`
on *every* request (anonymous default, or the account's choice once a
session resolves); the Jinja global `t(request, "some.key", **kwargs)`
looks it up (`**kwargs` `str.format`-substituted); `POST /account/locale`
(web) and its REST equivalents let an account change its choice — an
unrecognized code silently falls back to default rather than rejecting.

**Coverage today**: the entire app — every template either calls `t()`
for its strings or has none of its own (a pure macro/wrapper). Both
shipped locales (`en.json`, `cs.json`) translate every key. A new string
needs the same treatment — wrap it, add the key to every locale file,
per CLAUDE.md's i18n-parity rule. One page renders only in English by
design: `auth/totp_challenge.html` (reached before a session resolves to
an account, same reason `login.html` always renders in English) — its
markup is translated the same as anywhere else, it just never sees a
non-default locale in practice. `auth/totp_enroll.html`, reached from
the authenticated Account page, does render in the account's own language.

> [!WARNING]
> A translated string with literal quote marks or other HTML-special
> characters around a `{placeholder}` (e.g. `"No match for
> \"{query}\"."`) needs `| safe` on the `t(...)` call, and the
> interpolated value pre-escaped with `| e`
> (`t(request, "...", query=q | e) | safe`) — otherwise Jinja's
> autoescape HTML-entity-escapes the *whole* string (the template's own
> literal `"` becomes `&#34;`), since it's now one expression instead of
> quotes as untouched markup around a separately-escaped `{{ q }}`. Bit
> debcontrol's machine search this exact way — pre-escaping the interpolated
> value (not skipping `| safe` and losing the literal quotes) is what
> keeps it safe against a free-text search term containing HTML.

### No REST API

ucc deliberately has no REST API, no API tokens and no Swagger UI — every
action needs a browser session and a CSRF token. `/api/` is not on the
auth middleware's public allowlist, so a request there is treated like
any other unauthenticated page request.
