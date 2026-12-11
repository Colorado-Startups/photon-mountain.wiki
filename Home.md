<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0/dist/crests/photon-mountain-512.png" alt="Photon Mountain crest: a dragon" width="96">

# Photon Mountain Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFF9E6","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  CS["coloradostartups.org/data/regions.json<br/>US Census 9-road loop (92 sq mi)"] -. daily check .-> DATA["data/cs-regions.json<br/>+ 03_deliverables/maps/ (53 markers)"]
  DATA --> ASTRO["site/ · Astro 7 Static Build"]
  SUB["02_substance/<br/>Sourced Docs + 3 Clocks"] --> ASTRO
  ASTRO --> CF["Cloudflare Worker<br/>photonmountain.co + /mcp (11 tools)"]
  CF --> NET["#1 of 6 Colorado Startups Regions"]
```

[![Map of Photon Mountain: nine-road loop covering 92 sq mi](https://coloradostartups.org/maps/photon-mountain.svg)](https://photonmountain.co/map/)

## 📊 KPIs & Live Rank (`#1 of 6`)

| Metric | Value | Source |
|---|---|---|
| Live Domain | [`https://photonmountain.co`](https://photonmountain.co) (`HTTP/2 200`, `0` `noindex`) | Cloudflare Worker |
| Footprint & Loop | `92 sq mi` (`0.97x` SV, `27.3 mi` span, `9` roads: `CO-93 and Broadway · US-36 and 28th St · McCaslin Blvd and Indiana St · W 64th Ave and McIntyre St · CO-58 · I-70 · Brighton Blvd · Broadway · W Colfax Ave (I-70 Bus) and US-6`) | [`website#255`](https://github.com/Colorado-Startups/website/pull/255) (`a1bd813`) · [`photon-mountain#148`](https://github.com/Colorado-Startups/photon-mountain/pull/148) (`a26e8ea`) |
| Soft `<= 8` Road Exception | `9` roads (reduced from `10` by dropping `Pearl St`); keeps US Census TIGERweb loop `<= 100 sq mi` (`92 sq mi`) | [`03_deliverables/maps/MAP_NOTES.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/03_deliverables/maps/MAP_NOTES.md) |
| Core Cities | `Boulder`, `Golden`, `Arvada`, `Denver` | [`data/cs-regions.json`](https://github.com/Colorado-Startups/photon-mountain/blob/main/data/cs-regions.json) |
| 4-Way Tally | `85` Startups · `55` Investors · `32` Events · `249` Resources (`421` score) | Live [`data/cs-regions.json`](https://github.com/Colorado-Startups/photon-mountain/blob/main/data/cs-regions.json) |
| Corridor Coverage | `47` companies · `8` research anchors · `53` mapped OSM sites | [`02_substance/`](https://github.com/Colorado-Startups/photon-mountain/tree/main/02_substance) · [`03_deliverables/maps/`](https://github.com/Colorado-Startups/photon-mountain/tree/main/03_deliverables/maps) |
| MCP & Discovery | [`photonmountain.co/mcp`](https://photonmountain.co/mcp) (`11` tools), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt`, `llms-full.txt` | [`site/README.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/site/README.md) |

## 🧭 Architecture & DNS/Security Posture

| Control / Layer | State |
|---|---|
| Site & Worker | Astro 7 static assets + `site/src/worker.ts` (edge rate-limited `60 req/60s` via `MCP_LIMIT`) |
| Upstream Sync | `.github/workflows/sync-cs-data.yml` (daily JSON normalization check against `coloradostartups.org/data/regions.json`) |
| Zone & Edge | `$0` Free Cloudflare zone, RUM off, apex `photonmountain.co` (`0` `noindex`), `*.workers.dev` preview (`noindex`) |
| DNSSEC | `active` (`DS 2371 13 2` verified on `1.1.1.1`) |
| Mail Lockdown | Null MX `0 .`, SPF `-all`, strict DMARC, Null DKIM `*._domainkey` live |

## 🎯 Project Board `#7` (`42` Items: `13` Active `P1` to `P3` Above `29` `Done`)

| Order | Priority | Column | Item | Scope |
| ---: | :---: | --- | --- | --- |
| `1` | `P1` | `Next` | [`#141`](https://github.com/Colorado-Startups/photon-mountain/issues/141) | Harden `allowedHostsFor` in `site/src/mcp/server.ts` to `.coloradostartups.workers.dev` |
| `2` | `P1` | `Next` | Draft Card | Sync `photonmountain.co` local events, startups, and `/mcp` feed with Region Games |
| `3` | `P2` | `Next` | [`#150`](https://github.com/Colorado-Startups/photon-mountain/issues/150) | Update external Felt map boundary (`9`-road, `92 sq mi`) plus `Rev 7z` and `Rev 8a` marker notes |
| `4` | `P2` | `Next` | [`#142`](https://github.com/Colorado-Startups/photon-mountain/issues/142) | Update `LICENSING.md` artwork row to include Gemini Image Generation (Google) |
| `5` | `P2` | `Next` | [`#125`](https://github.com/Colorado-Startups/photon-mountain/issues/125), [`#126`](https://github.com/Colorado-Startups/photon-mountain/issues/126), [`#127`](https://github.com/Colorado-Startups/photon-mountain/issues/127) | Switch build deliverables to white/gold + dragon crest, wire `brand_tokens.py` to `brand.lock.json`, and update Cowork/check palette |
| `6` | `P3` | `Ideas` | [`#132`](https://github.com/Colorado-Startups/photon-mountain/issues/132) | Sort infographics into data and illustration for a FIBO `2.0` redo |
| `7` | `P3` | `Ideas` | Draft Card | Expand [`02_substance/colorado_photonics_companies.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/02_substance/colorado_photonics_companies.md) from CPIA directory and watchlist |
| `8` | `P3` | `Ideas` | [`#122`](https://github.com/Colorado-Startups/photon-mountain/issues/122), [`#123`](https://github.com/Colorado-Startups/photon-mountain/issues/123), [`#124`](https://github.com/Colorado-Startups/photon-mountain/issues/124), [`#32`](https://github.com/Colorado-Startups/photon-mountain/issues/32) | Summit Night dark grounds, `#000` map shadows, Colorado AI lines, and map error-notice cleanups |
| `9+` | `P0` to `P2` | `Done` | [`#148`](https://github.com/Colorado-Startups/photon-mountain/pull/148), [`#149`](https://github.com/Colorado-Startups/photon-mountain/pull/149), [`#138`](https://github.com/Colorado-Startups/photon-mountain/issues/138), [`#140`](https://github.com/Colorado-Startups/photon-mountain/pull/140), [`#143`](https://github.com/Colorado-Startups/photon-mountain/pull/143), [`#146`](https://github.com/Colorado-Startups/photon-mountain/pull/146) (closes `#144`), [`#139`](https://github.com/Colorado-Startups/photon-mountain/pull/139), [`#137`](https://github.com/Colorado-Startups/photon-mountain/pull/137) | Shipped `92 sq mi` (`9`-road) sync (`a26e8ea`), visual docs consolidation (`9282912`, closes `#147`), `/map/` live stat sync (`@Beehtrix`), `photonmountain.co` apex launch, and W3B OSS parity (`29` completed items on [`Project #7`](https://github.com/orgs/Colorado-Startups/projects/7)) |

## 🐛 GitHub Issues (Tracked Bugs, Off-Board)

| Priority | State | Issue | Scope |
| :---: | --- | --- | --- |
| `P3` | `Open` | [`#152`](https://github.com/Colorado-Startups/photon-mountain/issues/152) | `SEEL` dot (`r=10.0`) obscures `SEEC` pointer target in `photon_mountain_vision.html` |
| `P2` | `Closed` | [`#151`](https://github.com/Colorado-Startups/photon-mountain/issues/151) | Fixed `MapPoster.astro` `ringPath` `step=6` corner clipping and KML/JSX attribution in [`PR #148`](https://github.com/Colorado-Startups/photon-mountain/pull/148) (`a26e8ea`) |

## 📚 Canonical Docs

| Document | Covers |
| --- | --- |
| [`README.md`](https://github.com/Colorado-Startups/photon-mountain#readme) | Overview, KPI table, architecture diagram, folder map, and licenses |
| [`MASTER_PLAN.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/MASTER_PLAN.md) | Phases A to F status and architecture decisions |
| [`project_context.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/project_context.md) | Five-minute context, Three Clocks diagram, and Colorado AI boundaries |
| [`00_project_system/tasks.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/00_project_system/tasks.md) | Work queue synced with [`Project #7`](https://github.com/orgs/Colorado-Startups/projects/7) and [Issues](https://github.com/Colorado-Startups/photon-mountain/issues) |
| [`03_deliverables/maps/README.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/03_deliverables/maps/README.md) | `9`-road Census ring, `53`-marker ODbL atlas, and parity checks |
| [`site/README.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/site/README.md) | `photonmountain.co` Astro app, Cloudflare Worker, routes, and `/mcp` |
| [`LICENSING.md`](https://github.com/Colorado-Startups/photon-mountain/blob/main/LICENSING.md) | `CC0 1.0`, `0BSD`, `ODbL 1.0`, and third-party license exceptions |

## 🤝 Attribution & Region Games Sync

> Built jointly by Colorado Startups and Colorado Compute.

| Metric | State | Tracker |
| --- | --- | --- |
| Region Games Hub | `Photon Mountain` ranked live `#1` of `6` on `coloradostartups.org` (`website#234`, `ce462ef`) | [`Project #7`](https://github.com/orgs/Colorado-Startups/projects/7) |
| Co-Brand & Site | `photonmountain.co` synchronized with `/regions/photon-mountain/` | [Issues](https://github.com/Colorado-Startups/photon-mountain/issues) |
