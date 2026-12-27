# factratio-apify-workflows

Free, importable **n8n workflow templates**, a **Make.com guide**, **MCP configs** and copy-paste curl examples for the five [factratio](https://apify.com/factratio) Actors on Apify.

No community nodes required — the n8n workflows use only n8n core nodes (Schedule Trigger, HTTP Request, Code, Google Sheets, Gmail) and call Apify's synchronous `run-sync-get-dataset-items` endpoint. Replace `<APIFY_API_TOKEN>` and you are done.

> Built and maintained by factratio. The workflows, guides and configs are free (MIT). The Actors they call are pay-per-event on Apify — exact FREE-tier prices are listed below, and every failed or 0-result run is free.

## What's inside

```
README.md                          this file — Actors, prices, curl quick start, limits
LICENSE                            MIT
n8n/
  01-wayback-change-monitor.json   weekly  → latest 3 unique-content Wayback snapshots → alert when the text changed this week (Slack / Gmail)
  02-psi-geo-weekly-audit.json     weekly  → PageSpeed + CrUX + GEO audit → Google Sheets → Slack summary
  03-ats-new-jobs-alert.json       daily   → ATS Jobs API (deltaOnly) → new job postings → Slack + webhook
  README.md                        import steps, placeholders, input-field cross-check, troubleshooting (Korean)
make-guide.md                      step-by-step Make.com setup with the official Apify app modules (Korean)
mcp-configs/
  README.md                        per-client file paths, auth, cost notes (Korean)
  prompts.md                       five ready-to-use agent prompts, one per Actor (Korean)
  generic-remote.json              remote MCP (Streamable HTTP) + OAuth
  remote-bearer-token.json         remote MCP + Authorization: Bearer <APIFY_TOKEN>
  cursor.json                      Cursor (~/.cursor/mcp.json) — OAuth
  windsurf.json                    Windsurf — serverUrl + Bearer
  vscode.json                      VS Code (.vscode/mcp.json) — servers + type http + token prompt
  claude-desktop.json              Claude Desktop (local stdio, npx @apify/actors-mcp-server)
  local-stdio.json                 local stdio config for any npx-capable client
```

The workflow JSON, config files and commands work as-is. The four per-channel guides (`n8n/README.md`, `make-guide.md`, `mcp-configs/README.md`, `mcp-configs/prompts.md`) are written in Korean — everything you need for a first run is also on this page.

Each workflow file is complete — in n8n: **Workflows → ⋯ → Import from File…** (or copy the JSON and paste it on the canvas). All three import as `active: false`; run one manually with a small input first.

## The Actors

| # | Actor | Actor ID | Store status | Price (FREE tier) | What it does |
|---|---|---|---|---|---|
| 1 | [`factratio/wayback-machine-cdx-scraper`](https://apify.com/factratio/wayback-machine-cdx-scraper) | `ecnF7C7UA1N7Rwq8L` | public · listed (v0.1.4) | `snapshot` $0.0020 · `snapshot-content` $0.0040 | Internet Archive CDX API snapshots — date, status, MIME, optional text + change summary |
| 2 | [`factratio/pagespeed-cwv-geo-audit`](https://apify.com/factratio/pagespeed-cwv-geo-audit) | `OcjxJSj1YXGhbAMAB` | public · listed (v0.1.5) | `audit` $0.0036 per URL | PageSpeed Insights (mobile + desktop) + CrUX (direct CrUX API, 3-bucket histogram, page→origin fallback, optional 25-week history) + robots.txt AI-crawler / llms.txt / JSON-LD (GEO) audit |
| 3 | [`factratio/ats-jobs-api`](https://apify.com/factratio/ats-jobs-api) | `GY3aZbKRQ7WI5v58F` | public · Store search indexing pending (v0.2.4) | `job` $0.0090 | Jobs from **13 ATS** public job-board feeds (Greenhouse, Lever, Ashby +10), **148 verified seed boards**, `deltaOnly` + closed detection; `maxItems` default 500 with a **prefill of 10** (10-job sample = $0.09) |
| 4 | [`factratio/public-tenders-aggregator`](https://apify.com/factratio/public-tenders-aggregator) | `iBidoLiKY78FmaCuc` | public · Store search indexing pending (v0.1.2) | `notice` $0.0027 | US SAM.gov + EU TED + UK Contracts Finder tenders in one schema, `deltaOnly` |
| 5 | [`factratio/image-converter-compressor`](https://apify.com/factratio/image-converter-compressor) | `mR4OyGenxCTnLFPOy` | public · listed (v0.1.4) | `image` $0.0018 | Bulk convert/compress/resize images from URLs → WebP/AVIF/JPEG/PNG, strip EXIF/GPS, ZIP; sources up to **10 MB / 24 MP** (hard cap 12 MB), default run memory **2048 MB** |

All five Store pages are public and return HTTP 200 (checked 2026-12-27). Actors **#3** and **#4** are live and callable by Actor ID, Store URL or MCP URL, but they are not yet indexed in Apify Store search (Store listing pending).

All five also add Apify's `apify-actor-start` event ($0.00005 per GB of memory, minimum one event; e.g. #5 at 2048 MB = 2 events = $0.00010). Unchanged jobs/notices in `deltaOnly` mode, filtered rows, failed downloads and 0-result runs are not charged. Paid Apify plans get lower unit prices (for example #3: BRONZE $0.0075 · SILVER $0.0060 · GOLD $0.0040; #5: BRONZE $0.0013 · SILVER $0.0010 · GOLD $0.0008).

### Latest specs (2026-12-27)

- **#2 `pagespeed-cwv-geo-audit` v0.1.5** — calls the Chrome UX Report API directly and returns the **3-bucket `histogram`** for each metric (`crux.histogram.lcp|inp|cls|fcp|ttfb`), falls back from the page URL to the **origin** when a page has too little traffic, and adds the optional 25-week **CrUX History** (`includeCrUXHistory: true`). If only PSI field data is available it is used as a labelled fallback (`source: "psi.loadingExperience"`).
- **#3 `ats-jobs-api` v0.2.4** — **13 ATS** (11 JSON feeds: Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Recruitee, Teamtailor, Breezy HR, Pinpoint, BambooHR, Rippling; 2 official XML feeds: Personio, JazzHR), **148 verified seed boards** (~21,800 open jobs in one full scan on 2026-12-27), `changeStatus: new / updated / closed`, `maxItems` default 500 and **prefill 10**.
- **#5 `image-converter-compressor` v0.1.4** — `maxInputMb` default **10** (hard cap 12), `maxPixels` default **24 MP** (24,000,000), default run memory **2048 MB** (a 24 MP batch peaks around 1.1–1.3 GiB — do not lower it to 512 MB).

## Use one from an AI agent (MCP)

Every Actor works as a tool on Apify's hosted MCP server — list the Actor in the `tools` query parameter:

```
https://mcp.apify.com?tools=factratio/wayback-machine-cdx-scraper
https://mcp.apify.com?tools=factratio/pagespeed-cwv-geo-audit
https://mcp.apify.com?tools=factratio/ats-jobs-api
https://mcp.apify.com?tools=factratio/public-tenders-aggregator
https://mcp.apify.com?tools=factratio/image-converter-compressor
```

Each becomes a tool named `factratio--<actor-name>` (e.g. `factratio--ats-jobs-api`). OAuth sign-in happens in the browser on first connect; bearer-token and local stdio (`npx @apify/actors-mcp-server`) variants are also supported.

Ready-made config files for Cursor, Windsurf, VS Code, Claude Desktop and generic remote/local MCP clients are in [`mcp-configs/`](mcp-configs/), with one prompt example per Actor in [`mcp-configs/prompts.md`](mcp-configs/prompts.md). Tip: on `call-actor`, set `callOptions.maxTotalChargeUsd` (e.g. `{"maxTotalChargeUsd": 0.5}`) to cap spend — putting a limit inside the Actor input does not cap the charge.

## Use one from Make.com

Prefer no-code? [`make-guide.md`](make-guide.md) walks through the official Apify app modules in Make (`Run an Actor` → `Get Dataset Items`, `Watch Actor Runs` for long runs; synchronous runs time out after 120 s) with copy-paste Input JSON and monthly cost tables for all five Actors.

## n8n workflow templates

| File | Schedule | Actor | What it does |
|---|---|---|---|
| [`n8n/01-wayback-change-monitor.json`](n8n/01-wayback-change-monitor.json) | weekly (Mon 09:00) | Wayback CDX | Keeps only snapshots captured in the last 7 days whose text changed (`changedFromPrevious === true`), then alerts on Slack / Gmail |
| [`n8n/02-psi-geo-weekly-audit.json`](n8n/02-psi-geo-weekly-audit.json) | weekly (Mon 08:00) | PageSpeed + CrUX + GEO | One row per URL × strategy → Google Sheets (21 columns) + Slack summary |
| [`n8n/03-ats-new-jobs-alert.json`](n8n/03-ats-new-jobs-alert.json) | daily (08:00) | ATS Jobs | `deltaOnly: true` → only new/updated postings → Slack + your webhook |

Import: **Workflows → ⋯ → Import from File…** Each workflow is a complete file. Placeholders to replace after import:

| Placeholder | Where | Replace with |
|---|---|---|
| `<APIFY_API_TOKEN>` | `token` query parameter of the Apify HTTP node | Apify Console → Settings → API & Integrations → API token (or move it to an HTTP Query Auth credential named `token`) |
| `<SLACK_WEBHOOK_URL>` | Slack alert HTTP node URL | Slack Incoming Webhook URL |
| `<YOUR_EMAIL@example.com>` | workflow 01 Gmail node `sendTo` | your address (pick your Gmail OAuth2 credential) |
| `<YOUR_GOOGLE_SHEET_ID>` | workflow 02 Google Sheets node `documentId` | spreadsheet ID; the tab is named `PageSpeed GEO` — the 21 header names must match exactly |
| `<YOUR_WEBHOOK_URL>` | workflow 03 webhook POST node | your endpoint (or delete the node) |

Details — field-by-field cross-check against each Actor's input schema, the n8n community node alternative (`@apify/n8n-nodes-apify`), troubleshooting and the exact Sheet columns — are in [`n8n/README.md`](n8n/README.md) (Korean).

## Quick start — curl

All Actors share the same call shape: `POST https://api.apify.com/v2/acts/<ACTOR_ID>/run-sync-get-dataset-items` with a JSON input body. The response is the dataset as a JSON array.

### 1 · Wayback CDX (change summary)

```bash
curl -s -X POST "https://api.apify.com/v2/acts/ecnF7C7UA1N7Rwq8L/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls":["https://example.com/"],"fromDate":"2024-01-01","statusCodes":["200"],"mimeTypes":["text/html"],"collapse":"digest","limit":5,"includeContent":true}'
```

### 2 · PageSpeed + CrUX + GEO

```bash
curl -s -X POST "https://api.apify.com/v2/acts/OcjxJSj1YXGhbAMAB/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls":["https://example.com/"],"strategy":["mobile","desktop"],"includeCrUX":true,"includeGeo":true}'
```

### 3 · ATS Jobs (deltaOnly)

```bash
curl -s -X POST "https://api.apify.com/v2/acts/GY3aZbKRQ7WI5v58F/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"useDefaultSeeds":false,"ashbyCompanies":["openai","linear"],"titleInclude":["engineer"],"deltaOnly":true,"stateStoreName":"my-jobs-monitor","maxItems":20}'
```

### 4 · Government Tenders (deltaOnly)

```bash
curl -s -X POST "https://api.apify.com/v2/acts/iBidoLiKY78FmaCuc/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"keywords":["cleaning services"],"countries":["US","GB","DE"],"postedWithinDays":2,"opportunitiesOnly":true,"deltaOnly":true,"stateStoreName":"my-tenders-monitor","maxItems":20}'
```

### 5 · Image converter

```bash
curl -s -X POST "https://api.apify.com/v2/acts/mR4OyGenxCTnLFPOy/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"imageUrls":["https://example.com/photo.jpg"],"outputFormat":"webp","quality":80,"maxWidth":1200,"stripExif":true,"createZip":true}'
```

The synchronous endpoint returns when the run finishes and times out after 300 seconds (HTTP 408). For longer runs use the async pattern: `POST /v2/acts/<ACTOR_ID>/runs`, poll `GET /v2/actor-runs/<runId>`, then `GET /v2/datasets/<datasetId>/items`. Each Actor's default run timeout is 300 s (#1–#2) or 600 s (#3–#5).

## Notes and limits

- **Stateful monitors need a stable `stateStoreName`.** With `deltaOnly: true` the Actor remembers delivered `jobKey`s / notice IDs in a named key-value store. Keep the same name between runs; use a different name per monitor; `resetState: true` starts over.
- **First delta run is a full run.** Everything is new on the first `deltaOnly` run, so cap it with `maxItems` and/or filters (`titleInclude`, `keywords`). For #3 the built-in seeds cover 148 boards — the 10-job sample prefill costs $0.09; after that, unchanged jobs are free.
- **Wayback change detection** compares each capture with the previous capture in the returned rows (`changedFromPrevious`, `textSimilarity`, `changePreview` need `includeContent: true`, which adds the `snapshot-content` event).
- **CrUX needs a Google API key** (Chrome UX Report API). The Actor calls the CrUX API directly because Google is discontinuing the CrUX section inside PSI responses. Without a key, CrUX rows carry `api_key_required` (PSI `loadingExperience` is used as a labelled fallback when available); the GEO audit still runs without any key. CrUX data only exists for popular pages — the Actor retries at origin level (`crux.scope: "origin"`). PageSpeed keyless calls share Google's global anonymous quota (often HTTP 429), so a free Google Cloud API key is recommended.
- **ATS coverage is 13 ATS** read from official public feeds (no Workday/iCIMS): Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Recruitee, Teamtailor, Breezy HR, Pinpoint, BambooHR, Rippling (JSON) + Personio, JazzHR (XML). Breezy's list feed does not include descriptions. A full 148-board scan takes ~112 s.
- **Tenders**: the SAM.gov daily CSV is a daily snapshot (~04:30 UTC); EU TED and UK Contracts Finder are live. `value` is only published for some notices (`null` means "not published by this source").
- **Images**: sources up to 10 MB and 24 MP (hard cap 12 MB; larger images are rejected as `TOO_LARGE` / `TOO_MANY_PIXELS` and are free), HEIC not supported in v0.1, animated GIF/WebP converted from the first frame. Default run memory is 2048 MB.
- **Prices and versions here** were read from the Apify API on 2026-12-27. Check the Store pages for current pricing and paid-tier discounts.

## License

[MIT](LICENSE) — use, modify and share the workflow JSON, guides and configs freely. The Actors themselves are commercial Apify Actors.
