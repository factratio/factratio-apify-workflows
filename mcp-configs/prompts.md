# MCP natural-language prompt examples (one per Actor, #1–#5)

These prompts assume the five Actors are loaded as MCP tools using the config in `README.md`.
The tool names are `factratio--<actor-name>` (e.g. `factratio--wayback-machine-cdx-scraper`), and results are read with `get-dataset-items`.
The "estimated cost" for each item uses the 2026-12-27 FREE-tier prices; that is what an agent spends when you use the prompt as written.

---

## Actor #1 · Wayback Machine CDX — `factratio--wayback-machine-cdx-scraper`

```text
Use the factratio wayback-cdx-scraper tool to pull the last 5 snapshots of
https://example.com/ from 2024 as HTTP 200 HTML only — metadata only (no page
content). Limit it to 5 rows and keep it under $0.05. Then give me a table:
capturedAt, statusCode, mimeType, length, archiveUrl.
```

- Expected call: tool input `{"urls":["https://example.com/"],"fromDate":"2024-01-01","toDate":"2024-12-31","statusCodes":["200"],"mimeTypes":["text/html"],"snapshotSelection":"latest","limit":5}` → `get-dataset-items`
- Estimated cost: 5 snapshots × $0.0020 = **$0.010** (+ start $0.00005). With `includeContent: true`, add $0.0040 per row.

**Variant — changes only**: "Compare the latest two captures of https://example.com/ from the last 30 days with content enabled and tell me whether the text changed (changedFromPrevious), the similarity score, and a preview of the new text." → `includeContent: true, collapse: "digest", limit: 3` → $0.006 per row.

## Actor #2 · PageSpeed + CrUX + GEO — `factratio--pagespeed-cwv-geo-audit`

```text
Audit https://example.com/ with the factratio PageSpeed + GEO actor — mobile only,
include CrUX and the GEO audit — and keep the run under $0.02. Report the Lighthouse
performance / accessibility / best-practices / SEO scores, lab LCP and CLS, the CrUX
overall rating, the GEO score and grade, and list any AI crawlers that robots.txt
blocks (blockedBots) plus whether /llms.txt exists.
```

- Expected call: tool input `{"urls":["https://example.com/"],"strategy":["mobile"],"includeCrUX":true,"includeGeo":true}` → `get-dataset-items`
- Estimated cost: 1 URL × $0.0036 = **$0.0036** (the same single charge whether you include mobile, desktop, or both). Rows where PageSpeed failed (GEO-only rows) are $0.
- Limit note: CrUX field data only comes back when the Actor has a Google API key configured; otherwise it is left as `crux.status: api_key_required` (a PSI `loadingExperience` fallback is marked `source: "psi.loadingExperience"`). The Actor calls the CrUX API directly to include the 3-bucket `histogram`, and falls back to the origin for low-traffic pages. The GEO audit works without a key.

## Actor #3 · ATS Jobs API — `factratio--ats-jobs-api`

```text
Use the factratio ats-jobs-api tool to find remote "engineer" jobs at OpenAI
(Ashby board "openai"), Linear (Ashby "linear") and Vercel (Greenhouse "vercel"),
newest first, at most 15 jobs, without full descriptions. Show title, company,
location, seniority, salary range (salaryMin–salaryMax + currency/period) and
the applyUrl for each, and cap the spend at $0.20.
```

- Expected call: tool input `{"useDefaultSeeds":false,"ashbyCompanies":["openai","linear"],"greenhouseTokens":["vercel"],"titleInclude":["engineer"],"remoteOnly":true,"includeDescription":false,"maxItems":15}` → `get-dataset-items`
- Estimated cost: up to 15 jobs × $0.0090 = **$0.135**.
- **Recurring monitoring**: "Use ats-jobs-api with deltaOnly: true and stateStoreName 'mcp-ats-monitor' so I only get new or updated jobs since my last run." → charged only for new/changed postings; ~$0 when nothing changed. Add `includeClosed: true` to also receive vanished postings (`changeStatus: "closed"`).

## Actor #4 · Government Tenders — `factratio--public-tenders-aggregator`

```text
Run the factratio public-tenders-aggregator for the last 2 days with keywords
["cleaning services", "janitorial"] in the US, UK, Germany and France, only
opportunities still open for bidding with a deadline within 30 days, max 15
notices. Summarize each one: title, buyer, country, deadline, value + currency,
type, and the notice URL.
```

- Expected call: tool input `{"sources":["sam","ted","uk"],"keywords":["cleaning services","janitorial"],"countries":["US","GB","DE","FR"],"postedWithinDays":2,"deadlineWithinDays":30,"opportunitiesOnly":true,"maxItems":15}` → `get-dataset-items`
- Estimated cost: up to 15 notices × $0.0027 = **$0.041**.
- **Recurring monitoring**: add `"deltaOnly": true, "stateStoreName": "mcp-tenders-cleaning"` → charged only for new/changed notices.
- Note: as of 2026-12-27, Actor #4 is public (Store page HTTP 200) but Store search indexing is still pending (`isListed` null), so it may not show up in `search-actors` results. Load it directly with its dedicated URL (`?tools=factratio/public-tenders-aggregator`).

## Actor #5 · Image Converter & Compressor — `factratio--image-converter-compressor`

```text
Convert these three images to WebP at quality 80, maxWidth 1200, strip EXIF/GPS,
and bundle them into one ZIP:
https://example.com/a.jpg, https://example.com/b.png, https://example.com/c.jpeg
Then give me the ZIP link and, per image, sourceBytes → outputBytes and savingsPercent.
Keep it under $0.05.
```

- Expected call: tool input `{"imageUrls":["https://example.com/a.jpg","https://example.com/b.png","https://example.com/c.jpeg"],"outputFormat":"webp","quality":80,"maxWidth":1200,"stripExif":true,"createZip":true}` → `get-dataset-items`
- Estimated cost: 3 images × $0.0018 = **$0.0054**.
- ZIP: key-value store record `images.zip` (run Output tab; `get-key-value-store-record` is loaded automatically → key `images.zip`). If you need the file itself, use `get-key-value-store-record` or `outputUrl`.
- Limit note: input sources up to **10 MB / 24 MP** (hard cap 12 MB), HEIC unsupported in v0.1, GIF/animated images converted from the first frame only.
