# 🛠️ Development


*Ruff, mypy, pytest, one alembic head — the gate that keeps main green, and CI runs the exact same one.*

## 📦 Setup

```bash
uv sync
```

Installs deps into `.venv` for the tests/linting/type-checking below.
No supported way to run the app itself outside Docker — see
[Installation](Installation) for the full stack. Iterate by
re-running `docker compose up -d --build`, or add a volume mount +
`--reload` to `web` in `docker-compose.yml` yourself for faster turnaround.

## ✅ Tests

```bash
uv run pytest
```

Tests never touch real Postgres, Redis, **or a Celery broker**:
`tests/conftest.py` sets dummy config before `app.main` imports,
overrides `get_db` with an isolated in-memory SQLite session per test,
and monkeypatches `Task.apply_async` (what `.delay()` calls) so nothing
is ever published. Independent of `docker compose` being up at all.

Two fixtures exist specifically for background work:

- **`celery_calls`** (autouse) — records every `(task_name, args, kwargs)`
  a request enqueued, also reachable as `app.state.celery_calls`. Assert on
  `celery_calls.names` to check *that* a task was enqueued, e.g.
  `assert "app.tasks.jobs.sync_fabric" in app.state.celery_calls.names`.
  Set `celery_calls.result_for["<task name>"] = {...}` to control what a
  route blocking on `AsyncResult.get()` gets back (the default is
  `{"ok": True, "output": "fake"}`).
- **`FakeRedis`** on `app.state.redis` — an `INCR`/`EXPIRE` stub for the
  login rate limiter only. Unrelated to the queue.

> [!NOTE]
> Task bodies are tested by calling the underscore-prefixed **coroutine**
> (`_sync_fabric(...)`), not the Celery task wrapper — the wrapper
> is `asyncio.run(...)`, which cannot run inside pytest-asyncio's already
> running event loop. Point `app.db.session.AsyncSessionLocal` at the test
> session factory with `monkeypatch.setattr` when doing so.

Since every route requires a session, `tests/conftest.py` offers three
client fixtures:

- **`client`** — already logged in as a user with *every* permission. What
  most tests want.
- **`anonymous_client`** — no session cookie at all; for login/logout/
  TOTP/WebAuthn/access-denied tests (see `tests/test_auth.py`,
  `tests/test_webauthn.py`).
- **`login_as(some_client, permissions={Permission.X, ...})`** — creates a
  role+user with exactly those permissions and points `some_client`'s
  session cookie at them; for RBAC boundary tests (see
  `tests/test_rbac.py`).

`tests/conftest.py` also exposes `create_local_user(db_session_factory,
username=..., password=...)` for tests that need to exercise the actual
`/login` form with a real, known password, rather than skip straight to an
injected session.

## 🎲 Fuzzing

Untrusted input — Site Manager replies, redirect targets (`next=`), emails,
pasted YAML, cron expressions, the scheduling target value, the Fabric
form, and the release-assessment readers (community.ui.com, Reddit and web
search replies, the AI model's answer, version strings and titles) — has a
fuzz target in
[`fuzz/targets.py`](https://github.com/sparkycz1/ucc/blob/main/fuzz/targets.py).
Each feeds raw bytes to one parser or guard and checks its contract: a
parser never raises on input shaped like what it expects, a guard refuses
with its documented error only, and whatever a security guard lets through
has the promised property (e.g. `safe_local_path` only ever returns a
same-site path).

- `tests/test_fuzz_targets.py` runs every target over a seed corpus plus a
  few hundred deterministic random inputs on every `pytest` run; an input
  that once crashed a target goes into its `_SEEDS`.
- [`fuzz.yml`](https://github.com/sparkycz1/ucc/blob/main/.github/workflows/fuzz.yml)
  runs them coverage-guided with Atheris: 30 s each on a PR, 20 min each
  weekly. Atheris is Linux-only and has no Python 3.15 wheel yet, so it
  runs on 3.14:

  ```bash
  UV_PROJECT_ENVIRONMENT=.venv-fuzz UV_PYTHON=3.14 uv sync --group fuzz
  UV_PROJECT_ENVIRONMENT=.venv-fuzz UV_PYTHON=3.14 uv run python -m fuzz.run redirect -max_total_time=60
  ```
- A new target: add the function to `TARGETS` **and** to the weekly matrix
  in `fuzz.yml` (a test checks they match).

## 🧹 Linting and type checking

```bash
uv run ruff check .
uv run ruff format --check .   # if/when formatting is enforced
uv run mypy app alembic tests
```

`mypy` runs in `strict` mode for `app/` and `alembic/`; `tests/` has a
relaxed override (see `pyproject.toml`).

**CI runs this same gate** on every push/PR
(`.github/workflows/ci.yml`) — ruff, mypy, the full test suite, and the
single-alembic-head check, plus a separate `pip-audit` pass over exactly
what `uv.lock` would install. [Dependabot](https://github.com/sparkycz1/ucc/blob/main/.github/dependabot.yml)
watches for newer fixed versions of Python, Docker, and GitHub Actions
dependencies on top of that. Nothing here needs a real Postgres/Redis —
see `tests/conftest.py`.

## 🗄️ Database migrations

Models live in `app/db/models/`. After changing one:

```bash
uv run alembic revision --autogenerate -m "describe the change"
```

Then **read the generated migration** — a good first draft, not a
guarantee (check-constraint changes, Postgres column-type changes can
come out wrong). Apply it locally:

```bash
uv run alembic upgrade head
```

To roll back one revision:

```bash
uv run alembic downgrade -1
```

Every new model module needs to be imported somewhere that always runs
before Alembic looks at metadata — see the imports in `alembic/env.py`
and `app/db/models/__init__.py`.

## 🧩 Adding a new page / router

1. Add a route module under `app/web/routes/`.
2. Decide which `Permission` it needs (see "Adding a new permission"
   below) and gate it — usually at the router level:
   `APIRouter(prefix=..., dependencies=[Depends(require_permission(Permission.X))])`,
   with a stricter one added per-route for state-changing endpoints where
   that differs from the view-level gate (see `app/web/routes/fabrics.py`
   for the `_manage` pattern). Every route not on
   `app.auth.middleware`'s public allowlist already requires *some* valid
   session — this is about which *permission*, on top of that.
3. Register its router in `app/main.py` (`app.include_router(...)`).
4. Add templates under `app/web/templates/`, extending `base.html`. Wrap
   every `<table class="data-table">` in `<div class="table-scroll">` (a
   wide table then scrolls on its own instead of the whole page); give a
   free-text column `class="text-cell"`; fold a long machine-written text
   (an error) with the `long_text` macro from `partials/_release.html`.
   `tests/test_policy_and_fallback.py::test_wide_tables_scroll_in_their_own_container`
   checks the wrapper on the busiest pages.
5. If it needs a nav entry, add it to the `<nav>` block in
   `app/web/templates/base.html`, gated the same way the existing ones are:
   `{% if current_user.has_permission('x.y') %}`.
6. Any state-changing (POST/PUT/DELETE) endpoint needs
   `dependencies=[Depends(verify_csrf)]`. A page rendering a form can just
   use `request.state.csrf_token` (set for every request by
   `app.auth.middleware`) rather than calling `get_or_create_csrf_token()`
   itself — that function still exists, is still used by form routes that
   re-render after an error (see `app/web/routes/fabrics.py`), and stays
   consistent with the middleware if you use it.
7. If it mutates something (or refuses to because a safeguard tripped),
   call `app.audit.log_event(...)` right after — see "Recording a new
   action in the audit log" below. Every existing mutating route does this.

## 🔐 Adding a new permission

1. Add a member to the `Permission` enum in `app/db/models/role.py`,
   `lowercase.dot.separated` (mirroring the resource it gates, same
   convention as audit action codes).
2. If it's a `MANAGE` permission with a matching `VIEW` one, add the pair to
   `_MANAGE_IMPLIES_VIEW` in `app/db/models/user.py` — otherwise a role
   granted MANAGE but not the matching VIEW 403s on the page listing the
   very thing it can manage.
3. Add a migration: the `permission` Postgres enum type needs the new value
   (`ALTER TYPE permission ADD VALUE ...` — Postgres requires this can't run
   inside the same transaction as other DDL, so give it its own
   `op.execute(...)` in the migration; see any migration touching
   `role_permissions` for the existing enum's shape). Existing roles don't
   get the new permission automatically — an admin grants it explicitly on
   the **Roles** page, same as any other permission.
4. Gate the route(s) it protects with
   `Depends(require_permission(Permission.YOUR_NEW_ONE))` — see "Adding a
   new page / router" above.

## 🧵 Adding a new action against Fabrics/sites

If a feature does something to a Fabric or site (inventory sync today;
firmware/app updates next), keep the "do this" part out of the route so a
human clicking a button *and* a cron schedule trigger the exact same code
path:

1. Put the work in a Celery task (`app/tasks/jobs.py`) and anything that
   talks to UniFi in `app/unifi/` — `SiteManagerClient` is the only place
   that calls `api.ui.com` (including the connector proxy, via
   `SiteManagerClient.connector()`).
2. Call it from the route (`app/web/routes/fabrics.py`) with
   `.delay(...)`, after the usual permission + `can_see_fabric_id` checks.
3. To make it **schedulable** too, write an `ActionRunFunc` taking a
   `ResolvedTarget` (see `app/scheduling/actions.py` and
   `app/scheduling/targets.py`) and register a `ScheduledActionSpec` in
   `app/scheduling/builtin_actions.py`. That's the entire integration
   surface — the "New scheduled task" form, its validation, and the
   scheduler tick all read from that registry. Mark it `destructive=True`
   if it has no undo, and set `extra_permission` (e.g. `update.run`) if
   creating such a task should need more than `scheduling.manage`.
4. Tests never touch the network: drive `SiteManagerClient` with an
   `httpx2.MockTransport` (see `tests/test_unifi_sync.py`), and use the
   `accept_any_api_key` fixture + `create_fabric_via_web` helper from
   `tests/conftest.py` to add a Fabric through the real form.

## ⏱️ Adding a new background task

1. Write the real work as `async def _my_task(...)` in `app/tasks/jobs.py`,
   opening sessions as **`db_session.AsyncSessionLocal()`** — always through
   the module, never a `from app.db.session import AsyncSessionLocal`
   binding. See
   [Architecture](Architecture#fork-safety-the-db-engine-is-rebuilt-in-every-worker-child)
   for why that convention is not optional.
2. Add the one-line sync wrapper with an **explicit, stable name**:

   ```python
   @celery_app.task(name="app.tasks.jobs.my_task")
   def my_task(arg: str) -> dict[str, Any]:
       return asyncio.run(_my_task(arg))
   ```

   Give it its own `time_limit=` if it can legitimately outlive the
   60-second `task_time_limit` default.
3. Enqueue it with `my_task.delay(...)`. If a route must **wait** for the
   result, use
   `await asyncio.to_thread(async_result.get, timeout=...)` and catch
   `celery.exceptions.TimeoutError`, **not** the builtin.
4. If it should run periodically, add a `beat_schedule` entry in
   `app/tasks/celery_app.py`. Do **not** make the task re-enqueue itself —
   Beat owns cadence.
5. If you put it in a **new module** rather than `app/tasks/jobs.py` (as
   `app/tasks/ai_jobs.py` does), add that module to `celery_app`'s
   `include=[...]` list — that list is explicit rather than
   `autodiscover_tasks()`, so a module missing from it never registers its
   tasks and `.delay()` fails at runtime.

## 📝 Recording a new action in the audit log

`app.audit.log_event(db, request=request, action="...", summary="...", ...)`
is the only way `AuditLogEntry` rows get created — see `app/audit.py`'s
module docstring for the full parameter list (`outcome`, `target_type`/
`target_id`/`target_label`, `details`). Conventions to follow:

- Call it **after** your own `await db.commit()` — never before — so a
  logging failure (caught and swallowed inside `log_event`) can never roll
  back the action it's describing.
- For an endpoint that can be denied by a safeguard (a rejected API key,
  a duplicate name, invalid input), log that case too, with
  `outcome=AuditOutcome.DENIED` or `AuditOutcome.FAILURE` — see
  `create_fabric` in `app/web/routes/fabrics.py` for an example with both
  a failed and a successful path.
- Action codes are `lowercase.dot.separated`, mirroring the resource and
  what happened to it (`fabric.create`, `scheduled_task.create`) —
  keep new ones consistent with what's already there so `/audit`'s search
  box stays useful.
- A background job with no `Request` (like a scheduled task firing on its
  own) passes `ip_address=None` implicitly and sets `actor=` to a fixed
  label instead — see `app/scheduling/jobs.py`'s `_SCHEDULER_ACTOR`.
- Routine, unattended sweeps (the per-minute reachability check, the
  facts/update-check Beat sweeps) are **not** logged — only a human- or
  schedule-triggered action, and the safeguard that blocked one. Don't add
  audit calls inside `app/tasks/jobs.py`'s periodic sweep functions
  themselves.

## 🌐 Adding or extending a UI language

See [Architecture](Authentication-RBAC#per-user-ui-language-i18n) for the full
design. Two separate things:

**Adding a new language** — no code change:

1. Copy `app/i18n/locales/en.json` to `app/i18n/locales/<code>.json`
   (`<code>` is a short locale code, e.g. `de`, `fr`, `pt-br`).
2. Set `meta.code` to that same code and `meta.label` to the language's
   own native name (`"Deutsch"`, not `"German"`) — shown as-is in the
   picker.
3. Translate as many `strings` values as you can; an untranslated key
   falls back to English automatically, so a partial file is still useful.
4. Restart the app (`docker compose restart web worker beat`, or a normal
   redeploy) — locale files are parsed once per process at first use.

**Translating an existing string, or adding a new translatable one:**

1. Wrap it in the template with the Jinja global:
   `{{ t(request, "area.key") }}` (`request` is always in scope in a
   Jinja2Templates render). For a string with a variable part, use a
   `{placeholder}` and pass it as a kwarg:
   `{{ t(request, "area.greeting", name=user.display_name) }}` against a
   string like `"Hello, {name}!"`.
2. Add `"area.key": "..."` to `app/i18n/locales/en.json` — this is the
   fallback every other locale reads through, so it must exist there.
3. Add the same key, translated, to every other locale file you can — or
   leave it out of the ones you can't; see the fallback behavior above.
4. Keep the `area.` prefix consistent with what's already there (`nav.*`,
   `account.*`, `common.*` for a string reused across areas) so a
   translator working from `en.json` alone can tell what a key is for.

## 📐 Project conventions

- All code, comments, docstrings, commit messages, and documentation are
  in English.
- Prefer editing an existing pattern over inventing a new one — e.g. new
  CRUD routers should look like `app/web/routes/fabrics.py`, new
  SQLAlchemy models should look like `app/db/models/fabric.py`.
- Keep `pyproject.toml`'s dependency lower bounds close to what's
  actually installed (`uv.lock` pins the exact versions) — see
  [Architecture](Architecture#dependency-version-notes).
- Bump `APP_VERSION` in `app/core/version.py` **and** `version` in
  `pyproject.toml` together on every round of changes: patch for small
  fixes, minor for a feature or infrastructure change.
- New CSS must use the existing `--color-*` variables (`app/web/static/css/style.css`),
  never a hardcoded color — the light theme (`:root[data-theme="light"]`)
  overrides only those variables, so a hardcoded color renders identically,
  and wrongly, in both themes.

> [!TIP]
> **Anything CSP-adjacent must be verified in a real browser, not just by
> reading the code.** Vendored JS/CSS, a new inline `style=`/`<script>`, a
> third-party bundle's boot sequence — CSP violations are silent at the
> Python layer (routes return 200, tests pass), only showing up as a
> blank widget + console error in an actual browser. Two real examples
> from debcontrol: an inline `style=` on a container got silently
> dropped, collapsing it to zero height; and htmx injects its own
> indicator `<style>` unless `htmx-config` sets
> `includeIndicatorStyles: false` (done in `base.html`).
