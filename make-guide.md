# Make.com integration guide — factratio Apify Actors (#1–#5)

Who it's for: a step-by-step guide to running Actors #1–#5 in Make.com with the **official Apify app** (OAuth or API token connection) and sending the results to Google Sheets / Slack / Email or anywhere else.
Sources checked: `docs.apify.com/integrations/make`, `apps.make.com/apify` (Updated 27 May 2026), `www.make.com/en/integrations/apify` — checked 2026-12-27.

---

## 0. The five Actors (FREE-tier prices, read from the Apify API on 2026-12-27)

| # | Actor (`apify.com/factratio/…`) | Actor ID | Public status | Main event | Unit price | Runtime (measured) |
|---|---|---|---|---|---:|---|
| 1 | `wayback-machine-cdx-scraper` | `ecnF7C7UA1N7Rwq8L` | public · listed (v0.1.4) | `snapshot` / `snapshot-content` | $0.0020 / $0.0040 | example 1 URL, 25 rows **8.2 s** |
| 2 | `pagespeed-cwv-geo-audit` | `OcjxJSj1YXGhbAMAB` | public · listed (v0.1.5) | `audit` (per URL, mobile + desktop included) | $0.0036 | 1 URL, 2 rows **10.4 s** |
| 3 | `ats-jobs-api` | `GY3aZbKRQ7WI5v58F` | public · Store search indexing pending (v0.2.4) | `job` | $0.0090 | full 148-seed-board scan **~112 s** · a few boards take seconds |
| 4 | `public-tenders-aggregator` | `iBidoLiKY78FmaCuc` | public · Store search indexing pending (v0.1.2) | `notice` | $0.0027 | default run **8.6 s** |
| 5 | `image-converter-compressor` | `mR4OyGenxCTnLFPOy` | public · listed (v0.1.4) | `image` | $0.0018 | 2 icons 4.7 s · 10 MB / 24 MP × 10 images ~12–15 s (2048 MB) |
| — | shared by all | — | — | `apify-actor-start` | $0.00005 | — |

> As of 2026-12-27 all five are public (Store pages HTTP 200). Actor #3 `ats-jobs-api` (v0.2.4 — 13 ATS · 148 verified boards · automatic tags · `closed` detection) and Actor #4 `public-tenders-aggregator` (v0.1.2) are public, but Store search indexing is still pending (`isListed` null), so they may not show up in `search-actors` results — attach them by typing the Actor ID directly or by Store URL. Actor #5 is v0.1.4 (defaults: input **10 MB / 24 MP / 2048 MB**).

---

## 1. Connecting Apify in Make (common steps)

### 1-1. Connection
- Make canvas → Add a module → search **Apify** → pick the module you want → **Create a connection**
- Option A (recommended): **Connect with OAuth** (approve in the browser)
- Option B: **API token** — create a token in Apify Console → Settings → API & Integrations → paste it

### 1-2. Modules in the Apify app (per official docs)
| Type | Module | Purpose |
|---|---|---|
| Trigger | **Watch Actor Runs** | Starts the scenario when a run of the chosen Actor **finishes** (webhook) |
| Trigger | **Watch Task Runs** | Starts when a saved Task run finishes |
| Action | **Run an Actor** | Runs an Actor. Fields: Connection · Actor (ID/slug) · **Run synchronously** · **Input JSON** · Build · Timeout · Memory |
| Action | **Run a Task** | Runs a saved Task |
| Action | **Make an API Call** | Calls any Apify API endpoint with your Apify connection |
| Search | **Get Dataset Items** | Reads dataset items. Fields: Connection · Dataset ID · Data transformation (Clean/Simplified) · Format · Limit · Offset |

### 1-3. Two patterns — the **120-second synchronous limit** is the fork in the road
Per the Make app docs (apps.make.com/apify): **with Run synchronously = Yes the maximum wait is 120 seconds**. Beyond that, results don't come back complete (docs: "maximum timeout for the run is 120 seconds").

**Pattern A — synchronous (short runs: Actors #1 and #2, #4, small batches on #5, small board lists on #3)**
```
Schedule → Apify: Run an Actor [Run synchronously = Yes, paste Input JSON]
              → Apify: Get Dataset Items [Dataset ID = {{1.defaultDatasetId}}, Data transformation = Clean, Format = JSON]
              → Google Sheets: Add a Row / Bulk Add Rows  (or Slack / Email / Router)
```
- In `Get Dataset Items`, map the **Dataset ID** to the **`defaultDatasetId`** variable emitted by the previous `Run an Actor` module (`{{1.defaultDatasetId}}`).
- The **Limit** field on `Get Dataset Items` is the maximum number of items fetched per cycle — raise it if results look truncated (e.g. 500).
- If the variable list isn't visible after the first run, run the scenario once first as the docs recommend, then map again.

**Pattern B — asynchronous (long runs: all 148 boards on #3, large sitemaps on #2, 100+ images on #5)**
```
[Scenario 1] Schedule → Apify: Run an Actor [Run synchronously = No]   ← starts the run and ends immediately
[Scenario 2] Apify: Watch Actor Runs (pick the Actor) → Apify: Get Dataset Items → destination
            (recommended: put a filter between them so it continues only when Status is SUCCEEDED)
```
- Or run the Actor directly from an **Apify Console Schedule** and let Make handle only the results with **Watch Actor Runs** — the most robust combination.
- Map `defaultDatasetId` from the `Watch Actor Runs` output straight into `Get Dataset Items`.

**Pattern C — direct HTTP call (optional)**
With the Apify app's **Make an API Call** or the HTTP module:
```
POST https://api.apify.com/v2/acts/<ACTOR_ID>/run-sync-get-dataset-items
Header: Authorization: Bearer <APIFY_TOKEN>   (or ?token=<APIFY_TOKEN>)
Content-Type: application/json
Body: { …Input JSON… }
```
The response is the dataset items array (300-second limit — Apify docs). With an OAuth connection, `Make an API Call` doesn't need a token of its own.
Note: Make's **synchronous** limit (120 s) applies only to Pattern A. Pattern B (async trigger) and Apify Console schedules are the right way to run long jobs.

---

## 2. Actor #1 — Wayback Machine CDX (`ecnF7C7UA1N7Rwq8L`)

**Recommended**: once a week · Pattern A (synchronous). Example run 8 s.

**Input JSON** (paste as-is into the *Input JSON* field of Run an Actor)
```json
{
  "urls": ["https://example.com/", "https://www.wikipedia.org/"],
  "statusCodes": ["200"],
  "mimeTypes": ["text/html"],
  "collapse": "digest",
  "snapshotSelection": "latest",
  "limit": 3,
  "includeContent": true
}
```
- For each URL it fetches the **3 latest snapshots with different content**. `changedFromPrevious` (text comparison against the previous capture), `textSimilarity`, `changePreview` and `contentTitle` are filled **only when `includeContent: true`**.
- Why there is no date window (`fromDate`/`toDate`): if there is no previous capture inside the window, `changedFromPrevious` becomes `null`. Fetching the latest 3 without a window compares against the previous capture no matter how old it is.
- If you do want `fromDate`, e.g. `"fromDate": "{{formatDate(addDays(now; -14); \"YYYY-MM-DD\")}}"` (Make expression — today − 14 days). If the quotes get confusing, test with a fixed date string first.

**Output fields to map**: `url`, `capturedAt`, `contentTitle`, `changedFromPrevious`, `textSimilarity`, `addedChars`, `removedChars`, `changePreview`, `archiveUrl`, `statusCode`
**Example filter**: `changedFromPrevious = true` AND `capturedAt >= addDays(now; -7)` → Slack/Sheets. (If nothing matches, no alert.)

**Schedule · cost**: once a week.
| Setup | Max snapshots/week | Cost (week) | Monthly (×4.33) |
|---|---:|---:|---:|
| 5 URLs · limit 3 · includeContent **on** | 15 | 15 × ($0.0020+$0.0040) = **$0.09** | **≈ $0.39** |
| 5 URLs · limit 3 · includeContent **off** | 15 | 15 × $0.0020 = $0.03 | ≈ $0.13 |
| Measured in the Actor README: 1 URL, 25 rows (metadata only) | 25 | $0.05 | — |
> Unchanged pages usually yield only 1 snapshot ($0.006 per URL per week), so actual cost stays below the ceiling. A 0-row run costs $0 (+ start $0.00005).

---

## 3. Actor #2 — PageSpeed + CrUX + GEO Audit (`OcjxJSj1YXGhbAMAB`)

**Recommended**: once a week · Pattern A. Based on 1 URL in 10.4 s (2 rows).

**Input JSON**
```json
{
  "urls": ["https://example.com/"],
  "strategy": ["mobile", "desktop"],
  "includeCrUX": true,
  "includeGeo": true,
  "newOnly": false,
  "maxUrls": 20,
  "maxChargeUsd": 1,
  "concurrency": 4
}
```
- Sitemap batch: `"sitemapUrl": "https://example.com/sitemap.xml"` + `"maxUrls": 25`, `"strategy": ["mobile"]` (saves time).
- With `newOnly: true`, only URLs that **changed** since the previous run (key-value store) are charged and returned — good for a weekly monitor (the first run, however, is charged in full). In Make, `newOnly: true` with no changes yields 0 rows → the next module doesn't run.
- CrUX is left as `crux.status: api_key_required` unless a Google API key is attached to the Actor's environment, and the PSI fallback is used (the GEO audit works without a key).

**Output fields to map (row = URL × strategy)**: `url`, `strategy`, `auditedAt`, `psiStatus`, `scores.performance`, `scores.accessibility`, `scores.bestPractices`, `scores.seo`, `lab.lcpMs`, `lab.cls`, `lab.tbtMs`, `crux.overallRating`, `crux.lcpP75Ms`, `geo.score`, `geo.grade`, `geo.robots.blockedBots`, `geo.llmsTxt.exists`, `topIssues`, `diff.changed`, `diff.scoreDelta`, `billing.charged`

**Schedule · cost** — one URL = one `audit` **$0.0036** (mobile + desktop is a single charge).
| Schedule | URLs | Cost/run | Monthly |
|---|---:|---:|---:|
| Weekly | 10 | $0.036 | **≈ $0.16** |
| Weekly | 50 | $0.18 | ≈ $0.78 |
| Daily | 10 | $0.036 | ≈ $1.08 |
| Daily | 50 | $0.18 | ≈ $5.40 |
- Rows where PageSpeed failed (GEO-only rows) are $0.
- **Synchronous (120 s) limit caution**: 1 URL ≈ 5–10 s. With `concurrency: 4`, about 10–15 URLs is the safe range for Pattern A; anything larger (sitemap 25+) should use Pattern B (async). Run the Make scenario to see actual timing and decide.

---

## 4. Actor #3 — ATS Jobs API (`GY3aZbKRQ7WI5v58F`, v0.2.4)

**Recommended**: daily · `deltaOnly: true`. With a narrow board list use Pattern A; all 148 seed boards use **Pattern B (async)**.

**Input JSON (narrow version — synchronous OK)**
```json
{
  "useDefaultSeeds": false,
  "greenhouseTokens": ["airtable", "figma"],
  "ashbyCompanies": ["openai"],
  "titleInclude": ["engineer"],
  "deltaOnly": true,
  "stateStoreName": "make-ats-jobs-monitor",
  "includeClosed": false,
  "includeDescription": false,
  "parseSalaryFromDescription": true,
  "maxItems": 50,
  "maxConcurrency": 4
}
```
**Input JSON (all seeds — async recommended)**
```json
{
  "useDefaultSeeds": true,
  "titleInclude": ["engineer"],
  "deltaOnly": true,
  "stateStoreName": "make-ats-jobs-148-seeds",
  "includeClosed": false,
  "includeDescription": false,
  "maxItems": 50,
  "maxConcurrency": 4
}
```
- `stateStoreName` is a named key-value store that holds the delta state (delivered `jobKey`s and board snapshots) — the same name on every run, and a different name per monitor. To start over from scratch, set `resetState: true` once.
- `changeStatus` is `new` / `updated` / (`closed` when `includeClosed: true`). In `deltaOnly` mode only **new and updated** are delivered and charged; unchanged postings are $0.
- **First-run caution**: the first run is all new → charged for up to `maxItems` (50 items = **$0.45**). Narrow it with `titleInclude`, or start with `maxItems: 25`.

**Output fields to map**: `jobKey`, `changeStatus`, `title`, `company`, `ats`, `location`, `remote`, `seniority`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryAnnualMin`, `salaryAnnualMax`, `salaryText`, `techTags`, `applyUrl`, `publishedAt`

**Schedule · cost** — one `job` **$0.0090**.
| Scenario | New postings/day | Cost/day | Monthly |
|---|---:|---:|---:|
| First run (148 seeds · maxItems 50) | 50 | $0.45 | (one-time) |
| Daily · narrow filter (3–5 boards + `titleInclude: ["engineer"]`) | 5 | $0.045 | ≈ $1.35 |
| Daily · all seeds + engineer filter | 30 | $0.27 | ≈ $8.10 |
| A day with no changes | 0 | ~$0 (+ start) | — |
- A full 148-seed-board scan measures ~112 s — uncomfortably close to Make's 120 s synchronous limit. Run the full seed set with **Pattern B** (`Run synchronously = No` + `Watch Actor Runs` in Make, or an Apify Console Schedule). A narrow board list finishes in seconds and is fine with Pattern A.

---

## 5. Actor #4 — Government Tenders Aggregator (`iBidoLiKY78FmaCuc`)

**Recommended**: daily · `deltaOnly: true` · Pattern A (default run measured at 8.6 s). Store page is public (2026-12-27) · Store search indexing pending (`isListed` null) — type the Actor ID directly.

**Input JSON**
```json
{
  "sources": ["sam", "ted", "uk"],
  "keywords": ["cleaning services", "janitorial"],
  "countries": ["US", "GB", "DE", "FR"],
  "postedWithinDays": 2,
  "deadlineWithinDays": 30,
  "opportunitiesOnly": true,
  "deltaOnly": true,
  "stateStoreName": "make-tenders-cleaning",
  "maxItems": 50
}
```
- `keywords` matches when **any** keyword matches (case-insensitive). TED uses its official full-text search (language-independent); SAM and UK use substring / official keyword matching.
- `countries` takes ISO alpha-2/alpha-3 or `EU` (27 countries). `UK` is an alias for `GB`.
- `opportunitiesOnly: true` keeps only notices open for bidding (award and contract notices excluded).
- `deltaOnly: true` → compares against the `source:noticeId` keys remembered in `stateStoreName` and delivers only new/changed notices (`isNew`/`updated`); unchanged notices are $0. If you set `webhookUrl`/`webhookSecret`, the Actor can also POST a summary itself (optional).

**Output fields to map**: `source`, `noticeId`, `title`, `buyer`, `country`, `type`, `noticeType`, `postedDate`, `deadline`, `value`, `valueHigh`, `currency`, `codes.naics`, `codes.cpv`, `contactEmail`, `url`, `isNew`, `updated`

**Schedule · cost** — one `notice` **$0.0027**.
| Scenario | Notices/day | Cost/day | Monthly |
|---|---:|---:|---:|
| First run · 7-day window · keyword "cleaning" (measured in the Actor README: 427 notices) | 427 (one-time) | $1.15 | — |
| Daily delta · narrowed keywords · `maxItems 50` cap | ≤ 50 | ≤ $0.135 | **≤ ≈ $4.05** |
| Daily delta · 10 new notices | 10 | $0.027 | ≈ $0.81 |
| A day with no changes | 0 | ~$0 (+ start) | — |
- The first run is expensive, so start with **`postedWithinDays: 2` + `maxItems: 50`** to get a single day's worth, then continue with delta from the next day.

---

## 6. Actor #5 — Image Converter & Compressor (`mR4OyGenxCTnLFPOy`)

**Recommended**: Pattern B for large batches, Pattern A for small batches (≤ 50 images). v0.1.4 defaults: **input up to 10 MB (hard cap 12 MB) · max 24 MP · run memory 2048 MB**.

**Input JSON**
```json
{
  "imageUrls": [
    "https://example.com/photo-1.jpg",
    "https://example.com/photo-2.png"
  ],
  "outputFormat": "webp",
  "quality": 80,
  "maxWidth": 1200,
  "maxHeight": 0,
  "fit": "inside",
  "stripExif": true,
  "createZip": true,
  "maxImages": 50
}
```
- You can also pass a single image with `imageUrl` (a single URL string). `maxWidth`/`maxHeight` 0 = no limit; `fit` `cover`/`contain`/`fill` requires both width and height > 0.
- Oversized images are rejected as `TOO_LARGE` (over 10 MB) / `TOO_MANY_PIXELS` (over 24 MP) and are **not charged**.
- `createZip: true` → all converted files are bundled into the key-value store record **`images.zip`** (run Output tab / `defaultKeyValueStoreId`). To download the ZIP automatically in Make, add an HTTP module: `GET https://api.apify.com/v2/key-value-stores/{{defaultKeyValueStoreId}}/records/images.zip?token=…` (Parse response = No, follow redirects). Icons and individual files can also be fetched from each row's `outputUrl`.

**Output fields to map (row = 1 input URL)**: `inputUrl`, `status`, `errorType`, `sourceFormat`, `sourceBytes`, `sourceWidth`, `sourceHeight`, `outputFormat`, `outputBytes`, `outputWidth`, `outputHeight`, `savingsBytes`, `savingsPercent`, `hadExif`, `hadGps`, `exifRemoved`, `outputKey`, `outputUrl`, `billable`

**Schedule · cost** — one `image` **$0.0018** (failures, blocked URLs and oversized files are $0).
| Batch | Cost | Note |
|---|---:|---|
| 50 images | $0.09 | synchronous is fine (small–medium images) |
| 100 images | $0.18 | ~150 s at 10 MB / 24 MP → use **async** |
| 1,000 images | $1.80 | split into runs of the default `maxImages: 100` (watch the 600 s per-run timeout) |
- Measured: 10 images at 10 MB / 24 MP (2048 MB) take 12–15 s normally (occasionally 94 s). **Large batches: Pattern B**; small batches: Pattern A.
- `maxImages` defaults to 100, max 1,000. If you leave Make's Memory field empty, the Actor default (2048 MB) is used — don't lower it (a 24 MP batch runs out of memory at 512 MB).

---

## 7. General checklist

- [ ] An Apify connection (OAuth or API token) is created
- [ ] The **Actor** field of `Run an Actor` holds the Actor ID (e.g. `ecnF7C7UA1N7Rwq8L`) or slug — if the name doesn't show up, type the ID directly
- [ ] If `Run synchronously = Yes`, the input finishes within 120 seconds (see the "recommended pattern" above)
- [ ] `Get Dataset Items` is mapped to `defaultDatasetId` · Format = JSON · Data transformation = Clean
- [ ] The `deltaOnly` Actors (#3 and #4) use the **same `stateStoreName`** every time (a new name means starting from scratch)
- [ ] A filter (`changedFromPrevious`, `changeStatus`, `isNew`) drops 0-item runs before any alert
- [ ] The first run of each scenario uses a **small** input (low limit / maxItems) to check cost and timing
- [ ] Monthly cost: check actual usage in Apify Console → Billing (the tables above are upper-bound estimates at FREE-tier prices)
