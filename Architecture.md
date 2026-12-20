# 🏗️ Architecture


*The deep-dive reference — every "why", including the ones learned the hard way. Start at [Home](Home) if you just want the map.*

## 🗺️ Where to find things

This page covers the stack, project layout, and the cross-cutting
security essentials (CSRF, HTTP headers, startup validation, container
hardening). Everything feature-specific has its own page, split out here
specifically so a long single document doesn't get harder to search as
the app grows:

| Page | Covers |
|---|---|
| [📡 UniFi Integration](UniFi-Integration) | Fabrics, API key handling, the inventory sync, the connector proxy, release assessment and GO/STOP |
| [🔐 Authentication & RBAC](Authentication-RBAC) | Logins (local/LDAP/OIDC), sessions, roles/permissions, temporary grants, Fabric scoping, TOTP/WebAuthn, per-user UI language |
| [📝 Audit Log](Audit-Log) | Who/what/outcome/when, hash-chain integrity, retention, CSV/JSON export, syslog/SIEM forwarding |
| [🔔 Notifications](Notifications) | Rules (event/recipients/Fabric scope), role-based targeting, templates & placeholders, per-recipient locale, email/webhook delivery |
| [🧠 AI Assistant](AI-Assistant) | The chat assistant and its tool/permission model |

## 🧱 Stack

| Layer | Choice | Notes |
|---|---|---|
| Language | Python 3.15.2 | base image pinned by digest as well as tag |
| Web framework | FastAPI | async; the OpenAPI/Swagger endpoints are disabled — no REST API |
| Templates / UI | Jinja2 + [htmx](https://htmx.org) (vendored locally) | no SPA build, no CDN. One stylesheet (`app/web/static/css/style.css`), colors only through `--color-*` tokens (dark and light). Layout: content fluid up to 1680 px, running text at ~110 characters; every data table sits in a `.table-scroll` wrapper, so a wide table scrolls on its own and the page never scrolls sideways; the menu folds into ☰ below 1180 px. Checked on 4:3, 16:9, 16:10, 8:9, 8:10, 21:9, 10.5:9, 32:9 and a phone (0.4.1+). Feedback (0.4.5+, all CSP-safe static scripts): every `title` shows at once as a tooltip, also on touch (`tooltip.js`); a clicked submit button shows a spinner and ignores a second click (`busy.js`); the header shows what background work runs — syncs, the catalogue refresh, assessments calling the AI and waiting for a slot (`/activity`, an HTML fragment polled by `activity.js`; marks in Redis via `app.services.activity`, set already by the route that starts the work) — and when it's done says so and re-fetches the page's own content in place on the pages that list results. |
| Database | PostgreSQL 18.7 | via `asyncpg` + SQLAlchemy 2.1 (async); image pinned to an exact patch |
| Migrations | Alembic | async engine |
| Task queue / broker | Redis 8.12.2 | **broker _and_ result backend** for [Celery](https://docs.celeryq.dev/); also backs the login rate limiter and the live-update pub/sub; image pinned to an exact patch |
| Background tasks | [Celery](https://docs.celeryq.dev/) + Celery Beat | one `worker` process pool, exactly one `beat` scheduler — see [Background tasks](#background-tasks-celery-and-celery-beat) |
| UniFi API client | `httpx2` (the maintained successor of `httpx`, 0.4.0+) | async calls to UniFi Site Manager (`api.ui.com`) — `app/unifi/client.py`, the only place that talks to Site Manager |
| Release sources | `httpx2` | community.ui.com (anonymous GraphQL), Reddit (app OAuth), SearXNG / Brave Search — `app/releases/sources/`, read-only, every reply parsed defensively and fuzzed |
| Cron scheduling | [`croniter`](https://github.com/kiorky/croniter) | parses standard 5-field cron expressions for Scheduling; an expression that can never fire (e.g. `0 0 30 2 *`) is rejected on save (croniter 8 reports it only when asked for the next run) |
| Auth: passwords | [`argon2-cffi`](https://github.com/hynek/argon2-cffi) | argon2id hashing for local accounts |
| Auth: LDAP | [`ldap3`](https://github.com/cannatag/ldap3) | pure Python, no system libldap headers needed |
| Auth: OIDC | [`Authlib`](https://authlib.org/) | discovery, authorization-code flow, ID token validation |
| Auth: TOTP | [`pyotp`](https://github.com/pyauth/pyotp) + [`qrcode`](https://github.com/lincolnloop/python-qrcode) | RFC 6238 two-factor codes; QR rendered as inline SVG |
| Auth: WebAuthn/passkeys | [`webauthn`](https://github.com/duo-labs/py_webauthn) (py_webauthn) | registration/authentication ceremony verification (attestation/assertion signatures) |
| Reverse proxy (optional) | [Caddy](https://caddyproxy.com/) | automatic HTTPS, TLS 1.3 only, HTTP/3 |
| Packaging / lockfile | [`uv`](https://docs.astral.sh/uv/) | `uv.lock` is committed |
| Containers | Docker (multi-stage build) + Docker Compose | |

```mermaid
flowchart LR
    Browser["Browser<br/>htmx, no SPA build"]
    Web["web<br/>FastAPI"]
    DB[("PostgreSQL")]
    Redis[("Redis<br/>broker + result backend")]
    Worker["worker<br/>Celery"]
    Beat["beat<br/>Celery Beat scheduler"]
    UI[["UniFi Site Manager<br/>api.ui.com"]]

    Browser <-->|HTTP / WebSocket| Web
    Web <--> DB
    Web -->|enqueue| Redis
    Redis --> Worker
    Beat -->|periodic sweeps| Redis
    Worker <--> DB
    Worker -->|HTTPS, X-API-Key| UI
```

One request/reply web tier, one Celery worker pool, one Beat scheduler —
see [Background tasks](#background-tasks-celery-and-celery-beat) for what
Beat actually schedules. `web` calls Site Manager only once, to validate
an API key when a Fabric is added or its key replaced; every sync runs in
`worker`.


### Dependency version notes

- **`redis-py` carries no upper pin** in `pyproject.toml` — just a lower
  bound. The effective ceiling comes from `kombu[redis]` (Celery's
  transport layer); the resolver currently lands on **redis-py 8.x**.
  > [!NOTE]
  > The client library version and the Redis **server** version are
  > independent — do not try to "match" them.
- **`openrouter` 1.3.76+ no longer caps `pydantic`** (earlier 1.x releases
  required `<2.13`), so the lock is on pydantic 2.14 — which Python 3.15
  needs anyway, for `pydantic-core` wheels built for it.
- **The app's own HTTP calls use `httpx2`** (0.4.0+: Site Manager,
  community.ui.com, Reddit, web search, webhooks), the maintained
  successor of `httpx` that `anthropic`, `openai` and `google-genai`
  build on too. Plain `httpx` (0.29) stays a dependency only
  because `authlib`'s Starlette client and `openrouter` import it.
- **Held back by upstream pins, not by ucc:** `python-dateutil` (celery
  pins 2.9), `tenacity` (google-genai `<9.2`), `packaging` (kombu's redis
  extra pins 26.3). `postgres:19` is out but a major Postgres upgrade
  needs a dump/restore of the data volume, so the image stays on 18 —
  `.github/dependabot.yml` ignores Postgres major versions until that
  migration is planned (minor/patch bumps still come). `google-genai` 3 defaults to the `v1` API; the
  Gemini client pins `v1beta` explicitly, the API it was written against.
- Versions in `pyproject.toml` are lower bounds (`>=`); exact, reproducible
  versions come from the committed `uv.lock`.
- Docker images for stateful services (`postgres:18.7`, `redis:8.12.2`,
  `caddy:2.11.9`) are pinned to an exact patch version, bumped deliberately
  — see [Installation](Installation#updating).

### Server-rendered + htmx, not a SPA

- Server-rendered Jinja2: no frontend build/deploy pipeline, no
  client-side API tokens, no JS framework supply chain.
- htmx for the self-refreshing panels (the Fabric inventory, the AI chat),
  vendored locally, not CDN. Its injected indicator `<style>` is turned off
  (`htmx-config` in `base.html`), since the strict CSP would block it.
  The same config also sets `allowEval: false` and `allowScriptTags: false`
  (defence in depth behind the CSP: no `hx-on`/trigger-filter code is ever
  evaluated and no `<script>` in a swapped fragment is run, so a template
  must not rely on either) and `historyCacheSize: 0` (no page snapshot
  is ever kept in `sessionStorage`).
- One shared stylesheet, a small utility-class set (`.button`, `.panel`,
  `.data-table`, `.badge`, `.alert`, `.form`, `.page-header`, ...).
- Collapsible mobile nav is a checkbox-driven CSS toggle, not JS — works
  under the strict CSP (no inline scripts), stays keyboard-operable
  (visually hidden via clip/absolute positioning, not `display: none`).
- Active nav link computed from `request.url.path` in `base.html`.
- `.alert`'s icon is an absolutely-positioned CSS `::before`, not a flex
  sibling, so several stacked `<p>` validation errors still work.
- Settings uses a tabnav macro (`partials/_tabnav.html`) but stays one
  route (`GET /settings?tab=checks|security|integrations|ai`) rather than
  one per tab — every POST handler redirects back to its own tab
  (`update_ldap_settings` always → `?tab=integrations`); an
  unrecognized/missing tab falls back to Checks & retention.
- The Fabric page's inventory panel changes when a Beat sync finishes
  with no browser request. It re-fetches itself on a `live-inventory`
  push (Redis pub/sub → `live_ws.py` → `live-updates.js`) and, as a
  fallback, every 120 s — the push is a doorbell, never data. The
  WebSocket handshake checks the session cookie, `fabric.view` and Fabric
  scope by hand (no HTTP middleware runs for it), and refuses a browser
  `Origin` whose hostname isn't the app's own `Host` (cross-site WebSocket
  hijacking; there is no CORS for WebSockets). Only the hostname is
  compared: nginx's `Host $host` drops the port. The panel's
  content is its own partial (`fabrics/_inventory.html`) swapped in as
  `innerHTML`, so the id'd wrapper with its `hx-trigger` stays put.

### Background tasks: Celery and Celery Beat

All background work runs on **Celery**, with the existing Redis instance
(`REDIS_URL`) as **both** the broker and the result backend:

| Kind | Examples | Triggered by |
|---|---|---|
| **Periodic sweep** | `sync_all_fabrics` → one `sync_fabric` per enabled Fabric (each successful sync then enqueues `discover_releases` → one `assess_release` per new release) | Celery **Beat**, a tick every minute; each Fabric is enqueued when its own interval (else the global one) has passed — both read on every tick |
| **Scheduler tick** | `run_due_scheduled_tasks` (every minute) | Celery **Beat**, `crontab()` |
| **Daily housekeeping** | audit-log purge, notification-log purge, `reassess_releases` (re-rate young releases with pending updates or in the catalogue) | Celery **Beat**, `crontab()` |
| **Release catalogue** | `refresh_release_catalog` (every `release_catalog_interval_hours`, default 24 h, plus once at Beat start via `beat_init`): the newest versions of every UniFi application | Celery **Beat**, `timedelta` |
| **One-off** | a Fabric's "Sync now", a scheduled task's action, an AI chat turn | a route or another task calling `some_task.delay(...)` |

Two Compose services back this: **`worker`** (executes tasks; safe to
scale) and **`beat`** (publishes the schedule; **must never be scaled past
one replica** — every replica would publish the same entries, so each daily
purge would fire once per replica).

Every periodic job is a declarative entry in
`celery_app.conf.beat_schedule`; no job re-enqueues itself. Beat owns the
cadence.

#### The Status page: each periodic job's last run

Every Beat task's one-line wrapper runs its coroutine through
`app.tasks.job_runs.tracked(name, ...)`, which overwrites one `JobRun` row
per `beat_schedule` key: started, finished, OK or failed, a one-line result
("catalog 50, queued 10") and, kept apart, the last failure and its error.
It is a status board, not a history, and best-effort — failing to write it
never breaks the job, and the job's own exception is recorded and
re-raised. Tests call the underscore coroutines directly, so they never
record. `/status` (`settings.view`) shows those rows with an estimated next
run (crontab entries from Celery's own estimate; the two `timedelta`
entries from the configured interval), whether a worker answers a 1-second
Celery ping, each visible Fabric's last sync, and the release assessments
queued and failed with their errors.

#### Async bodies, sync task wrappers

Celery tasks are synchronous; this app's logic (SQLAlchemy async sessions,
`httpx2`) is not. Every job is written twice over:

```python
async def _sync_fabric(fabric_id: str) -> dict[str, Any]:
    ...  # the real work

@celery_app.task(name="app.tasks.jobs.sync_fabric")
def sync_fabric(fabric_id: str) -> dict[str, Any]:
    return asyncio.run(_sync_fabric(fabric_id))
```

The wrapper is exactly one line so no logic lives on the sync side; tests
call the `_`-prefixed coroutine directly.

Every task is registered with an **explicit `name=`** rather than Celery's
auto-derived dotted path. Beat entries, `.delay()` call sites, and messages
already sitting in Redis all refer to a task by name — moving or renaming a
module must not silently orphan queued messages. The names are a contract.

> [!WARNING]
> **`celery.exceptions.TimeoutError` is not the builtin `TimeoutError`** —
> it does not subclass it. A few routes enqueue a task and block on its
> result inline; every one of them must catch
> `from celery.exceptions import TimeoutError as CeleryTimeoutError`.
> Catching the builtin compiles fine and turns the timeout branch into dead
> code. Related: `AsyncResult.get()` is a **blocking, synchronous** call,
> so those routes wrap it in `asyncio.to_thread(...)` — calling it straight
> from an `async def` handler stalls the entire event loop for the full
> duration.

#### Fork safety: the DB engine is rebuilt in every worker child

> [!IMPORTANT]
> Never shows up in the test suite (in-memory SQLite, single process) —
> only a real Postgres deployment.

Celery's default worker pool is **prefork**: the parent imports the whole
app — including `app/db/session.py`'s module-level async engine — and
*then* forks, so every child would otherwise inherit the same asyncpg
pool and open TCP sockets. Symptoms: sporadic
`InterfaceError`/`InternalClientError`, results for the wrong query, a
wedged worker.

`app/tasks/celery_app.py` connects a **`worker_process_init`** signal
handler that builds a fresh engine and session factory inside each forked
child, after the fork:

```python
@worker_process_init.connect
def _init_worker_process(**kwargs):
    from app.db import session as db_session
    db_session.engine = create_async_engine(...)
    db_session.AsyncSessionLocal = async_sessionmaker(bind=db_session.engine, ...)
    register_builtin_actions()   # idempotent; each child needs its own registry
```

> [!CAUTION]
> The inherited engine is **never** `dispose()`d — that would close sockets
> the parent and every sibling are still using. It is abandoned, not closed.

For that rebind to be visible, **every job body must reach the factory
through the module** — `db_session.AsyncSessionLocal(...)`, never
`from app.db.session import AsyncSessionLocal`. A name bound at import time
keeps pointing at the parent's pool.

> [!IMPORTANT]
> That fresh per-child engine used the default `QueuePool` until v0.7.2 —
> which was its own bug, of a similar "invisible in tests, real in
> production" shape. Every task body is `asyncio.run(...)`ing its own
> coroutine (see above), so each task gets a **brand new event loop**. A
> real connection pool hands a later task, in the same forked child, a
> connection that was opened on an *earlier* task's (by then closed) loop —
> and asyncpg raises `RuntimeError("... attached to a different loop")` the
> moment it's used. `worker_process_init` now builds this engine with
> `poolclass=NullPool`: every checkout opens a fresh connection and every
> checkin closes it, so a connection can never outlive the loop that
> created it. This only applies to the Celery worker's engine — the FastAPI
> web process has one long-lived event loop for its whole life and keeps a
> real pool.

## 📂 Project structure

```
app/
  audit.py      the single audit-log write path (hash chaining, verification)
  auth/         login (local/LDAP/OIDC), sessions, RBAC permissions, TOTP,
                per-IP rate limiting — see Authentication-RBAC
  core/         config (pydantic-settings), logging, encryption, CSRF,
                editable app settings (app/core/app_settings.py)
  db/           SQLAlchemy models + async session
  schemas/      Pydantic schemas for forms
  scheduling/   cron-scheduled actions: registry, cron parsing, scheduler jobs
  services/     logic shared between manual routes and the scheduler
  unifi/        Site Manager API client + the inventory sync
  releases/     release assessment: pending updates and GO/STOP verdicts,
                community.ui.com / Reddit / web sources, the AI rating —
                see UniFi-Integration
  tasks/        Celery app (beat schedule, fork-safety hook) + task bodies
  web/          FastAPI routers, Jinja2 templates, static files
alembic/        DB migrations
tests/          pytest (async, isolated from real infrastructure)
fuzz/           fuzz targets (Atheris) for untrusted input — see Development
scripts/        helper scripts (secret generation, first-admin bootstrap,
                console-only account recovery, one-command upgrade,
                backup/restore, the connector-proxy probe)
```

## 🔒 Security essentials

See [Authentication & RBAC](Authentication-RBAC) for logins, sessions,
and permissions; [UniFi Integration](UniFi-Integration) for how Site
Manager API keys are handled; [Audit Log](Audit-Log) for
integrity/retention. Every stored secret (API keys, LDAP/OIDC/SMTP
passwords, TOTP secrets) is encrypted with AES-256-GCM under
`ENCRYPTION_KEY` (`app/core/security.py`). Below is what's left:
cross-cutting hardening that isn't specific to any one feature. See
"Deliberately out of scope" at the bottom for what's missing entirely.

> [!IMPORTANT]
> The highest-value secrets this app holds are the **Site Manager API
> keys**: they read every console behind a Fabric and, once updates go
> through the connector proxy, can change real networks. They are
> validated on entry, encrypted at rest, never rendered back, never
> logged, and every Fabric change is audit-logged. The **AI assistant**
> is read-only today — see [AI Assistant](AI-Assistant) for its permission
> model and the residual prompt-injection risk.

### Version metadata: baked in at build time, not read from `.git`

Settings shows `APP_VERSION` (bumped by hand per release) and the exact
git commit the image was built from, linked to GitHub. The image never
contains `.git`, so the commit is baked in: a `GIT_COMMIT` build arg
becomes an `ENV`, set from the `GIT_COMMIT` shell variable —
`upgrade.sh` exports it right before building. Running locally without
Docker, it falls back to the local `.git` checkout.

### CSRF protection: a signed double-submit cookie, bound to the session

A `csrftoken` cookie (`SameSite=Strict`, `HttpOnly`) is set on GET
requests rendering a form, echoed back as a hidden field on POST.
Doesn't depend on login — protects the login form itself against login
CSRF (tricking a victim into authenticating as the *attacker's* account).

Since 0.4.6 the token is `<nonce>.<HMAC(SECRET_KEY, nonce + session
cookie)>` (`app/core/csrf.py`, `is_token_bound_to_request`): a POST needs
cookie and field to match **and** the signature to be valid for the
browser's current session cookie (or for "no session" on the login
pages). A cookie planted by someone who can set cookies for the domain (a
sibling subdomain) is therefore useless against another person's session.
The token rotates whenever the session does — login, logout, starting or
stopping an impersonation: the next page load mints a new one, and a form
left open from before gets one 403 and works after a reload. An unsigned
pre-0.4.6 token is treated the same way.

The middleware ensures a token exists on every request, stashed on
`request.state.csrf_token`. `get_or_create_csrf_token` checks that
first before minting a second, different token, so older routes stay
consistent with whichever the middleware chose.

A rejection (missing/mismatched) is recorded in the audit log —
`verify_csrf` calls `log_event` (`auth.csrf_rejected`, `DENIED`) before
raising the 403.

### HTTP security headers

Set unconditionally by the app itself, regardless of any reverse proxy
in front: a strict CSP (no inline scripts/styles, no external origins),
`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`,
`Referrer-Policy: no-referrer`, a restrictive `Permissions-Policy`,
`Cross-Origin-Opener-Policy: same-origin` and
`Cross-Origin-Resource-Policy: same-origin`, and `Cache-Control: no-store`
on everything outside `/static/` (unless a route set its own), so pages
with inventory or one-time secrets stay out of browser and proxy caches.
`Strict-Transport-Security` added when `APP_ENV=production`. Bundled
Caddy additionally sets its own HSTS and strips `Server` at the edge.

### Configuration is validated at startup

`Settings` refuses to construct — so the app refuses to start — if
`SECRET_KEY` or `ENCRYPTION_KEY` still look like a
`.env.example` placeholder (starts with `change-me`, or under 16
characters). Checked once, at process startup. FastAPI's built-in
`docs_url`/`redoc_url`/`openapi_url` are disabled unconditionally
(`app/main.py`) — ucc has no REST API, so there is nothing to document.

### Container hardening

The runtime image runs as a non-root user, multi-stage Dockerfile (build
tools never ship in the final image), Postgres/Redis ports not published
by default. The app's own port *is* published on every interface, not
just loopback — still plain HTTP, still meant to sit behind a
TLS-terminating proxy. Firewall it, or bind `web.ports` to `127.0.0.1:${APP_PORT}:8080`.

### Deliberately out of scope

- **Per-schedule timezones** — cron is always UTC, permanent, not a
  stopgap. `TZ` only affects log timestamps and local-time display.
- **No REST API** — everything is web-UI-only, behind a session and CSRF.
- **No direct connection to UniFi consoles** — everything goes through
  Site Manager (`api.ui.com`); ucc needs no network path to your sites.
- The **AI assistant** is web-UI-only, conversations private to their
  creator (no shared/admin view). See
  [AI Assistant → Deliberately out of scope](AI-Assistant#-deliberately-out-of-scope).
