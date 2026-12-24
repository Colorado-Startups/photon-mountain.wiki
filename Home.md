<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.10.0/dist/crests/photon-mountain-512.png" alt="Photon Mountain crest: a dragon" width="96">

# Photon Mountain Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFF9E6","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  CS["coloradostartups.org/data/regions.json<br/>US Census 9-road loop (92 sq mi)"] -. daily check .-> DATA["data/cs-regions.json<br/>+ 03_deliverables/maps/ (53 markers)"]
  DATA --> ASTRO["Colorado-Startups/website region/ · 10-Surface Astro Build"]
  SUB["02_substance/<br/>Sourced Docs + 3 Clocks"] --> ASTRO
  ASTRO --> CF["Cloudflare Worker<br/>photonmountain.co (10 surfaces + MCP)"]
  CF --> NET["#1 of 6 Colorado Startups Regions"]
```

[![Map of Photon Mountain: nine-road loop covering 92 sq mi](https://coloradostartups.org/maps/photon-mountain.svg)](https://photonmountain.co/map/)

## 📊 KPIs & Live Rank (`#1 of 6`)

| Metric | Value | Source |
|---|---|---|
| Live Domain | [`https://photonmountain.co`](https://photonmountain.co) (`HTTP/2 200`, `0` `noindex`) | Cloudflare Worker |
| Footprint & Loop | `92 sq mi` (`0.97x` SV, `27.3 mi` span, `9` roads: `CO-93 and Broadway · US-36 and 28th St · McCaslin Blvd and Indiana St · W 64th Ave and McIntyre St · CO-58 · I-70 · Brighton Blvd · Broadway · W Colfax Ave (I-70 Bus) and US-6`) | [`website#255`](https://github.com/Colorado-Startups/website/pull/255) (`a1bd813`) · [`photon-mountain#148`](https://github.com/Colorado-Startups/photon-mountain/pull/148) (`a26e8ea`) |
| Soft `<= 8` Road Exception | `9` roads (reduced from `10` by dropping `Pearl St`); keeps US Census TIGERweb loop `<= 100 sq mi` (`92 sq mi`) | [`03_deliverables/maps/MAP_NOTES.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/03_deliverables/maps/MAP_NOTES.md) |
| Core Cities | `Boulder`, `Golden`, `Arvada`, `Denver` (split-metro) | [`coloradostartups.org/data/cs-regions.json`](https://coloradostartups.org/data/cs-regions.json) |
| 4-Way Tally (`2026-12-14`) | `69` Startups · `47` Investors · `12` Events · `230` Resources (`358` score) · `5` Sponsors · `7` Mentors | Live [`cs-regions.json`](https://coloradostartups.org/data/cs-regions.json) via shared `region/` |
| Corridor Coverage | `47` companies · `8` research anchors · `53` mapped OSM sites | [`02_substance/`](https://github.com/Colorado-Startups/photon-mountain/tree/main/02_substance) · [`03_deliverables/maps/`](https://github.com/Colorado-Startups/photon-mountain/tree/main/03_deliverables/maps) |
| MCP & Discovery | [`photonmountain.co/mcp`](https://photonmountain.co/mcp) (`11` tools), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt`, `llms-full.txt` | [`site/README.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/site/README.md) |

## 🧭 Architecture, Security & Work Routing

| Control / Layer | State |
|---|---|
| Site & Worker | Astro 7 static assets + `site/src/worker.ts` (edge rate-limited `60 req/60s` via `MCP_LIMIT`) |
| Upstream Sync | `.github/workflows/sync-cs-data.yml` (daily JSON normalization check against `coloradostartups.org/data/regions.json`) |
| Zone & Edge | `$0` Free Cloudflare zone, RUM off, apex `photonmountain.co` (`0` `noindex`), `*.workers.dev` preview (`noindex`) |
| DNSSEC & Mail | `active` (`DS 2371 13 2` on `1.1.1.1`) · Null MX `0 .`, SPF `-all`, strict DMARC, Null DKIM `*._domainkey` live |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFF9E6","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  F["Features & Improvements"] --> B["Project #7<br/>3 Next · 2 Ideas · 7 Done"]
  E["Bugs, Errors & Quick Fixes"] --> I["GitHub Issues<br/>6 Open (P1 to P3) · Closed"]
```

## 🎯 [Project Board #7](https://github.com/orgs/Colorado-Startups/projects/7) (`12` Visual Cards: `5` Active `P1` to `P3` Above `7` Consolidated `Done`, `0` Bugs)

| # | Priority | Lane | Card | Scope |
| ---: | :---: | --- | --- | --- |
| `1` | `P1` | `Next` | Sync `photonmountain.co` local events, startups, and `/mcp` feed with Region Games | Align explorer, scorecard, and MCP discovery with `coloradostartups.org` |
| `2` | `P2` | `Next` | Update external Felt map to `9`-road `92 sq mi` boundary & `Rev 7z`/`8a` notes | Sync public [Felt map](https://felt.com/map/Photon-Mountain-the-corridor-built-with-light-OSOsyDNWTDe1acx9BDkkJ4D) polygon + `11` marker notes (migrated `#150`) |
| `3` | `P2` | `Next` | Brand `v5` rollout: dragon crest, white/gold palette, pinned `brand.lock.json`, tooling | Replace Summit Sun, `var(--ink)` dark grounds, `#000` shadows & wire `brand_tokens.py` (consolidates `#122`, `#123`, `#125`–`#127`) |
| `4` | `P3` | `Ideas` | Art: sort infographics into data and illustration for a FIBO `2.0` redo | Split `photon_mountain.html`/`_build.py` charts vs FIBO `2.0` illustrations (migrated `#132`) |
| `5` | `P3` | `Ideas` | Expand corridor company roster from CPIA directory & watchlist | Parse JS-loaded CPIA directory + re-check section `10` watchlist via Colorado SoS |
| `Done` | `P0` to `P2` | `Done` (`8`) | Hero Agents Rename & `7` Consolidated Milestone Cards | Hero Agents rename & `brand@v5.10.0` crest pin ([`PR #165`](https://github.com/Colorado-Startups/photon-mountain/pull/165), Decision 147, `photon-mountain-site` redeployed from `website@94fa1658`, `2026-12-24`); Apex Launch (`PR #140`, `#58` to `#95`), `9`-Road `92 sq mi` Boundary & Region Sync (`PR #148`, `#143`, `#156`), Region Games Live Scoring, Visual Docs & Wiki (`PR #137`, `#149`, `#154`, `#155`), Brand `v5` Passes `1` to `2` (`v5.0.0-rc.3`), OSS Automation & Bastion CI (`#39`, `#47`, `#53`, `#139`), Quality & Pylon Credits (`#43`, `#62`, `#133`) |

## 🐛 [GitHub Issues](https://github.com/Colorado-Startups/photon-mountain/issues) (Bugs, Errors & Quick Fixes, Ordered `P1` to `P3`)

| # | Priority | Type | Issue | Fix |
| ---: | :---: | :---: | --- | --- |
| `1` | `P1` | `Bug` | [`#153`](https://github.com/Colorado-Startups/photon-mountain/issues/153) | Resolve `6` open Dependabot alerts (`cross-spawn` critical/high, `css-what` medium) in `package-lock.json` |
| `2` | `P1` | `Task` | [`#141`](https://github.com/Colorado-Startups/photon-mountain/issues/141) | Harden `allowedHostsFor` in `site/src/mcp/server.ts` to `.coloradostartups.workers.dev` |
| `3` | `P2` | `Bug` | [`#124`](https://github.com/Colorado-Startups/photon-mountain/issues/124) | Remove `5` remaining `"in collaboration with Colorado AI"` footer lines across infographic HTML & scripts |
| `4` | `P2` | `Task` | [`#142`](https://github.com/Colorado-Startups/photon-mountain/issues/142) | Add `Gemini Image Generation (Google)` to artwork row in `LICENSING.md#L13` |
| `5` | `P3` | `Bug` | [`#152`](https://github.com/Colorado-Startups/photon-mountain/issues/152) | Separate `SEEL` (`r=10.0`) & `SEEC` pointer targets in `photon_mountain_vision_build.py` |
| `6` | `P3` | `Bug` | [`#32`](https://github.com/Colorado-Startups/photon-mountain/issues/32) | Close `3` small map error-notice & null-geometry CI gaps in `03_deliverables/maps/index.html` |
| `Done` | `Closed` | `History` | [Closed issues](https://github.com/Colorado-Startups/photon-mountain/issues?q=is%3Aissue+is%3Aclosed) | Completed bug/data fixes (`#151`, `#147`, `#144`, `#138`); migrated features closed cleanly to Board `#7` |

## 📚 Canonical Docs

| Document | Covers |
| --- | --- |
| [`README.md`](https://github.com/Colorado-Startups/photon-mountain#readme) | Overview, KPI table, architecture diagram, folder map, and licenses |
| [`MASTER_PLAN.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/MASTER_PLAN.md) | Phases A to F status and architecture decisions |
| [`project_context.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/project_context.md) | Five-minute context, Three Clocks diagram, and Colorado AI boundaries |
| [`00_project_system/tasks.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/00_project_system/tasks.md) | Work queue synced with [`Project #7`](https://github.com/orgs/Colorado-Startups/projects/7) and [Issues](https://github.com/Colorado-Startups/photon-mountain/issues) |
| [`03_deliverables/maps/README.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/03_deliverables/maps/README.md) | `9`-road Census ring, `53`-marker ODbL atlas, and parity checks |
| [`site/README.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/site/README.md) | `photonmountain.co` Astro app, Cloudflare Worker, routes, and `/mcp` |
| [`CONTRIBUTING`](https://github.com/Colorado-Startups/photon-mountain/blob/main/CONTRIBUTING.md) · [`SECURITY`](https://github.com/Colorado-Startups/photon-mountain/blob/main/SECURITY.md) · [`THREAT-MODEL`](https://github.com/Colorado-Startups/photon-mountain/blob/main/THREAT-MODEL.md) · [`SUPPORT`](https://github.com/Colorado-Startups/photon-mountain/blob/main/SUPPORT.md) | Contributor setup (`4` CI checks), Worker security posture, threat matrix, and support templates |
| [`LICENSING.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/LICENSING.md) | `CC0 1.0`, `0BSD`, `ODbL 1.0`, and third-party license exceptions |

## ⏭️ Session Handoff (Next Session Pickup)

| Track | First Pickup Item | Where |
| --- | --- | --- |
| **Highest-priority Bug (`P1`)** | Resolve `6` Dependabot alerts (`#5`–`#11`) & harden `.coloradostartups.workers.dev` suffix | [`#153`](https://github.com/Colorado-Startups/photon-mountain/issues/153) · [`#141`](https://github.com/Colorado-Startups/photon-mountain/issues/141) |
| **Highest-priority Feature (`P1`)** | Sync local events, startups, and `/mcp` feed with Region Games; update Felt map boundary + notes | [Project #7 (`[00]`–`[01]`)](https://github.com/orgs/Colorado-Startups/projects/7) |
| **Daily Data Sync** | `100%` synced with live `coloradostartups.org/data/regions.json` (`4ebea4e`, all `6` regions `< 100 sq mi` via [`PR #156`](https://github.com/Colorado-Startups/photon-mountain/pull/156)); `.github/workflows/sync-cs-data.yml` checks daily | [`data/cs-regions.json`](https://github.com/Colorado-Startups/photon-mountain/blob/main/data/cs-regions.json) |

## 🤝 Attribution & Region Games Sync

> Built jointly by Colorado Startups and Colorado Compute.

| Metric | State | Tracker |
| --- | --- | --- |
| Region Games Hub | `Photon Mountain` ranked live `#1` of `6` on `coloradostartups.org` (`website#234`, `ce462ef`) | [`Project #7`](https://github.com/orgs/Colorado-Startups/projects/7) |
| Co-Brand & Site | `photonmountain.co` synchronized with `/regions/photon-mountain/` | [Issues](https://github.com/Colorado-Startups/photon-mountain/issues) |
