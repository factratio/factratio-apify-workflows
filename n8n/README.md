# n8n workflows — factratio Apify Actors (4 workflows)

Four workflow JSON files you can **import into n8n as-is** and use right away.
All of them use **only n8n core nodes** (Schedule Trigger · HTTP Request · Code · Google Sheets · Notion · Gmail · Sticky Note) — no community nodes to install, and they run on both n8n Cloud and self-hosted n8n (≥ 1.57). Each file carries an overview sticky note, section notes and a warning note, so it also follows the n8n Creator Hub template rules.

| File | Schedule | Actor | What it does |
|---|---|---|---|
| `01-wayback-change-monitor.json` | weekly (Mon 09:00) | `ecnF7C7UA1N7Rwq8L` Wayback CDX | Keeps only Wayback snapshots whose **text changed** in the last 7 days → Slack / Gmail alert |
| `02-psi-geo-weekly-audit.json` | weekly (Mon 08:00) | `OcjxJSj1YXGhbAMAB` PageSpeed + GEO | PageSpeed · CrUX · GEO scores per URL → append a Google Sheets row → Slack summary |
| `03-ats-new-jobs-alert.json` | daily (08:00) | `GY3aZbKRQ7WI5v58F` ATS Jobs | `deltaOnly: true` → **new/changed postings only** → Slack + your webhook POST |
| `04-public-tenders-digest.json` | daily (09:00) | `iBidoLiKY78FmaCuc` Public Tenders | `deltaOnly: true` → **new/changed notices only** → Google Sheets row per notice + Notion database page per notice |

Validation: **835 checks passed** on structure, Creator-Hub template rules, expressions and schema (0 failures), and **47 tests passed** on the Code node JavaScript logic (0 failures) — 2026-12-28. Details are in "7. Validation notes" at the end of this document.

---

## 1. Import

**n8n Cloud and self-hosted (same steps)**
1. Workflows → **⋯** (top right) → **Import from File…** → pick the JSON file
   (or copy the file contents and press `Ctrl+V` / `⌘+V` on the workflow canvas)
2. Each workflow arrives as `active: false` (it won't run on its own). Run it once manually with **Execute workflow** to check it, then switch it on.

## 2. What to change after import (placeholders)

| placeholder | Where | Replace with |
|---|---|---|
| Apify token (credential, not a placeholder) | `Apify – …` HTTP Request node → **Authentication → Generic Credential Type → Query Auth** | Create an HTTP Query Auth credential: query parameter name `token`, value = your API token from Apify Console → Settings → API & Integrations. **No token is stored in the JSON files** — the `token` query parameter was removed from every workflow on purpose. |
| `<SLACK_WEBHOOK_URL>` | URL of the Slack alert HTTP node (01, 02, 03) | Slack Incoming Webhook URL (`https://hooks.slack.com/services/...`) |
| `<YOUR_EMAIL@example.com>` | `sendTo` on the workflow 01 Gmail node + Gmail credential | Your recipient address. Re-select your Gmail OAuth2 credential in the Gmail node |
| `<YOUR_GOOGLE_SHEET_ID>` | workflow 02 Google Sheets node (`PageSpeed GEO` tab, 21 columns) and workflow 04 Google Sheets node (`Tenders` tab, 14 columns) | Spreadsheet ID (the `/d/<ID>/` part of the URL). Also select your Google Sheets OAuth2 credential on the node. Tab names can be changed to whatever you like |
| `<YOUR_NOTION_DATABASE_ID>` | workflow 04 Notion node | Your Notion database ID. Select your Notion credential on the node; the database needs a title property + `Source`, `Buyer`, `Country`, `Deadline`, `Value`, `Reference` (text) and `Link` (URL) |
| `<YOUR_WEBHOOK_URL>` | URL of the workflow 03 Webhook POST node | Your endpoint for the new-posting JSON (delete the node if you don't use it) |

Slack and webhook URLs can be moved to credentials the same way (Generic Credential Type → Header Auth).

**Delete the output nodes you don't use**: workflow 01 ships wired to both Slack and Gmail, workflow 03 to both Slack and Webhook, and workflow 04 to both Google Sheets and Notion — keep only the ones you want (when the Code node returns `[]`, nothing downstream runs).

## 3. How the Apify call is made (why it looks like this)

All four workflows call the **synchronous run + return dataset** endpoint directly from an HTTP Request node:

```
POST https://api.apify.com/v2/acts/{ACTOR_ID}/run-sync-get-dataset-items?clean=true&format=json
Content-Type: application/json
Authentication: Generic Credential Type → Query Auth (query parameter: token = your Apify API token)

{ …Actor input JSON… }
```

- The response (the dataset items as a JSON array) becomes the **item of the very next node** — no separate Run → poll → Get dataset three-step.
- Per Apify's official docs, this endpoint returns **408 once a run exceeds 300 seconds** (`docs.apify.com/api/v2/actor-run-sync-get-dataset-items-post`). Every workflow's input is tuned to finish within 300 s (measured: workflow 01, 1 URL / 25 rows in 8.2 s; workflow 02, 1 URL / 2 rows in 5.1–10.4 s → ~30–60 s expected for 20 URLs; workflow 03, full 148-board scan ~112 s; workflow 04's Actor with 3 sources / 8 notices in 5.0 s on 2026-12-28 → ~10–30 s expected for 50 notices).
- If the response is an empty array (`[]`), n8n emits 0 items and the **next node doesn't run** — that is how "no change → no alert" is implemented. A 4xx/5xx (bad token, 408, etc.) shows up as a node error.
- Input values sit inside each HTTP node's **JSON body expression**, using the real Actor input schema field names (the table below is the verification result).

### Input-field cross-check (against each Actor's `.actor/input_schema.json`, 2026-12-28)

| workflow | Actor ID | jsonBody fields (all confirmed present in the schema) |
|---|---|---|
| 01 | `ecnF7C7UA1N7Rwq8L` | `urls`, `statusCodes`, `mimeTypes`, `collapse`, `snapshotSelection`, `limit`, `includeContent` |
| 02 | `OcjxJSj1YXGhbAMAB` | `urls`, `strategy`, `includeCrUX`, `includeGeo`, `newOnly`, `maxUrls`, `maxChargeUsd`, `concurrency` |
| 03 | `GY3aZbKRQ7WI5v58F` | `useDefaultSeeds`, `deltaOnly`, `stateStoreName`, `titleInclude`, `remoteOnly`, `includeClosed`, `includeDescription`, `parseSalaryFromDescription`, `maxItems`, `maxConcurrency` |
| 04 | `iBidoLiKY78FmaCuc` | `sources`, `keywords`, `countries`, `postedWithinDays`, `opportunitiesOnly`, `deltaOnly`, `stateStoreName`, `includeDescription`, `maxItems` |

Each sample input also passed **JSON Schema (jsonschema) validation** against that Actor's `input_schema.json` (including integer ranges and enums).
Every output field the Code nodes read was checked against `dataset_schema.json` and the Actor source (workflow 01: 9 fields · workflow 02: 21 · workflow 03: 16 · workflow 04: 15).

## 4. Notes per workflow

### 01 · Wayback Machine change monitor (weekly) — `01-wayback-change-monitor.json`
- Flow: `Weekly trigger` → `Apify – Wayback CDX scan` → `Keep changed captures` (Code) → `Slack alert` + `Email alert (Gmail)`.
- Input: `urls` (2 examples — **edit this**), `statusCodes ['200']`, `mimeTypes ['text/html']`, `collapse 'digest'`, `snapshotSelection 'latest'`, `limit 3`, `includeContent true`.
- Behaviour: for each URL it fetches the **3 latest snapshots whose content differs** (`collapse: digest`, latest-first selection → the Actor returns them in ascending time order). Each row's `changedFromPrevious` compares the text against the **previous capture** of the same page (however old that capture is — which is why there is no date window), so filtering in the Code node to **captures from the last 7 days + `changedFromPrevious === true`** alerts only when "a new content version appeared this week". No capture in the last 7 days → no alert.
- Ceiling: 1 URL = at most 3 captures × ($0.0020 `snapshot` + $0.0040 `snapshot-content`) = **$0.018/week** → 2 example URLs = **$0.036/week** (unchanged pages usually produce 1 capture = $0.006/week).
- If you want a date window, add `fromDate` — but remember that `changedFromPrevious` becomes `null` when there is no previous capture inside the window.
- To watch for deleted pages, run again with `statusCodes` set to `['404','410']` or add them to the list.

### 02 · PageSpeed + GEO weekly audit (PSI + CrUX + GEO Audit → Weekly Report / Slack) — `02-psi-geo-weekly-audit.json`
- Flow: `Weekly trigger` → `Apify – PageSpeed + GEO audit` → `Shape audit rows` (Code) → `Google Sheets – append rows` → `Build Slack summary` (Code) → `Slack report`.
- Input: `urls` (1 example), `strategy ['mobile','desktop']`, `includeCrUX true`, `includeGeo true`, `newOnly false`, `maxUrls 20`, `maxChargeUsd 1` (safety cap), `concurrency 4`.
- **The Google Sheets header row (row 1) must match the column names below exactly** for `autoMapInputData` to line up:
  `date`, `url`, `strategy`, `psi_status`, `performance`, `accessibility`, `best_practices`, `seo`, `lcp_ms`, `cls`, `tbt_ms`, `crux_rating`, `crux_lcp_p75_ms`, `geo_score`, `geo_grade`, `ai_bots_blocked`, `llms_txt`, `top_issues`, `changed`, `performance_delta`, `charged`
- The sheet tab is named `PageSpeed GEO` by default — change `sheetName` on the node to your tab name, or create a tab with that name in the sheet.
- Cost: one `audit` per URL (mobile + desktop included) = **$0.0036**. 10 URLs = $0.036/week, 50 URLs = $0.18/week. Rows where PageSpeed failed (GEO-only rows) are free.

### 03 · ATS Jobs — new postings alert (daily) — `03-ats-new-jobs-alert.json`
- Flow: `Daily trigger` → `Apify – ATS Jobs delta` → `Format new jobs` (Code) → `Slack alert` + `Webhook POST`.
- Input: `useDefaultSeeds true` (148 seed boards · 13 ATS), `deltaOnly true`, `stateStoreName 'ats-jobs-daily-monitor'`, `titleInclude []`, `remoteOnly false`, `includeClosed false`, `includeDescription false`, `parseSalaryFromDescription true`, `maxItems 50`, `maxConcurrency 4`.
- `stateStoreName` (a named key-value store) remembers the delta state — keep the **same name on every run**, and use a different name per monitor. To start over from scratch, set `resetState: true` once.
- **First-run caution**: on the first run every posting is "new", so it delivers and charges for up to `maxItems` (50) — $0.009 each → up to **$0.45**. Start with a filter such as `titleInclude: ['engineer']` or a lower `maxItems: 25`. Later runs are charged only for new/changed postings, and a run with no changes costs ~$0.
- With `includeClosed: true`, vanished postings (`changeStatus: 'closed'`) also arrive as event rows (the Code node leaves `closed` out of the message).
- A full 148-board delta scan measures ~112 s (per the README) — inside the 300 s sync limit.

### 04 · Public Tenders — daily digest to Google Sheets + Notion — `04-public-tenders-digest.json`
- Flow: `Daily trigger – 09:00` → `Apify – Public Tenders delta` → `Shape tender rows` (Code) → `Google Sheets – append notices` **and** `Notion – create tender page` (delete the one you don't use).
- Input: `sources ['sam','ted','uk']`, `keywords []` (**edit this** — e.g. `['cleaning services']`), `countries []`, `postedWithinDays 3`, `opportunitiesOnly true`, `deltaOnly true`, `stateStoreName 'public-tenders-daily-monitor'`, `includeDescription false`, `maxItems 50`.
- `deltaOnly: true` + `stateStoreName` (a named key-value store) means each run returns only notices that are new or changed since the previous run. Keep the **same name on every run**, use a different name per monitor, and set `resetState: true` once to start over.
- **First-run caution**: on the first run every matching notice is "new", so up to `maxItems` (50) notices are delivered — $0.0027 each → up to **$0.135**. Add a `keywords` filter or lower `maxItems` first. Later runs are charged only for new/changed notices, and a run with no changes costs ~$0. The shared `apify-actor-start` event adds $0.00005 (1 event at the default 512 MB).
- **The Google Sheets header row (row 1) must match the column names below exactly** for `autoMapInputData` to line up (tab `Tenders`):
  `date`, `source`, `country`, `notice_type`, `title`, `buyer`, `deadline`, `value`, `currency`, `contact_email`, `reference`, `url`, `is_new`, `notice_id`
  (`date` = posted date, `deadline` = deadline date (first 10 chars), `is_new` = `yes`/`no`, `notice_id` = `<source>:<noticeId>`.)
- **Notion**: map the node to your database (replace `<YOUR_NOTION_DATABASE_ID>` and select your Notion credential). The database needs a title property (the page title = notice title) plus these properties, whose names must match the node's mapping:
  `Source` · `Buyer` · `Country` · `Deadline` · `Value` · `Reference` (rich text) and `Link` (URL).
- Cost: $0.0027 per delivered notice. 50 notices = $0.135; 10 notices = $0.027. Unchanged notices in `deltaOnly` mode and filtered-out notices are free.
- The Actor reads three official public feeds directly — SAM.gov Contract Opportunities CSV, EU TED Search API v3 and UK Contracts Finder API v2 — no login, cookies, proxy or API key.

## 5. Alternative: Apify's official community node (`@apify/n8n-nodes-apify`)

On n8n Cloud, search "Apify" in the canvas node panel → **Install node**; on self-hosted, go to Settings → Community Nodes → `@apify/n8n-nodes-apify`.
Credentials: **Apify API** (API key, cloud or self-hosted) or **Apify OAuth2 API** (n8n Cloud only).

| Node in this template | Replaced by the Apify node |
|---|---|
| `HTTP Request` (run-sync-get-dataset-items) | **Actors → Run and Get Dataset** (runs an Actor, waits for it to finish, returns the dataset items) — paste the input JSON into `Custom input` |
| (split) | **Actors → Run** → **Datasets → Get Items** (`defaultDatasetId`) |

The community node is convenient but needs an install, and "Run and Get Dataset" uses the same synchronous endpoint underneath (node docs: Apify waits up to 300 seconds for the Actor response). This template sticks to core nodes so it can be **imported and run with no installation**.

## 6. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `401` / `token is not valid` | The Query Auth credential is not selected on the `Apify – …` HTTP node, or its query parameter name is not `token`, or the token has leading/trailing whitespace |
| `408 run-timeout-exceeded` | Over 300 seconds — reduce `urls`/`maxUrls`/`maxItems` or narrow `postedWithinDays`. For workflow 03, use fewer boards or the async pattern (Run + poll) |
| Run succeeds but no alert arrives | The Code node returned `[]` (no changes / no new postings / no new notices) — this is expected. Check the number of items returned by the HTTP node in the run log |
| Workflow 02 / 04 Google Sheets node can't map columns | The header names in row 1 don't match the field names the Code node emits (must match including case) |
| Workflow 04 Notion node: `validation_error` / property not found | The database is missing one of the properties or uses a different name / type — see the list in section 4 (workflow 04) |
| The schedule fires at an odd hour | Schedules use the n8n instance timezone. Check the workflow's Settings → Timezone |
| Slack returns 400 | The URL is not an Incoming Webhook URL, or the channel was deleted |

## 7. Validation notes

Before release, these templates were checked programmatically as follows (2026-12-28).

- **835 checks · 0 failures** on structure, Creator-Hub template rules, expressions and schema: JSON syntax (all 11 JSON files in the repo parse) · required top-level keys · node type/typeVersion allow-list (incl. Notion 2.2) · unique names/IDs · connection targets exist · trigger reachability · sticky notes disconnected · one yellow overview note (100–300 words, `### How it works` / `### Setup` / `### Customization`, top-left) · section notes < 50 words · warning note < 50 words · no sticky overlap · `={{ … }}` expressions parse as JS · Code node JS parses (wrapped in a function) · ES2017-safe (no optional chaining / nullish coalescing) · Actor IDs match · Query Auth credential (no `token` query parameter) · input fields cross-checked against the schema · sample inputs validated with jsonschema · output fields cross-checked against dataset_schema · 04: code row keys == 14 sheet columns == Notion `$json` references · no personal data or real tokens leaked · no `<APIFY_API_TOKEN>` placeholder left.
  Per workflow: 01 → 170 checks · 02 → 218 · 03 → 191 · 04 → 256.
- **47 tests · 0 failures** running the Code node logic: the original 20-test suite (01: changed / unchanged / outside 7 days / first capture; 02: mobile, desktop and PSI-failure rows; 03: new / updated / closed + 25 items) re-run against the current files, plus **27 tests for workflow 04** fed with the 8 real notices returned by the published Task Example run on 2026-12-28 (row shape, 14 columns, date/deadline slicing, `notice_id`, numeric value + currency, empty value, null dates, missing noticeId/title filtered out, empty input → `[]`, and every Notion property expression evaluated).
- Import and execution in a real n8n instance have not been verified yet — check your first run yourself with a small input.
