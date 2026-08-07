# مرصد JABALF15 العربي للكوارث

**JABALF15 Arabic Disaster Observatory** — standalone Arabic RTL open-data dashboard.

> **© 2026 JABALF15 (jabalf15ai) — All Rights Reserved.**  
> See [`LICENSE`](./LICENSE), [`NOTICE`](./NOTICE), and [`AUTHORSHIP.md`](./AUTHORSHIP.md).  
> This is an **independent** product: own Git repository, own Vercel project.  
> It is **not** wired into jabalf15.com (that would be a separate future step).

## What it is

A single self-contained `index.html` that:

- Pulls **live** quakes from **USGS FDSN** (global + MENA box)
- Pulls **active natural events** from **NASA EONET v3**
- Checks **EM-DAT country-profiles package metadata** on **HDX CKAN** (no dataset re-hosting)
- Localizes places, compass, relative time, and categories into proper Arabic
- Requires **no API keys**, no backend, no CORS proxies

## Live

| | URL |
|--|-----|
| **Production (stable)** | https://jabalf15-disaster-obs.vercel.app |
| **Vercel project** | `jabalf15-arabic-disaster-observatory` (team: jabalf15ai-7693s-projects) |
| **GitHub** | https://github.com/jabalf15ai/jabalf15-arabic-disaster-observatory |

Standalone — **not** a path on jabalf15.com.

## Open offline

Double-click `index.html` (or open via any static host). Without network, panels show clear Arabic failure messages — no blank page.

## Stack

- One HTML file (inline CSS + JS)
- Google Fonts only: Changa + IBM Plex Sans Arabic
- Static hosting (Vercel)

## Data sources (not owned by this repo)

| Source | Role |
|--------|------|
| USGS FDSN | Earthquakes |
| NASA EONET v3 | Active natural events |
| HDX CKAN | EM-DAT package metadata only |

EM-DAT full datasets are **not** redistributed. CRED/EM-DAT terms still apply to anyone using EM-DAT data.

## Rights

The **UI and Arabic layer are copyrighted**. Viewing the live site does not grant a license to copy the product. Forking/rebranding without written permission is prohibited.

Permissions: GitHub [@jabalf15ai](https://github.com/jabalf15ai)

## Local structure

```
jabalf15-arabic-disaster-observatory/
├── index.html      # full app
├── LICENSE         # All Rights Reserved
├── NOTICE
├── AUTHORSHIP.md
├── README.md
├── vercel.json
└── .gitignore
```
