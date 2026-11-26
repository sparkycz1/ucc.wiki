# 📡 UniFi Integration

How ucc talks to UniFi, what it stores, and how it rates every pending
update GO or STOP.

## Fabrics

A **Fabric** is one UniFi Site Manager API key (create one at
unifi.ui.com → API) and everything that key can see. It is ucc's unit of
ownership:

- per-account scope is granted per Fabric (`app.services.access_scope`,
  `app.db.models.user_fabric_access`) — an account with no Fabric rows
  sees every Fabric, one with rows sees only those, and an out-of-scope
  Fabric is a 404, never a 403;
- a scheduled task targets a site, a Fabric, or all Fabrics
  (`app.scheduling.targets`);
- a notification rule can be limited to Fabrics.

The key is validated against Site Manager (`GET /v1/hosts`) when a Fabric is
added and whenever it is replaced, stored only via `encrypt_secret`
(`Fabric.api_key_encrypted`), never rendered back into a page and never
written to the audit log. Leaving the key field blank on edit keeps the
stored one.

| Permission | Allows |
|---|---|
| `fabric.view` | List and open Fabrics (within the account's Fabric scope), request an immediate sync |
| `fabric.manage` | Add, edit (incl. replacing the key), disable, delete Fabrics |
| `release.manage` | Refresh the Releases catalogue now, ask for a re-assessment, set or clear a manual risk level, create a "Re-assess releases" scheduled task |
| `update.override` | Allow a release whatever its risk level (every pending update to it becomes GO), or withdraw that |
| `update.run` | *Reserved* — ucc can't run updates (see [the connector proxy](#the-connector-proxy)) |

The acceptable risk level is edited with `settings.manage` (global, Settings →
Releases) or `fabric.manage` (per Fabric, its edit page).

## Inventory sync

`app.tasks.jobs.sync_fabric` mirrors one Fabric from Site Manager:

| Site Manager endpoint | Stored as |
|---|---|
| `GET /v1/hosts` | `Console` (UniFi OS version + update available, the console's own firmware, UniFi's auto-update schedule) and its `ConsoleApp` rows — **installed** applications only (Network, Protect, … with versions; Site Manager also lists not-installed ones, which are skipped) |
| `GET /v1/sites` | `Site` (Site Manager id, legacy short name such as `default`, display name) |
| `GET /v1/devices` | `Device` (MAC, model, firmware version, update available, Site Manager's `firmwareStatus`, online) |

Models are stored twice: `model` is Site Manager's `shortname` code
(`UDRULT`, `USPM48P`), which releases are keyed on, and `model_name` is the
name people know (`UCG-Ultra`, `USW-Pro-Max-48-PoE` — Site Manager's
device `model` with spaces turned into dashes). A console takes the name of
its own entry in the device list, else its long `hardware.name` ("UniFi
Dream Machine Pro"). Pages and the assistant show the name, with the code
as a tooltip; the assistant also resolves a name back to its code
(0.2.3+; rows synced before show the code until the next sync).

A console's own entry in Site Manager's device list (an ENVR or UCG lists
itself among its devices) is never a firmware update of its own — its
"firmware" is the console's UniFi OS, already that row (0.4.1+; before, it
showed up twice on the Assessments page).

Every sync is a full replace: rows the API returns are upserted, rows it
no longer returns are deleted. The only things under a Fabric edited by
hand are a console's or device's own [settings](#settings-per-fabric-console-and-device-040);
an upsert keeps them, a device that disappears from Site Manager loses them.

**How often (0.4.0+).** Beat ticks `sync_all_fabrics` every minute; it
enqueues each enabled Fabric whose interval has passed since it was last
enqueued (`Fabric.last_sync_attempt_at`): the Fabric's own
`inventory_sync_interval_seconds` (its edit page, 60–86 400 s) or the global
one (Settings → Checks & retention, default 900 s). Both are read on every
tick — a change applies within a minute, no Beat restart (before 0.4.0 the
global interval was read once at Beat start). Per device it isn't
settable: one Site Manager call returns the whole Fabric. `/v1/devices` groups devices by console, not site, so a device's
site is filled in only when the console has exactly one site.

Celery Beat runs `sync_all_fabrics` every minute; it enqueues one
`sync_fabric` per enabled Fabric that is due (above). The Fabric page's **Sync now** button and the `sync_inventory`
scheduled action do the same on demand. A finished sync rings the live-update
doorbell (`ucc:live:fabric:<id>`), and the Fabric page re-fetches its
inventory panel.

Failures (revoked key, network error) are stored on the Fabric
(`last_sync_error`) and shown on the list and detail pages. Only the
transition from healthy to failing is audit-logged (`fabric.sync`), so a
revoked key doesn't write one audit entry per sweep forever.

An offline device can report `firmwareStatus: updateAvailable` with no
version at all; ucc still counts and shows it as "update available" (and
can't rate it — there's no version to rate).

A successful sync enqueues `app.tasks.release_jobs.discover_releases` for
the Fabric — see [Release assessment](#release-assessment-and-gostop).

### UniFi's own automatic updates

Every console reports UniFi's own auto-update schedule
(`reportedState.autoUpdate`, e.g. weekly, day 0, 00:00) and whether it also
updates applications. **Those updates run on UniFi's side and bypass ucc's
AI gate.** ucc can't switch them off — UniFi OS endpoints answer 403
through the connector proxy — so the Fabric page shows a warning on every
console that has one, and the Dashboard counts them. Turn it off in UniFi
(the console's settings, or Site Manager's Update Manager) for every
console ucc should decide for.

Parsing is deliberately tolerant (`app/unifi/client.py`): Ubiquiti's own
spec says payload shapes vary by UniFi Network version, so unknown fields
are ignored and missing ones become `NULL`.

## The connector proxy

Site Manager API keys are documented as **read-only**. Updates therefore
can't go through the documented API. The candidate path is the **cloud
connector proxy**, `https://api.ui.com/v1/connector/consoles/{hostId}/…`,
which forwards a request to the console's own local API (console firmware
≥ 5.0.3, 100 requests/min per console, 25 s per request, 10 MB response
limit). What it allows is not documented by Ubiquiti; a probe against a real
account (21 consoles, UniFi OS 6.0, Network 11.0) found:

| Through the connector | Result |
|---|---|
| Network Integration API (`/proxy/network/integration/v1/…`, with or without the `proxy/` prefix) | ✅ reads work |
| Legacy Network API (`/proxy/network/api/s/<site>/stat/device`, `stat/sysinfo`, `self/sites`) | ✅ reads work |
| UniFi OS (`/api/firmware/update`, `/api/system`, `/api/controllers`) | ❌ **403** — no UniFi OS or application updates through ucc |
| Protect Integration API (`/proxy/protect/integration/v1/…`) | ❌ **403** ("user is not the owner of this host") |
| Device firmware upgrade (legacy `cmd/devmgr` `upgrade`) | ⏳ not tested (Network devices only, unofficial) |

Site Manager's own documentation has no endpoint that starts an update.
So ucc **recommends** (GO/STOP) and never updates anything; updates are run
in UniFi.

`scripts/probe_connector.py` answers this against a real key. It is
stdlib-only and read-only by default; the only write it can do is one
device upgrade, and only with both `--upgrade-device <mac>` and
`--yes-really-upgrade`. Full responses go to `probe_output/`. That output
contains inventory — don't commit or share it.

```bash
UNIFI_API_KEY=... python3 scripts/probe_connector.py
UNIFI_API_KEY=... python3 scripts/probe_connector.py --host <hostId>
UNIFI_API_KEY=... python3 scripts/probe_connector.py --host <hostId> \
    --upgrade-device <mac> --site default --yes-really-upgrade
```

`SiteManagerClient.connector()` is the client-side hook for whatever the
probe shows works.

## Release assessment and GO/STOP

`app/releases/`, `app/tasks/release_jobs.py`, `app/web/routes/releases.py`.

### What is a pending update

`app.releases.verdicts.update_targets` lists, for every synced console and
device, what it could move to:

| Kind | Product (identifies the release) | Target version |
|---|---|---|
| UniFi OS (`os`) | the console model (`UNVR`, `UDM-Pro`, `UDRULT`, …) — UniFi OS ships per family | `firmwareUpdate.latestAvailableVersion` |
| Application (`app`) | Site Manager's key (`network`, `protect`, `innerspace`, …) | the controller's `updateAvailable` |
| Firmware (`firmware`) | the device model (`G5 Flex`, `US48PRO`, …) | the device's `updateAvailable` |

When Site Manager offers nothing, the **newest public release on the same
line** on community.ui.com is used instead (shown as "newest public"):
UniFi rolls releases out gradually, so a console can report "up to date"
for days after a release is out. That lookup is cached in `LatestRelease`
(per kind, product and *installed* version) for 6 hours, at most 40 per
discovery run. For firmware the line is the exact title of the community
post for the installed version (switches and APs have several firmware
lines), and without that post no guess is made.

Versions are compared in their three-part form
(`app.releases.versions.normalize_version`): a camera's
`UVC.SAV530q.v5.5.45.67.0dda191…` is `5.5.45`, a switch's `7.6.11.17272`
is `7.6.11`.

Every installed and target version on the Fabric page links to
`/releases/notes`, which redirects to the community.ui.com post (a stored
match, else a live search, else community.ui.com's own release search).
It only ever redirects to `https://community.ui.com/`.

### Discovery and assessment

1. After each successful sync, `discover_releases(fabric_id)` refreshes the
   `LatestRelease` cache, creates a `Release` row (kind, product, version)
   for every pending update that has none, and — when a model is configured
   — enqueues one `assess_release` per release never rated, except updates
   to a stage [hidden](#hidden-release-stages) for their console or device.
   `Release.assessment_queued_at` keeps several Fabrics that discover the
   same release at once from rating it several times (and an assessment
   that keeps failing to one retry an hour).
2. `assess_release(release_id)` first takes one of the **assessment slots**
   (Settings → AI → "Release assessments at once", 1–10, default 2;
   0.4.1+): a Redis sorted set shared by every worker (`app.ai.slots`),
   each slot expiring with the task's time limit so a killed worker can't
   leak one. With none free the task re-enqueues itself 30–60 s later
   instead of waiting, so "Assess all" or a big first sync can't flood a
   local model into timeouts, nor tie up the workers the syncs need.
   Redis unreachable = no limit. A starting worker frees every slot
   (0.4.3+: the slots a stopped worker left — a restart, an upgrade —
   used to block all assessments until they expired), and the Status page
   shows how many are in use, next to the assessments that really wait
   ("queued"), those whose last attempt failed and are retried an hour
   later at the next sync, and those in a hidden stage — not rated on
   purpose (0.4.4+). Then it gathers evidence
   (`app.releases.service.gather_evidence`), each source optional except
   the first and each failure noted, never fatal:
   - **community.ui.com** — anonymous, through the GraphQL endpoint the
     site itself uses (`https://community.svc.ui.com/`; undocumented, so
     read defensively): the release post (notes, important notes, known
     issues, bug fixes), its 40 highest-scored comments, and forum
     questions mentioning the version;
   - **Reddit** — r/Ubiquiti and r/UNIFI posts mentioning the version and
     the top comments of the busiest ones. Reddit refuses anonymous API
     calls, so this needs a free "script" app's client id and secret
     (reddit.com/prefs/apps; application-only OAuth, no account access);
   - **web search** — SearXNG (self-hosted, JSON output enabled) or the
     Brave Search API; titles and snippets only, community.ui.com and
     reddit.com results dropped.
   Once the evidence names the release's stage, a stage hidden everywhere
   the release applies (and not in the catalogue) stops here — no model
   call (`app.releases.service.stage_wanted`). A person's
   **Re-assess** / **Assess all** always rates.
3. One chat turn to the **primary model** (Settings → AI, 0.4.0+; Settings →
   Assessments before), through the same provider layer as the
   [AI assistant](AI-Assistant) (Anthropic, OpenAI, OpenAI-compatible,
   OpenRouter, Gemini), with no tools. When that call fails — a provider
   error, the provider's own timeout (Settings → AI, 5–300 s, default 90),
   or an answer that isn't the JSON below — the **fallback model** is tried
   with the same prompt (`app.ai.fallback.model_chain`). The
   prompt is bounded (60 000 characters, highest-scored reports first)
   and the answer must be one JSON object: `risk_level` 1–5, a `reason`
   of a few words ("STP broken, cameras flicker" — shown in lists), a
   summary, up to 8 issues, each with how many independent `reports` the
   model counted (shown as "reported 5×" on the release page). The model writes them in the instance's
   `DEFAULT_LANGUAGE` (English or Czech). Ratings made before 0.2.1 have
   no reason; their first issue titles are shown instead until re-rated. Usage counts toward the AI token limits (checked
   before the call), and is recorded with no user, purpose `assessment`,
   the release, the call's duration and whether the fallback made it —
   an unusable answer's tokens too.
4. The rating, summary, issues, the source links, the model, and the
   assessment's tokens and duration are stored on the `Release`, and the
   assessment is audit-logged (`release.assess`, actor "release assessment
   (automatic)": model, fallback or not, what failed first, tokens in/out,
   duration — success or failure; 0.4.0+). `release.assessed` fires; for every Fabric with a
   pending update to it whose verdict *turns* STOP, `update.blocked` fires.
   The Fabric page and Releases page refresh live (`live-updates`).

| Level | Meaning |
|---|---|
| 1 | stable — no meaningful problem reports |
| 2 | minor — isolated, setup-specific reports; fine for most sites |
| 3 | caution — real problems for some setups; test on one site first |
| 4 | high — widespread serious problems; avoid unless it fixes what you need |
| 5 | broken — bricked devices, data loss, pulled release |

The prompt asks the model to weigh each problem by its support, not by the
number of complaints: independent reports (different people, setups,
threads, sources — the same person posting twice, or one thread quoted on
Reddit and the web, is one report); a single report is an anecdote that
alone doesn't lift the rating above 2 unless it's a detailed brick or data
loss; several people, upvotes, staff acknowledgement and the same problem
in several sources weigh most; reports about another version, an obvious
misconfiguration or already fixed are discounted (0.2.3+).

A release only days old with little feedback, or an EA/RC release, is at
least 2. Ratings made early rest on little feedback, so Beat's daily
`reassess_releases` (05:10 UTC) re-rates every release that still has a
pending update, was rated over a day ago and is under 30 days old — except
those a person rated or allowed. The **Re-assess releases** scheduled
action (needs `release.manage`) does the same for a site, a Fabric or all
Fabrics on any cron.

Forum posts are untrusted text: the system prompt says to treat them as
data, the model has no tools, and its only output is validated JSON that
is rendered escaped. A post can at worst skew one rating — which is why a
person can always override it.

### Risk in context: judged by what each console actually has (0.3.0+)

The model rates a release once, for everyone, but it also tags every
issue with its own `severity` (1–5) and what it `affects` — device
categories (`gateway`, `switch`, `access_point`, `camera`, `doorbell`,
`chime`, `nvr`, `viewport`, `sensor`, `door_access`, `phone`,
`wireless_bridge`, `lte`, `power`) or exact model names; an empty list
means everyone — and gives `base_risk_level`, the rating for a setup none
of the tagged issues hit.

`app.releases.context.contextual_risk` then judges each target
deterministically, with no further model call:

- a firmware update is matched against the device itself; a UniFi OS or
  application update against the console and every device adopted on it
  (`device_category` reads Site Manager's model code, display name and
  product line: "G4 Doorbell Pro" → doorbell, `USPM48P` → switch, …);
- level here = the highest of `base_risk_level` and the severities of the
  issues that apply, never above the general level;
- a manual level always wins; ratings from before 0.3.0 (no tags) are the
  same everywhere until re-assessed.

So Protect 5.2 whose only real problem is rebooting doorbells is a 4 in
general but a 2 on an NVR without doorbells — GO there, STOP on the NVR
that has one. The problems that don't apply are still shown ("1 problem
doesn't apply here", with the general level struck through and the
titles in the tooltip), on the Fabric page, the release's page and to the
AI assistant, so nobody is surprised by them later.

### What runs now, and UniFi's own auto-update

- **Installed versions are rated too.** Discovery creates a `Release` for
  every version that runs (`installed_targets`), not just for pending
  updates, and the daily re-assessment keeps them fresh. When a running
  version's level (in context) goes above the acceptable level, the
  Fabric page marks it **running version at risk** next to the version,
  the release's page lists it under **Running it now**, and
  `release.installed_at_risk` fires once per Fabric on the transition.
  A console's own entry in Site Manager's device list is skipped — its
  "firmware" is its UniFi OS.
- **Auto-update check.** A console with UniFi's own auto-update on gets
  any UniFi OS update (and application updates with "include
  applications") on UniFi's schedule, outside ucc. When such an update is
  STOP, the console's panel shows a red warning naming the version, its
  rating and why, and `update.auto_update_risk` fires on the transition —
  ucc can't stop it; a person has to turn the auto-update off in UniFi or
  accept the risk. Device firmware isn't covered by it.

### Rating history and shared ratings

Every AI (re-)assessment and every human decision appends a
`ReleaseRating` row (level, the general level after it, the reason or
note, the model or the person); the release's page shows the last 30. A
re-assessment that changes the level fires `release.risk_changed` with
`{previous_risk_level}`.

Firmware and UniFi OS are posted per line ("UniFi Switch" covers every
switch on 7.x), but releases are keyed per model so each device's
verdict finds its own. Models on one community post share one
assessment: claims and the daily sweep take one row per post, and the
rating is copied to the others (`share_rating`); manual decisions stay per
model.

### The verdict

`app.releases.verdicts.verdict_for`:

- **GO** — the release was allowed by hand (`update.override`), or its risk
  level for that console/device (a manual one if set, else the AI's in
  context, above) is ≤ the acceptable level;
- **STOP** — above it;
- **not rated yet** — no rating (queued, failed, or no model configured);
- no verdict — Site Manager says there's an update but not to which
  version, or the device has no model.

The acceptable level is the one in effect for that console or device
([below](#settings-per-fabric-console-and-device-040)): its own, else the
Fabric's, else `AppSettings.max_acceptable_risk_level` (default 2). Every
manual decision — a manual level, clearing it, allowing a release,
withdrawing that, asking for a re-assessment of one release or of all
(`release.assess.request_all`) — is audit-logged (`release.risk.set`,
`release.risk.clear`, `release.allow`, `release.allow.revoke`,
`release.assess.request`); the unattended discovery is not, each
assessment that calls the AI is (`release.assess`, above).

### Settings per Fabric, console and device (0.4.0+)

Two settings resolve per console or device, each on its own
(`app.releases.policy`): **its own → its Fabric's → the global one**
(Settings → Assessments). `None` at a level means "inherit".

| Setting | Global | Fabric (edit page) | Console / device (**settings** link on the Fabric page) |
|---|---|---|---|
| Acceptable risk level | ✓ | ✓ | ✓ |
| Hidden release stages | ✓ | ✓ | ✓ |
| Inventory sync interval | ✓ | ✓ | — (one call per Fabric) |
| Catalogue refresh interval | ✓ | — | — (one catalogue) |
| AI models, timeouts | ✓ (Settings → AI) | — | — |

A **console's** settings cover what runs on it — its UniFi OS and its
applications — not the devices adopted on it: a device inherits from the
Fabric directly. The Fabric page shows the level and hidden stages in
effect, and an "own: N/5 −RC" badge on every console or device with its
own. Editing them needs `fabric.manage` and is audit-logged
(`console.settings.update`, `device.settings.update`, `fabric.update`).

#### Hidden release stages

community.ui.com's own stages (its `ReleaseStage` enum and the names its
site shows):

| Stage | Meaning |
|---|---|
| **GA** | General Availability — the stable release for everyone |
| **RC** | Release Candidate — nearly final, published for wider testing |
| **T** | Testing — an early build (often the first firmware of new hardware) |
| **U** | Unstable — known unstable, or recalled |

A release in a stage hidden for a console or device is not offered as an
update there (no verdict, no notification), not counted on the
Assessments page, and not rated unless something still shows it. Globally
hidden stages also leave the Releases catalogue and the "all" Assessments
list. What already runs is never hidden. A release whose stage isn't known
yet (only Site Manager knows of it) is shown until its assessment reads
the stage. Every stage badge explains itself on hover. Default: nothing
hidden (the behaviour before 0.4.0).

### The Releases catalogue

`/releases` lists every UniFi application in
`app.releases.products.APP_TITLES` (Network, Protect, Access, Talk,
Connect, InnerSpace, Drive — Identity Enterprise has no release posts)
with its newest three versions on community.ui.com, any stage. Beat's
`refresh_release_catalog` (every `AppSettings.release_catalog_interval_hours`,
default 24, Settings → Checks & retention; once right after Beat starts,
through the `beat_init` signal — a `timedelta` entry alone would first fire
a whole interval later; and on the page's **Refresh now** button, which
needs `release.manage` and is audit-logged as `release.catalog.refresh` —
since 0.4.5 the button also rates at once every catalogue version not
rated yet, including ones that failed within the last hour, instead of
waiting for their retry)
reads one release search per application, upserts the posts as `Release`
rows (kind `app`) and queues each never-rated one for assessment, so the
catalogue is rated whether or not anything synced runs it; the daily
re-assessment includes it. Each row shows the stage, the publish date, the
rating with its reason, the source links (the first four, "+N" for the
rest), how many consoles in the viewer's Fabrics run that version, and a
**More info** button to the release's own page (0.3.1+). Globally hidden
stages are left out (0.4.0+). Since 0.4.1 the refresh skips them *before*
taking the newest three, so every line still shows three versions (hide RC
and Network shows its three newest GA releases, not one), and changing the
hidden stages on Settings → Assessments queues a refresh right away. What
gets rated is exactly what the page lists (0.4.5+: before, a hidden RC
could still take the third place when choosing what to rate, so the third
GA version shown was never rated).
Several sources of one kind are shown as "community.ui.com 2 3".

Since 0.3.0 it also lists the **UniFi OS and device firmware lines** of
the hardware in the viewer's Fabrics ("UniFi OS - Cloud Gateways",
"UniFi Switch", …), with the models on each and the newest three versions.
The line of an installed model is the title of its installed version's
post, which every sync already looks up (`LatestRelease`), so finding the
lines costs community.ui.com nothing extra; the refresh then reads one
search per line and upserts a row per model and version.

`/assessments` is the list that was `/releases` before 0.2.2: every
release with a pending update in the viewer's Fabrics, each with the same
**More info** button to the release's own page (0.3.2+) and, since 0.4.0,
every console and device waiting for it with its verdict (the first eight;
"and N more" leads to the release's page). **Assess all** (`release.manage`)
re-rates now every release listed — one assessment per community post,
each costing tokens — audit-logged as `release.assess.request_all`.

### Settings → Assessments

| Setting | Default | |
|---|---|---|
| Acceptable risk level | 2 | Above it, STOP. Overridable per Fabric, console and device (above). |
| Hidden release stages | none | GA / RC / T / U (above). Overridable per Fabric, console and device. |
| AI model | off | Moved to Settings → AI in 0.4.0 (primary and fallback model). Off = releases are listed but not rated. |
| Reddit app client id / secret | empty | Empty = Reddit is skipped. The secret is encrypted and write-only. |
| Web search | off | SearXNG (its URL) or Brave Search (an API key, encrypted, write-only). |
