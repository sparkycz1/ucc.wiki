# 🔔 Notifications


*Rule-based alerts (email or webhook): which events to fire on, who to
notify, which Fabrics to limit a rule to, and the templates/delivery
history behind it. Split out of [Architecture](Architecture) so this
one topic is easier to search — start there for the rest (auth/RBAC,
the UniFi integration, audit log, HTTP hardening).*

## What this is

`/notifications` (`app/web/routes/notifications.py`) lets an admin define
**rules**: "when event X happens, email these people, but only if it's
about one of these Fabrics." A rule needs no code change — everything
here is data an admin manages from the UI. Gated by two permissions,
`notification.view` and `notification.manage`, deliberately separate from
`settings.manage` and `user.manage` — "who gets emailed about what" is a
narrower trust level than either of those.

Two sub-pages, one router:

- **`/notifications`** — the rules list, create/edit/delete a rule.
- **`/notifications/templates`** — one editable subject/body pair per
  event type (see "Templates" below).

Web-UI-only, like the rest of ucc (there is no REST API).

## Rules: event, recipients, scope

A `NotificationRule` (`app.db.models.notification_rule`) has:

| Field | Meaning |
|---|---|
| `name` / `description` | Admin-facing label, unique name. |
| `enabled` | A disabled rule is skipped entirely — kept, not deleted, so it's easy to switch back on. |
| `event_types` | Which events (see below) fire this rule — a rule can list more than one. |
| `users` | Directly-listed recipients. |
| `roles` | Every active account holding one of these `Role`s is also a recipient (see "Recipients by role" below) — no separate notification-only grouping concept. |
| `fabrics` | **Scope** — see below. |

**Recipients** are the union of `users` and every active user holding one
of the rule's `roles`, deduplicated by account. A recipient is silently
skipped (never an error, never blocks the others) if their account is
disabled or has no email address set (see "Who can receive an email"
below) — a rule with zero *reachable* recipients is simply a no-op for
that firing.

Both the user picker and the Fabric picker on the rule form are
filterable — a text box above each checkbox grid narrows it down by name
as you type (`checklist-filter.js`).

**Scope** narrows *which Fabrics* a rule cares about:

- **Empty `fabrics`** — the rule matches **every Fabric**.
- **Populated** — the rule fires only when the triggering event's Fabric
  is listed.
- **An event with no Fabric at all** always matches every rule's scope,
  since there's nothing to check it against.

## Who can receive an email

Any `User` with `email` set (**My account** → the user can set/change
their own; an admin can also set it from **Users** → edit) and whose
account is active. `User.email` is validated (`name@example.com` shape),
normalized lowercase, and unique — it is *not* used for login, only as
the notification address. An account with no email simply can't receive
a notification; nothing in the UI forces one to be set.

## Recipients by role

A rule can target a `Role` (`app.db.models.role`, the same one that
governs permissions — see [Authentication & RBAC](Authentication-RBAC))
directly, instead of only listing individual accounts: pick "Operators"
once and every account currently holding that role is a recipient, with
no separate list to keep in sync as people join, leave, or change job.
This deliberately reuses `Role` rather than a second, parallel
notification-only grouping concept — an earlier round of this feature had
exactly that (a standalone `UserGroup`), and it was folded into `Role`
once it became clear "who should hear about what" almost always tracks
"what job does this account do," which a role already answers.

A rule's actual recipient set is re-evaluated every time it fires, not
snapshotted when the rule was saved — promote someone into a targeted
role and they start receiving that rule's notifications on the very next
matching event, no rule edit needed.

## Events: what can trigger a rule

`NotificationEventType` (`app.db.models.notification_rule`) is a small,
fixed, code-defined set — **not** an open-ended "any audit action" hook.
Today:

| Event | Fires when | Fabric-scoped? |
|---|---|---|
| `fabric.sync_failed` | An inventory sync of a Fabric fails (revoked key, Site Manager unreachable), **having previously succeeded** — fired on the healthy-to-failing transition only, never on every sweep that confirms the same failure. See `app.tasks.jobs._sync_fabric`. | Yes |
| `release.assessed` | An AI release assessment finishes (a new release, or a re-assessment). Global, not tied to a Fabric. See `app.tasks.release_jobs._assess_release`. Placeholders: `{product}`, `{version}`, `{risk_level}`, `{details}` (the AI's summary). | No |
| `release.risk_changed` | A re-assessment changed a release's level (2 → 4). Global. Placeholders: `{product}`, `{version}`, `{risk_level}`, `{previous_risk_level}`, `{details}`. | No |
| `release.installed_at_risk` | The version some consoles/devices in a Fabric **run now** turned above the acceptable level for that hardware (level in context — see [UniFi Integration](UniFi-Integration#risk-in-context-judged-by-what-each-console-actually-has-030)). Once per Fabric on the transition. Placeholders: `{product}`, `{version}`, `{target_name}` (up to 10), `{count}`, `{risk_level}`, `{max_risk_level}`, `{details}`. | Yes |
| `update.auto_update_risk` | A pending update turned STOP on a console whose **UniFi auto-update** would install it anyway (UniFi OS, or an application with "include applications"). ucc can't stop it. Placeholders: `{target_name}`, `{version}`, `{risk_level}`, `{max_risk_level}`, `{schedule}`, `{details}`. | Yes |
| `update.blocked` | A pending update's recommendation **turns** STOP: its release's risk level is above the Fabric's acceptable level. Fired once per Fabric on the transition, not on every re-assessment that confirms it; since 0.3.0 judged per console/device (`{target_name}` lists them) with the level in context. Someone with `update.override` can allow the release. Placeholders: `{target_name}`, `{version}`, `{risk_level}`, `{max_risk_level}`, `{details}`. | Yes |
| `update.succeeded` | *Reserved* — ucc can't run updates, so this never fires. | Yes |
| `update.failed` | *Reserved* — never fires, as above. | Yes |

**Adding another event is a three-step recipe**, documented on
`NotificationEventType`'s own docstring in code:

1. Add a member to the `NotificationEventType` enum
   (`app/db/models/notification_rule.py`) — no migration needed, since
   a rule's `event_types` is stored as a plain JSON array of these
   string values, not a database enum type.
2. Call `app.services.notifications.notify(db, event_type, fabric=...,
   context=...)` at the exact point the event happens, right after
   whatever it's reporting on is committed — see the call sites above for
   the pattern (only the ones that already fired an audit-log-style
   consequence, or that stand alone as a genuinely new fact, need this;
   don't call it from a routine polling tick that finds nothing changed).
3. Add its built-in default subject/body to `_DEFAULT_TEMPLATES` in
   `app/services/notifications.py` — **for every shipped locale** (see
   "Templates and locale" below), the same i18n-parity expectation the
   rest of the app has for user-facing strings.

## Placeholders: variables usable in a template

A template's subject and body are plain text with `{placeholder}`
markers, substituted via Python's `str.format_map` — **not** a template
engine (no loops, no conditionals, no code execution of any kind), so an
admin-edited body can never do anything beyond producing text. A
placeholder the current event doesn't provide, or a typo in one, is left
as **literal text** in the output (e.g. `{no_such_var}` prints exactly
that) rather than raising an error and losing the whole email.

Every event provides:

| Placeholder | Value |
|---|---|
| `{event}` | The event's code, e.g. `update.blocked` — same string as `NotificationEventType.value`. |
| `{timestamp}` | UTC time the event fired, ISO-8601 (e.g. `2026-09-11T21:00:00+00:00`). |
| `{details}` | Free-form, event-specific text (for `fabric.sync_failed`: the error from Site Manager). |

Fabric-scoped events additionally provide `{fabric_name}`. Release and
update events provide, where they apply:

| Placeholder | Value |
|---|---|
| `{target_name}` | The console or device being updated. |
| `{product}` | What was assessed — e.g. `network`, `UniFi OS`, `U6-Pro`. |
| `{version}` | The version being assessed or installed. |
| `{risk_level}` | The AI risk level, 1 (stable) … 5 (broken). |
| `{max_risk_level}` | The acceptable level that applied. |
| `{previous_risk_level}` | `release.risk_changed` only: the level before. |
| `{count}` | `release.installed_at_risk` only: how many consoles/devices run it. |
| `{schedule}` | `update.auto_update_risk` only: UniFi's auto-update schedule. |

## Templates: one subject/body pair per event, per your language

`/notifications/templates` lists every `NotificationEventType` with its
current subject (and whether it's the built-in default or a customized
override) and a link to edit it. Editing writes a `NotificationTemplate`
row (`event_type` unique, `subject`, `body`); deleting it via **Reset to
default** removes the row — there's no separate "undo," the absence of a
row *is* "use the built-in default."

**An override is a single value, not per-language** — if you customize
`update.blocked`'s wording, every recipient gets that exact text
regardless of their own UI language. The **built-in defaults**, by
contrast, *are* localized: each recipient's email is rendered using
**their own** `User.locale` (the same per-account language setting used
everywhere else in the app — see [Authentication & RBAC → Per-user UI
language](Authentication-RBAC#per-user-ui-language-i18n)), falling
back to English for a locale with no translation. This is also why the
Templates page itself shows the default text in *your own* UI language
when you're looking at (not yet overriding) an event's template — it's
previewing exactly what an English- or Czech-language recipient would
actually receive.

Shipped locales for the built-in defaults today: English and Czech
(`app.services.notifications._DEFAULT_TEMPLATES`) — the same two locales
`app/i18n/locales/` ships for the rest of the UI.

### Custom templates: a named template any rule can pick

Beyond the one-per-event default/override above, `/notifications/templates`
also lists **custom templates** (`NotificationCustomTemplate`: `name`
unique, `subject`, `body` — same plain-text `{placeholder}` substitution,
no localization of its own since it's one admin-written value regardless
of recipient) — "Add template" there creates one. A rule's **Delivery**
section has an "Email template" picker: leave it on "— default for event —"
to keep using the per-event default/override exactly as before, or pick a
custom template to use its subject/body instead, for that rule alone,
regardless of which event actually fired. Deleting a custom template that's
in use just falls the referencing rule(s) back to their per-event default
— never blocked, never leaves a rule broken.

## Delivery: email (SMTP) or webhook, per rule

Each rule picks a **delivery channel** (`NotificationRule.delivery_channel`,
its Delivery section): **email** (the default — recipients/roles below
apply) or **webhook** (`webhook_url` — a plain JSON POST, recipients/roles
are ignored entirely, only scope still narrows which Fabrics fire it).

**Email.** Settings → Integrations has the SMTP relay section
(`AppSettings.smtp_*` — host/port/encryption/username/password/from
address/from name), same encrypted-secret convention as LDAP/OIDC next to
it. Switching the **Encryption** dropdown there fills in the conventional
port for that choice (25 for none, 587 for STARTTLS, 465 for SSL/TLS) —
still a plain, editable number field, so a nonstandard port stays
possible. `smtp_enabled` gates only the email channel: with it off, or no
host set, an email rule's dispatch is a complete, silent no-op — a webhook
rule on the same event still fires.

**Webhook.** One JSON POST per matching rule (not per recipient — a
webhook has no concept of "recipients"): `{"event", "rule_name",
"subject", "body", "fabric_name", "target_name", "version",
"risk_level", "timestamp"}`. No
signature/bearer-auth scheme of its own — embed a token or secret path
segment in `webhook_url` itself (the way a Slack or Discord incoming
webhook link already works), since that URL is admin-authored config
requiring `notification.manage`, not untrusted input.

Because that URL usually *is* the credential, it is shown in full only to
an account with `notification.manage`. Everywhere else it is cut down to
scheme, host and port (`https://hooks.slack.com/…`,
[`app/core/url_redaction.py`](https://github.com/sparkycz1/ucc/blob/main/app/core/url_redaction.py)):
the delivery history (for everyone, including the error text of a failed
send), and a `notification.view`-only account's rule page and YAML
export. Importing such a shortened URL (ending in `/…`) is refused, so a
view-only export can't silently break a rule when re-imported.

`app.services.notifications.notify(db, event_type, *, fabric=None,
context=None)` is the one function that turns a fired event into an
actual send:

1. Find every **enabled** rule listing this event type whose scope
   includes `fabric` (or has no scope at all).
2. For **each matching rule** (not once for the union of every rule's
   recipients — see below):
   - **Webhook rule**: POST once to its `webhook_url`, using its own
     `custom_template` (or the per-event default) for the `subject`/`body`
     fields in the payload.
   - **Email rule**: skip it if SMTP isn't enabled/configured; otherwise
     resolve its own recipients (deduplicated, email-having, active
     accounts only) and, for each, render the subject/body — its own
     `custom_template` if set, else the per-event admin override, else the
     built-in default in *that recipient's* locale — and send one
     individual email via stdlib `smtplib`, run through `asyncio.to_thread`
     (the same sync-library/async-caller seam every Celery task in
     `app.tasks.jobs` already crosses).

**Rendered per rule, not deduplicated across every matching rule.** Since a
rule can select its own template, two rules that both match the same
event for the same person are two legitimately different emails to send,
not one to collapse — so a recipient targeted by more than one rule for
the same event now gets one email per rule, each in that rule's own
wording. A setup with the common "one rule per event" setup sees no change
at all; this only affects a deliberately overlapping setup.

**Every failure here is caught and logged, never raised** — no SMTP
configured, no matching rule, no recipient with an email, the SMTP server
or webhook endpoint itself refusing the connection, a single recipient's
send failing while others succeed. A notification that fails to send must
never be able to break the background job that triggered it, the same
"best-effort, never load-bearing" spirit `app.audit_syslog.forward_to_syslog`
already has for the audit log's own external mirror. There is no retry
and no delivery queue — a failed send is logged and recorded (see
"Delivery history" below) and moved past.

One connection is opened per recipient rather than one shared connection
for a multi-recipient email send — simple and correct at the small
recipient counts a notification rule realistically has; reusing a
connection is a possible future optimization, not a correctness concern
today.

## Delivery history and testing

Every send *attempt* — real or "Send test" — is recorded to
`NotificationLog` (`app.db.models.notification_log`): rule, event, channel,
target (recipient email, or the webhook URL's host only), status (`sent`/`failed`, with the
error for a failure), and whether it was a test. `/notifications/history`
lists the last 200, newest first — for "did that alert actually go out"
troubleshooting that the audit log (which only records rule
create/edit/delete, not individual sends) doesn't cover. Add `?rule_id=`
(a "View delivery history for this rule" link on that rule's own edit page)
to narrow it to one rule's attempts — `NotificationLog.rule_id` carries its
own index specifically for this filter. Purged on its own schedule
(`AppSettings.notification_log_retention_days`, Settings → Checks &
retention → Notifications, default 90 days — `app.tasks.jobs.
purge_old_notification_logs`).

**"Send test"** on a rule's edit page (`app.services.notifications.
send_test_notification`) fires one synthetic notification through that
rule's own configured channel/template, bypassing its real
recipients/scope entirely: email goes only to the admin clicking the
button (never the rule's actual audience), a webhook rule still POSTs to
its real `webhook_url`. Lets an admin verify SMTP/webhook config and
template wording actually work without waiting for a real alert. Logged
with `is_test=True` so it's clearly distinguishable in the history list.

## Audit logging

Rule/template create-edit-delete are all audit-logged
(`notification_rule.create`/`.update`/`.delete`/`.import`/`.test`,
`notification_template.update`/`.reset`,
`notification_custom_template.create`/`.update`/`.delete`) — the same
"every mutation gets an entry" convention every other admin-config page
follows. **Actually sending a notification is not itself audit-logged**
— it's a downstream *consequence* of an event that (where relevant)
already has its own audit entry, not a new auditable action of its own;
logging every individual send here would flood the trail with what's
really the same fact repeated per recipient. That per-send record lives
in `NotificationLog` instead — see "Delivery history" above, a
troubleshooting log, not an audit trail.
