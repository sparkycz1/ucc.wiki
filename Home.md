<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/ucc/main/app/web/static/img/favicon.svg" alt="ucc" width="96">
</p>

<h1 align="center">ucc — UniFi Control Center</h1>
<p align="center"><b>UniFi updates across every console and site — only once the community says the release is safe.</b></p>

<p align="center">
  <a href="https://github.com/sparkycz1/ucc/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/sparkycz1/ucc?label=release&color=006fff"></a>
  <img alt="Python 3.15" src="https://img.shields.io/badge/python-3.15-3776AB?logo=python&logoColor=white">
  <img alt="Docker Compose" src="https://img.shields.io/badge/deploy-Docker%20Compose-2496ED?logo=docker&logoColor=white">
  <img alt="Languages" src="https://img.shields.io/badge/UI-English%20%C2%B7%20%C4%8Ce%C5%A1tina-6f42c1">
  <a href="https://github.com/sparkycz1/ucc/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/license-PolyForm%20Noncommercial-blue"></a>
</p>

ucc is a self-hosted web app for keeping many UniFi consoles and sites up
to date. Add a **Fabric** — a UniFi Site Manager API key — and ucc shows
every console behind it with its UniFi OS and application versions
(Network, Protect, …), every site, and every device's firmware, with
what update is available.

> [!TIP]
> **New here?** [🚀 Install it](Installation) (one script, about five
> minutes), [add your first Fabric](Installation#-5-add-your-first-fabric),
> then come back to this page for the map.

## 💡 Why ucc

| | |
|---|---|
| 🧵 **Every Fabric in one place** | One Site Manager API key per Fabric; consoles, apps, sites and devices synced every 15 minutes (or per Fabric at its own interval), on demand, or on a cron schedule — each with the version it can update to and a link to its release notes. |
| 🧠 **Releases** | Every release a pending update leads to — UniFi OS, applications, device firmware — rated 1 (stable) … 5 (broken) by AI from community.ui.com (notes, comments, forum questions), Reddit and web search, with the issues found and links. Judged per console/device by what it actually has (a doorbell bug doesn't stop an NVR without doorbells — shown as "doesn't apply here"); running versions that turn risky and STOP updates UniFi's own auto-update would install are flagged and notified; every rating change is kept in a history. GO within the acceptable level (global, per Fabric, or per console/device), STOP above it; release stages you don't want (RC, Testing, Unstable) can be hidden at the same levels and then aren't offered or rated; a person can set the level by hand or allow a release, all audit-logged. ucc recommends, it never updates. [UniFi Integration](UniFi-Integration#release-assessment-and-gostop) |
| 🛡️ **Safe by default** | API keys validated on entry, encrypted with AES-256-GCM, never shown again; a strict Content Security Policy; every change lands in a hash-chained audit log. |
| 👥 **Built for a team** | Custom roles, per-account Fabric scope, LDAP, OIDC, TOTP and passkeys. |
| 🔌 **Nothing to open** | ucc only talks to `api.ui.com`. No VPN, port forward or agent on your sites. |
| 🌍 **Your language** | Every page in English and Czech; a new language is one JSON file. |

## 🗺️ The map

```mermaid
flowchart LR
    App(("📡 ucc"))
    App --> Dash["📊 Dashboard"]
    App --> F["🧵 Fabrics"]
    App --> Sched["⏱️ Scheduling"]
    App --> AI["🧠 AI assistant"]
    App --> N["🔔 Notifications"]
    App --> Audit["📝 Audit log"]
    App --> Set["⚙️ Settings"]
    F --> F1["Consoles · UniFi OS · Apps<br/>Sites · Devices · Firmware"]

    classDef hub fill:#1b2430,stroke:#006fff,stroke-width:2px,color:#fff
    classDef leaf fill:#006fff,stroke:#1b2430,stroke-width:1px,color:#fff
    classDef sub fill:#f4f4f4,stroke:#1b2430,color:#1b2430
    class App hub
    class Dash,F,Sched,AI,N,Audit,Set leaf
    class F1 sub
```

| Page | What it does |
|---|---|
| 📊 **Dashboard** | Fabric, console and device counts; how many have an update pending or are offline; Fabrics whose sync fails; upcoming schedules; recent audit activity. |
| 🧵 **Fabrics** | Add a Site Manager API key; browse every console's UniFi OS and app versions and every device's firmware with the version it can update to — Site Manager's offer, or the newest public community.ui.com release when the console doesn't offer it yet — and its GO/STOP verdict and risk; every version links to its release notes; acceptable risk level and hidden release stages per Fabric, console and device, sync interval per Fabric; **Sync now**; live refresh after each sync. → [UniFi Integration](UniFi-Integration) |
| 📦 **Releases** | The catalogue: every UniFi application (Network, Protect, Access, Talk, Connect, InnerSpace, Drive), and the UniFi OS and firmware lines of your hardware, with the newest three versions from community.ui.com — stage, publish date, rating, a few words on why, source links, how many of your consoles run each version, and a **More info** button to the full assessment (summary, every problem, all sources, history). Refreshed daily (configurable), at start, and with **Refresh now**; every version is rated, whether or not anything you run has it yet; stage badges explain themselves on hover, globally hidden stages are left out. → [UniFi Integration](UniFi-Integration#the-releases-catalogue) |
| 🚦 **Assessments** | Every release with pending updates (or all of them): current → new version, rating, a few words on why ("STP broken, cameras flicker"), stage, how many updates it affects and how many are STOP, every console and device waiting for it with its verdict, a **More info** button, and **Assess all** to re-rate everything listed now. A release's page: the AI's summary and issues, the sources, the affected consoles and devices (within your Fabric scope), and — with the right permission — a manual risk level, an allowance, or a re-assessment. → [UniFi Integration](UniFi-Integration#release-assessment-and-gostop) |
| ⏱️ **Scheduling** | Cron an action against a site, a Fabric or all Fabrics, with run history. Today: inventory sync. Next: AI-gated updates. |
| 🧠 **AI assistant** | Ask about your inventory in plain language (5 provider choices, a primary and a fallback model, a timeout per provider). Read-only, scoped to your Fabrics. → [AI Assistant](AI-Assistant) |
| 🔔 **Notifications** | Rules by event (sync failed, release assessed, update blocked/succeeded/failed), recipients (users/roles) and Fabric, by email or webhook. → [Notifications](Notifications) |
| 📝 **Audit log** | Who did what and when — hash-chained, exportable, optionally forwarded to syslog/SIEM. → [Audit Log](Audit-Log) |
| 👤 **Users & Roles** | RBAC matrix, per-account Fabric scope, temporary grants, impersonation, SSO. → [Authentication & RBAC](Authentication-RBAC) |
| 🩺 **Status** | Is the background machinery working: every periodic job's last run, result, last failure and next run; whether a worker answers; each Fabric's last sync; release assessments queued and failed, with errors. `settings.view`. → [Architecture](Architecture#the-status-page-each-periodic-jobs-last-run) |
| ⏳ **Live feedback** | The header shows what runs in the background right now (syncs, catalogue refresh, assessments and how many wait); when it's done you get a notice and the page updates itself. Every badge and abbreviation explains itself on hover or tap. → [Architecture](Architecture) |
| ⚙️ **Settings** | Inventory sync interval, retention, hidden release stages, LDAP/OIDC/syslog/SMTP, AI providers (primary/fallback model, timeouts), token limits, and the AI usage counter (tokens per day/week/month, per model, each call with its duration). |

> [!NOTE]
> Three processes, one Redis: **web** (FastAPI), **worker** (Celery — every
> Site Manager call and AI job), **beat** (the one and only scheduler —
> never scale it past 1 replica). See [Architecture](Architecture#background-tasks-celery-and-celery-beat).

## 📚 Read next

| Page | For when you need to... |
|---|---|
| [🚀 Installation](Installation) | Stand it up — Docker, reverse proxy, env vars, backups, updating |
| [📏 Host Requirements](Host-Requirements) | Size the server ucc runs on |
| [📡 UniFi Integration](UniFi-Integration) | Fabrics, the inventory sync, the connector proxy, release assessment and GO/STOP |
| [🔐 Authentication & RBAC](Authentication-RBAC) | Logins, sessions, roles/permissions, Fabric scope, 2FA |
| [🔔 Notifications](Notifications) | Rules, role-based targeting, templates, every placeholder |
| [📝 Audit Log](Audit-Log) | Hash-chain integrity, retention, export, SIEM forwarding |
| [🧠 AI Assistant](AI-Assistant) | Wire up the chat assistant and understand its guardrails |
| [🏗️ Architecture](Architecture) | Why it's built this way: stack, layout, security essentials |
| [🛠️ Development](Development) | Run the tests, add a feature, ship a migration |

ucc only ever speaks plain HTTP (port `8080`) — put TLS in front of it:
[Caddy](Reverse-Proxy-Caddy) (bundled, automatic HTTPS) ·
[nginx](Reverse-Proxy-Nginx) · [Traefik](Reverse-Proxy-Traefik).

ucc is forked from [debcontrol](https://github.com/sparkycz1/debcontrol)
and shares its stack, auth, RBAC, audit, AI providers, scheduling and
notifications.
