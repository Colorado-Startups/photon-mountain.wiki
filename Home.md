<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0/dist/crests/photon-mountain-512.png" alt="Photon Mountain crest: a dragon" width="96">

# Photon Mountain Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFF9E6","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  DATA["site/src/data + corridor.geojson"] --> ASTRO["Astro 7 static site + Worker /mcp"]
  CS["coloradostartups.org<br/>daily sync-cs-data.yml check"] -.-> DATA
  ASTRO --> CF["Cloudflare Workers Static Assets"]
  CF --> PM["photonmountain.co (HTTP/2 200)"]
  PM --> NET["#1 of 6 Colorado Startups Places"]
```

[![Map of Photon Mountain](https://coloradostartups.org/maps/photon-mountain.svg)](https://coloradostartups.org/regions/photon-mountain/)

## 📊 KPIs & Live Rank (`#1 of 6`)

| Metric | Value | Source |
|---|---|---|
| Live Domain | [`https://photonmountain.co`](https://photonmountain.co) (`HTTP/2 200`, `0` `noindex`) | Cloudflare Worker |
| Footprint & Loop | `99 sq mi` (`1.04x` SV, `25.4 mi` span, `10` roads: `CO-93 and Broadway · Pearl St · 28th St and US-36 · McCaslin Blvd and Indiana St · W 64th Ave and McIntyre St · CO-58 · I-70 · Brighton Blvd · Broadway · 6th Ave and US-6`) | `website#224` / `photon-mountain#143` |
| Soft `<= 8` Road Exception | Keeps `10` roads because Census TIGERweb `Indiana St` lines break in three places and routing east via `CO-72`/`Ward Rd` hits `104 sq mi` (`>= 100 sq mi`) | `website/data/geo/README.md` |
| Core Cities | `Boulder`, `Golden`, `Arvada`, `Denver` | `data/cs-regions.json` |
| 4-Way Tally | `85` Startups · `55` Investors · `32` Events · `249` Resources (`421` score) | Live `/data/cs-regions.json` |
| Corridor Coverage | `47` companies · `8` research anchors · `53` mapped sites | Live `photonmountain.co` |
| MCP & Discovery | [`photonmountain.co/mcp`](https://photonmountain.co/mcp) (11 tools), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt`, `/data/cs-regions.json` | `site/src/worker.ts` |

## 🧭 Architecture & DNS/Security Posture

| Control / Layer | State |
|---|---|
| Site & Worker | Astro 7 static assets + `site/src/worker.ts` (edge rate-limited `60 req/60s` via `MCP_LIMIT`) |
| Upstream Sync | `.github/workflows/sync-cs-data.yml` (daily check against `coloradostartups.org/data/regions.json`) |
| Zone & Edge | `$0` Free Cloudflare zone, RUM off, apex `photonmountain.co` (`0` `noindex`), `*.workers.dev` preview (`noindex`) |
| DNSSEC | `active` (`DS 2371 13 2` verified on `1.1.1.1`) |
| Mail Lockdown | Null MX `0 .`, SPF `-all`, strict DMARC, Null DKIM `*._domainkey` live |

## 🎯 Project Board (`#7`)

| Priority | Status | Items | Scope |
|---|---|---|---|
| `P1` | `Next` | [`#141`](https://github.com/Colorado-Startups/photon-mountain/issues/141) | Harden `allowedHostsFor` in `site/src/mcp/server.ts` |
| `P2` | `Next` | [`#142`](https://github.com/Colorado-Startups/photon-mountain/issues/142), [`#125`](https://github.com/Colorado-Startups/photon-mountain/issues/125), [`#126`](https://github.com/Colorado-Startups/photon-mountain/issues/126), [`#127`](https://github.com/Colorado-Startups/photon-mountain/issues/127) | `LICENSING.md` Gemini artwork row, crest/brand pin updates |
| `P3` | `Ideas` | [`#132`](https://github.com/Colorado-Startups/photon-mountain/issues/132), [`#122`](https://github.com/Colorado-Startups/photon-mountain/issues/122), [`#123`](https://github.com/Colorado-Startups/photon-mountain/issues/123), [`#124`](https://github.com/Colorado-Startups/photon-mountain/issues/124), [`#32`](https://github.com/Colorado-Startups/photon-mountain/issues/32) | FIBO 2.0 art sort, Summit Night / map shadow / collaboration line / map error-notice cleanups |
| `P0`/`P1`/`P2` | `Done` | [`#146`](https://github.com/Colorado-Startups/photon-mountain/pull/146) (closes `#144`), [`#143`](https://github.com/Colorado-Startups/photon-mountain/pull/143), [`#140`](https://github.com/Colorado-Startups/photon-mountain/pull/140), [`#139`](https://github.com/Colorado-Startups/photon-mountain/pull/139), [`#138`](https://github.com/Colorado-Startups/photon-mountain/issues/138), [`#137`](https://github.com/Colorado-Startups/photon-mountain/pull/137) | Live `/map/` `99 sq mi` / `10`-road sync (credit to `@Beehtrix`), `photonmountain.co` launch & W3B OSS parity |
| Board | Live | [`Project #7`](https://github.com/orgs/Colorado-Startups/projects/7) | Complete prioritized backlog (`36` items: `10` active above `26` `Done`, `P0..P3` ordered) |

## 🤝 Attribution & Region Games Sync

> Built jointly by Colorado Startups and Colorado Compute.

| Metric | State | Tracker |
| --- | --- | --- |
| Region Games Hub | `Photon Mountain` ranked live #1 to #6 on `coloradostartups.org` (`website#234`, `ce462ef`) | [`Project #7`](https://github.com/orgs/Colorado-Startups/projects/7) |
| Co-Brand & Site | `photonmountain.co` synchronized with `/regions/photon-mountain/` | [Issues](https://github.com/Colorado-Startups/photon-mountain/issues) |
