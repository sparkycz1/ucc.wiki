# 🖥️ Host requirements

*Sizing the server ucc runs on — web/worker/beat/Postgres/Redis.*

ucc is light: it never connects to UniFi devices itself. Everything goes
through the UniFi Site Manager cloud API, a few requests per Fabric per
sync, and the work happens in Celery.

Two independent drivers:

- **Inventory size** (Fabrics × consoles × devices) → Postgres row counts
  and how long one sync takes.
- **Concurrent admin usage** → web-process request/DB-connection load —
  the Fabric page re-polls its inventory panel every 2 minutes and on
  every live-update push.

## 📊 Quick reference

| Inventory | vCPU | RAM | Postgres storage | Notes |
|---|---|---|---|---|
| Up to ~50 consoles / ~2,000 devices | 2 | 2–4 GB | < 1 GB | Defaults are fine everywhere. |
| Hundreds of consoles / 10,000+ devices | 4 | 8 GB | a few GB | Raise `DB_POOL_SIZE`/`DB_MAX_OVERFLOW` for several admins; consider a longer sync interval. |

Storage is dominated by the audit log (grows with admin activity, bounded
by its own retention setting) and notification delivery history. The
inventory tables are replaced on every sync, so they track the current
size of your UniFi estate, not its history.

## 🔁 Inventory sync cadence

Beat enqueues one `sync_fabric` task per enabled Fabric every
**Settings → Checks & retention → Inventory sync interval** (default
900 s; restart `beat` to apply). Each task makes a handful of paginated
Site Manager calls (`/v1/hosts`, `/v1/sites`, `/v1/devices`, 200 rows per
page), so one worker slot is busy for a few seconds per Fabric. With the
default `--concurrency=10` a single worker keeps up with far more Fabrics
than a typical deployment has.

Site Manager rate-limits per API key and — for the connector proxy the
update phase will use — **100 requests per minute per console**. Don't
push the sync interval below a few minutes for large Fabrics.

### Web process DB connections must cover concurrent admins

Self-polling panels mean each open tab holds a DB connection briefly
every 20-30s (not one long-lived connection per tab) — enough concurrent
admins can still exhaust the web process's pool (`DB_POOL_SIZE` +
`DB_MAX_OVERFLOW`, defaults 10 + 20). Requests visibly queuing/slowing
with nothing else wrong? Raise both, and Postgres' `max_connections`
(default 100) to comfortably exceed:

```
DB_POOL_SIZE + DB_MAX_OVERFLOW                         (web process)
+ (worker replicas × --concurrency)                    (worker's NullPool — see below)
+ a handful for `beat`/`migrate`/an interactive `psql`
```

The worker's `NullPool` (fresh connection per task, see
[Architecture](Architecture#fork-safety-the-db-engine-is-rebuilt-in-every-worker-child))
bounds its contribution by tasks running at once, not inventory size directly.

`docker-compose.yml`'s `db` service already sets `shared_buffers`/
`effective_cache_size`/`work_mem`/`maintenance_work_mem`/the two
`autovacuum_*_scale_factor`s from `.env` variables (`POSTGRES_SHARED_BUFFERS`
etc., see `.env.example`) — **active from the first start**, not opt-in:
the shipped defaults (256MB/768MB/8MB/128MB/0.05/0.02) are already tuned
for a modest host, well below
Postgres' own stock defaults (128MB/4GB/4MB/64MB/0.2/0.1, sized for either
a tiny dev instance or a dedicated DB server with GBs to spare) — chosen to
stay RAM-efficient rather than pre-allocate more than a small deployment
needs. The two `autovacuum_*_scale_factor` knobs are lower than stock so
autovacuum keeps up with frequently-purged tables like
`notification_logs`/`audit_log_entries` and the fully-replaced inventory
tables — worth doing at any size, since the daily retention purges delete a
large fraction of those tables' rows each night and dead tuples otherwise
accumulate between autovacuum runs.

Raise all of these together for a bigger host via `.env`:

```
# .env
POSTGRES_SHARED_BUFFERS=1GB
POSTGRES_EFFECTIVE_CACHE_SIZE=3GB
POSTGRES_WORK_MEM=16MB
POSTGRES_MAINTENANCE_WORK_MEM=256MB
```

(`shared_buffers` — standard Postgres guidance is roughly 25% of the
container's available RAM; adjust to match whatever you actually give the
`db` container. `max_connections` itself isn't one of the pre-wired knobs —
add it with your own `command:` override on `db`, alongside the rest, if
you need to raise it above Postgres' default 100.)

Similarly, `worker`'s `--concurrency` (default 10) is
set from `CELERY_WORKER_CONCURRENCY` in `.env` — raise it there instead of
editing `docker-compose.yml` directly.

## 🚦 Signs you're under-provisioned

- **Pages feel sluggish with nothing failing outright** — check Postgres'
  own connection count (`SELECT count(*) FROM pg_stat_activity;`) against
  its `max_connections`; raise `DB_POOL_SIZE`/`DB_MAX_OVERFLOW` and
  `max_connections` together per the formula above.
- **"Last synced" lags well behind the configured interval** — the
  worker can't keep up (or Site Manager is throttling); scale `worker`
  out, or lengthen the interval.
- **A Fabric shows "Sync failed" with HTTP 429** — Site Manager is
  rate-limiting that key; lengthen the interval.

## 🖧 Network

ucc needs outbound HTTPS to `api.ui.com` (UniFi Site Manager) from the
`worker` and `web` containers (`web` validates a key when a Fabric is
added), plus whatever AI provider and SMTP/webhook/syslog targets you
configure. No inbound connection from UniFi is ever needed.
