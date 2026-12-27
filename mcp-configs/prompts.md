# MCP 자연어 프롬프트 예시 (1~5호 각 1개)

아래 프롬프트는 `README.md`의 설정으로 Actor 5종을 MCP 도구로 로드한 상태를 가정합니다.
도구 이름은 `factratio--<actor-name>` (예: `factratio--wayback-machine-cdx-scraper`)이고, 결과는 `get-dataset-items`로 읽어 옵니다.
각 항목의 "예상 비용"은 2026-12-27 FREE 티어 단가 기준이며, 프롬프트를 그대로 쓰면 에이전트가 이 정도를 씁니다.

---

## 1호 · Wayback Machine CDX — `factratio--wayback-machine-cdx-scraper`

```text
Use the factratio wayback-cdx-scraper tool to pull the last 5 snapshots of
https://example.com/ from 2024 as HTTP 200 HTML only — metadata only (no page
content). Limit it to 5 rows and keep it under $0.05. Then give me a table:
capturedAt, statusCode, mimeType, length, archiveUrl.
```

- 기대 호출: 도구 input `{"urls":["https://example.com/"],"fromDate":"2024-01-01","toDate":"2024-12-31","statusCodes":["200"],"mimeTypes":["text/html"],"snapshotSelection":"latest","limit":5}` → `get-dataset-items`
- 예상 비용: 5 snapshots × $0.0020 = **$0.010** (+ start $0.00005). `includeContent: true`면 행당 +$0.0040.

**변형 — 바뀐 것만**: "Compare the latest two captures of https://example.com/ from the last 30 days with content enabled and tell me whether the text changed (changedFromPrevious), the similarity score, and a preview of the new text." → `includeContent: true, collapse: "digest", limit: 3` → 행당 $0.006.

## 2호 · PageSpeed + CrUX + GEO — `factratio--pagespeed-cwv-geo-audit`

```text
Audit https://example.com/ with the factratio PageSpeed + GEO actor — mobile only,
include CrUX and the GEO audit — and keep the run under $0.02. Report the Lighthouse
performance / accessibility / best-practices / SEO scores, lab LCP and CLS, the CrUX
overall rating, the GEO score and grade, and list any AI crawlers that robots.txt
blocks (blockedBots) plus whether /llms.txt exists.
```

- 기대 호출: 도구 input `{"urls":["https://example.com/"],"strategy":["mobile"],"includeCrUX":true,"includeGeo":true}` → `get-dataset-items`
- 예상 비용: 1 URL × $0.0036 = **$0.0036** (mobile+desktop 둘 다 넣어도 같은 1건). PageSpeed가 실패한 행(GEO만 나온 경우)은 $0.
- 한계 메모: CrUX 실사용 데이터는 Google API 키가 설정된 Actor에서만 나오고, 아니면 `crux.status: api_key_required`로 남습니다(PSI `loadingExperience` 폴백은 `source: "psi.loadingExperience"`로 표시). CrUX는 직접 CrUX API를 호출해 3-bucket `histogram`을 포함하고, 트래픽이 적은 페이지는 origin 단위로 폴백합니다. GEO 감사는 키 없이 동작합니다.

## 3호 · ATS Jobs API — `factratio--ats-jobs-api`

```text
Use the factratio ats-jobs-api tool to find remote "engineer" jobs at OpenAI
(Ashby board "openai"), Linear (Ashby "linear") and Vercel (Greenhouse "vercel"),
newest first, at most 15 jobs, without full descriptions. Show title, company,
location, seniority, salary range (salaryMin–salaryMax + currency/period) and
the applyUrl for each, and cap the spend at $0.20.
```

- 기대 호출: 도구 input `{"useDefaultSeeds":false,"ashbyCompanies":["openai","linear"],"greenhouseTokens":["vercel"],"titleInclude":["engineer"],"remoteOnly":true,"includeDescription":false,"maxItems":15}` → `get-dataset-items`
- 예상 비용: 최대 15 jobs × $0.0090 = **$0.135**.
- **되풀이 감시 모니터링**: "Use ats-jobs-api with deltaOnly: true and stateStoreName 'mcp-ats-monitor' so I only get new or updated jobs since my last run." → 새/변경 공고에만 과금, 변동 없으면 ~$0. `includeClosed: true`를 넣으면 사라진 공고(`changeStatus: "closed"`)도 받습니다.

## 4호 · Government Tenders — `factratio--public-tenders-aggregator`

```text
Run the factratio public-tenders-aggregator for the last 2 days with keywords
["cleaning services", "janitorial"] in the US, UK, Germany and France, only
opportunities still open for bidding with a deadline within 30 days, max 15
notices. Summarize each one: title, buyer, country, deadline, value + currency,
type, and the notice URL.
```

- 기대 호출: 도구 input `{"sources":["sam","ted","uk"],"keywords":["cleaning services","janitorial"],"countries":["US","GB","DE","FR"],"postedWithinDays":2,"deadlineWithinDays":30,"opportunitiesOnly":true,"maxItems":15}` → `get-dataset-items`
- 예상 비용: 최대 15 notices × $0.0027 = **$0.041**.
- **되풀이 모니터링**: `"deltaOnly": true, "stateStoreName": "mcp-tenders-cleaning"` 추가 → 새/변경 공고만 과금.
- 주의: 4호는 2026-12-27 현재 공개(Store 페이지 HTTP 200)지만 Store 검색 색인은 아직 대기 상태(`isListed` null) — `search-actors` 결과에 안 보일 수 있습니다. 전용 URL(`?tools=factratio/public-tenders-aggregator`)로 바로 로드하세요.

## 5호 · Image Converter & Compressor — `factratio--image-converter-compressor`

```text
Convert these three images to WebP at quality 80, maxWidth 1200, strip EXIF/GPS,
and bundle them into one ZIP:
https://example.com/a.jpg, https://example.com/b.png, https://example.com/c.jpeg
Then give me the ZIP link and, per image, sourceBytes → outputBytes and savingsPercent.
Keep it under $0.05.
```

- 기대 호출: 도구 input `{"imageUrls":["https://example.com/a.jpg","https://example.com/b.png","https://example.com/c.jpeg"],"outputFormat":"webp","quality":80,"maxWidth":1200,"stripExif":true,"createZip":true}` → `get-dataset-items`
- 예상 비용: 3 images × $0.0018 = **$0.0054**.
- ZIP: 키-값 스토어 레코드 `images.zip` (실행 Output 탭; `get-key-value-store-record`가 자동 로드되어 있음 → key `images.zip`). 파일 자체가 필요하면 `get-key-value-store-record` 또는 `outputUrl`을 쓰세요.
- 한계 메모: 입력 소스는 최대 **10MB / 24MP**(하드 캡 12MB), HEIC은 v0.1 미지원, GIF/애니메이션은 첫 프레임만 변환.
