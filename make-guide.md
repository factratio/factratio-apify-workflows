# Make.com 연동 가이드 — factratio Apify Actors (1~5호)

대상: Make.com에서 **Apify 공식 앱**(OAuth 또는 API 토큰 연결)으로 1~5호 Actor를 돌리고 결과를 Google Sheets / Slack / Email 등으로 보내는 단계별 가이드.
확인 출처: `docs.apify.com/integrations/make`, `apps.make.com/apify`(Updated 27 May 2026), `www.make.com/en/integrations/apify` — 2026-12-27 확인.

---

## 0. 대상 Actor 5종 (가격은 FREE 티어, 2026-12-27 Apify API 조회)

| # | Actor (`apify.com/factratio/…`) | Actor ID | 공개 상태 | 주 이벤트 | 단가 | 실행 시간(실측) |
|---|---|---|---|---|---:|---|
| 1 | `wayback-machine-cdx-scraper` | `ecnF7C7UA1N7Rwq8L` | public · listed (v0.1.4) | `snapshot` / `snapshot-content` | $0.0020 / $0.0040 | 예시 1 URL 25행 **8.2초** |
| 2 | `pagespeed-cwv-geo-audit` | `OcjxJSj1YXGhbAMAB` | public · listed (v0.1.5) | `audit` (URL 1개, 모바일+데스크톱 포함) | $0.0036 | 1 URL 2행 **10.4초** |
| 3 | `ats-jobs-api` | `GY3aZbKRQ7WI5v58F` | public · Store 검색 색인 대기 (v0.2.4) | `job` | $0.0090 | 시드 148보드 전체 스캔 **~112초** · 보드 몇 개면 수초 |
| 4 | `public-tenders-aggregator` | `iBidoLiKY78FmaCuc` | public · Store 검색 색인 대기 (v0.1.2) | `notice` | $0.0027 | 기본 실행 **8.6초** |
| 5 | `image-converter-compressor` | `mR4OyGenxCTnLFPOy` | public · listed (v0.1.4) | `image` | $0.0018 | 아이콘 2장 4.7초 · 10MB/24MP 10장 ~12–15초(2048MB) |
| — | 전부 공통 | — | — | `apify-actor-start` | $0.00005 | — |

> 2026-12-27 기준 5종 모두 공개(Store 페이지 HTTP 200)입니다. 3호 `ats-jobs-api`(v0.2.4 — 13 ATS · 148 검증 보드 · 자동 태그 · `closed` 감지)와 4호 `public-tenders-aggregator`(v0.1.2)는 공개 상태이지만 Store 검색 색인은 아직 대기 중(`isListed` null)이라 `search-actors` 결과에 안 보일 수 있습니다 — Actor ID 직접 입력이나 Store URL로 붙이세요. 5호는 v0.1.4(입력 **10MB / 24MP / 2048MB** 기본)입니다.

---

## 1. Make에서 Apify 붙이기 (공통)

### 1-1. 연결(Connection)
- Make 캔버스 → 모듈 추가 → **Apify** 검색 → 원하는 모듈 선택 → **Create a connection**
- 방법 A(권장): **OAuth로 연결** (브라우저 로그인 승인)
- 방법 B: **API token** — Apify Console → Settings → API & Integrations에서 토큰 생성 → 붙여넣기

### 1-2. Apify 앱에 있는 모듈 (공식 문서 기준)
| 구분 | 모듈 | 용도 |
|---|---|---|
| Trigger | **Watch Actor Runs** | 지정한 Actor의 실행이 **끝나면** 시나리오 시작 (webhook) |
| Trigger | **Watch Task Runs** | 저장된 Task 실행이 끝나면 시작 |
| Action | **Run an Actor** | Actor 실행. 필드: Connection · Actor(ID/슬러그) · **Run synchronously** · **Input JSON** · Build · Timeout · Memory |
| Action | **Run a Task** | 저장된 Task 실행 |
| Action | **Make an API Call** | 내 Apify 연결로 임의 API 호출 |
| Search | **Get Dataset Items** | 데이터셋 아이템 조회. 필드: Connection · Dataset ID · Data transformation(Clean/Simplified) · Format · Limit · Offset |

### 1-3. 두 가지 패턴 — **동기 120초 한도**가 갈림길
Make 앱 문서(apps.make.com/apify) 기준: **Run synchronously = Yes일 때 최대 대기 120초**. 넘으면 결과가 온전히 오지 않습니다(문서: “maximum timeout for the run is 120 seconds”).

**패턴 A — 동기 (짧은 실행: 1·2호, 4호, 5호 소배치, 3호 소규모 보드)**
```
Schedule(일정) → Apify: Run an Actor [Run synchronously = Yes, Input JSON 붙여넣기]
              → Apify: Get Dataset Items [Dataset ID = {{1.defaultDatasetId}}, Data transformation = Clean, Format = JSON]
              → Google Sheets: Add a Row / Bulk Add Rows  (또는 Slack / Email / Router)
```
- `Get Dataset Items`의 **Dataset ID**에는 앞 모듈 `Run an Actor`가 뱉는 **`defaultDatasetId`** 변수를 매핑합니다 (`{{1.defaultDatasetId}}`).
- `Get Dataset Items`의 **Limit** 필드는 한 사이클에 가져오는 최대 건수입니다 — 결과가 잘려 보이면 값을 올리세요(예: 500).
- 첫 실행 후 변수 목록이 안 보이면 문서 권장대로 **시나리오를 한 번 먼저 실행**한 뒤 다시 매핑합니다.

**패턴 B — 비동기 (긴 실행: 3호 148보드 전체, 2호 sitemap 대량, 5호 100장 이상)**
```
[시나리오 1] Schedule → Apify: Run an Actor [Run synchronously = No]   ← 시작만 하고 바로 끝
[시나리오 2] Apify: Watch Actor Runs (Actor 선택) → Apify: Get Dataset Items → 목적지
            (Status가 SUCCEEDED일 때만 진행하는 필터를 사이에 두는 것을 권장)
```
- 또는 **Apify Console의 Schedule**로 Actor를 직접 돌리고, Make는 **Watch Actor Runs**로 결과만 받아 처리 — 가장 견고한 조합.
- `Watch Actor Runs`의 출력에서 `defaultDatasetId`를 `Get Dataset Items`에 그대로 매핑합니다.

**패턴 C — HTTP 직접 호출(선택)**
Apify 앱 **Make an API Call** 또는 HTTP 모듈로:
```
POST https://api.apify.com/v2/acts/<ACTOR_ID>/run-sync-get-dataset-items
Header: Authorization: Bearer <APIFY_TOKEN>   (또는 ?token=<APIFY_TOKEN>)
Content-Type: application/json
Body: { …Input JSON… }
```
응답이 데이터셋 아이템 배열입니다(300초 한도 — Apify 문서). OAuth 연결을 쓰는 경우엔 `Make an API Call`이 토큰을 따로 안 넣어도 됩니다.
※ Make의 **동기** 한도(120초)는 패턴 A에만 적용됩니다. 패턴 B(비동기 trigger)와 Apify Console 스케줄이 긴 실행의 정답입니다.

---

## 2. 1호 — Wayback Machine CDX (`ecnF7C7UA1N7Rwq8L`)

**권장**: 주 1회 · 패턴 A(동기). 예시 실행 8초.

**Input JSON** (Run an Actor의 *Input JSON* 필드에 그대로)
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
- URL마다 **내용이 다른 최신 스냅샷 3개**를 가져옵니다. `changedFromPrevious`(직전 캡처와 텍스트 비교), `textSimilarity`, `changePreview`, `contentTitle`은 **`includeContent: true`일 때만** 채워집니다.
- 날짜 창(`fromDate`/`toDate`)을 넣지 않는 이유: 창 안에 직전 캡처가 없으면 `changedFromPrevious`가 `null`이 됩니다. 창 없이 최신 3개를 받으면 직전 캡처가 아무리 오래돼도 비교됩니다.
- `fromDate`를 넣고 싶으면 예: `"fromDate": "{{formatDate(addDays(now; -14); \"YYYY-MM-DD\")}}"` (Make 표현식 — 오늘−14일). 따옴표가 헷갈리면 고정 날짜 문자열로 먼저 테스트.

**매핑할 출력 필드**: `url`, `capturedAt`, `contentTitle`, `changedFromPrevious`, `textSimilarity`, `addedChars`, `removedChars`, `changePreview`, `archiveUrl`, `statusCode`
**필터 예시**: `changedFromPrevious = true` AND `capturedAt >= addDays(now; -7)` → Slack/Sheets로. (없으면 알림 없음)

**스케줄·비용**: 주 1회.
| 설정 | 최대 스냅샷/주 | 비용(주) | 월 환산(×4.33) |
|---|---:|---:|---:|
| URL 5개 · limit 3 · includeContent **on** | 15 | 15 × ($0.0020+$0.0040) = **$0.09** | **≈ $0.39** |
| URL 5개 · limit 3 · includeContent **off** | 15 | 15 × $0.0020 = $0.03 | ≈ $0.13 |
| README 실측: 1 URL 25행(메타만) | 25 | $0.05 | — |
> 변경 없는 페이지는 보통 1스냅샷만 나오므로(URL당 $0.006/주) 상한보다 적습니다. 0행 실행은 $0(+start $0.00005).

---

## 3. 2호 — PageSpeed + CrUX + GEO Audit (`OcjxJSj1YXGhbAMAB`)

**권장**: 주 1회 · 패턴 A. URL 1개 10.4초(2행) 기준.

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
- sitemap 일괄: `"sitemapUrl": "https://example.com/sitemap.xml"` + `"maxUrls": 25`, `"strategy": ["mobile"]`(시간 절약).
- `newOnly: true`로 두면 이전 실행(키-값 스토어) 대비 **바뀐 URL만** 과금·반환 — 주간 모니터에 유리(단, 첫 실행은 전체 과금). Make에서 `newOnly: true` + 변동 없음이면 0행 → 다음 모듈이 안 돎.
- CrUX는 Google API 키가 Actor 환경변수에 붙어 있지 않으면 `crux.status: api_key_required`로 남고 PSI 폴백을 씁니다(GEO 감사는 키 없이도 동작).

**매핑할 출력 필드 (행 = URL × strategy)**: `url`, `strategy`, `auditedAt`, `psiStatus`, `scores.performance`, `scores.accessibility`, `scores.bestPractices`, `scores.seo`, `lab.lcpMs`, `lab.cls`, `lab.tbtMs`, `crux.overallRating`, `crux.lcpP75Ms`, `geo.score`, `geo.grade`, `geo.robots.blockedBots`, `geo.llmsTxt.exists`, `topIssues`, `diff.changed`, `diff.scoreDelta`, `billing.charged`

**스케줄·비용** — URL 1개 = `audit` 1건 **$0.0036** (모바일+데스크톱 1과금).
| 스케줄 | URL 수 | 비용/회 | 월 환산 |
|---|---:|---:|---:|
| 주 1회 | 10 | $0.036 | **≈ $0.16** |
| 주 1회 | 50 | $0.18 | ≈ $0.78 |
| 매일 | 10 | $0.036 | ≈ $1.08 |
| 매일 | 50 | $0.18 | ≈ $5.40 |
- PageSpeed가 실패한 행(GEO만 나온 행)은 $0.
- **동기(120초) 한도 주의**: 1 URL ≈ 5–10초. `concurrency: 4` 기준 대략 URL 10–15개까지가 패턴 A 안전선, 그 이상(sitemap 25+)은 패턴 B(비동기)로. Make 실행을 돌려 실제 소요를 보고 판단하세요.

---

## 4. 3호 — ATS Jobs API (`GY3aZbKRQ7WI5v58F`, v0.2.4)

**권장**: 매일 · `deltaOnly: true`. 보드를 좁히면 패턴 A, 시드 148보드 전체는 **패턴 B(비동기)**.

**Input JSON (좁힌 버전 — 동기 OK)**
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
**Input JSON (전체 시드 — 비동기 권장)**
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
- `stateStoreName`은 델타 상태(전달한 `jobKey`·보드 스냅샷)를 담는 named key-value store — 매 실행 같은 이름, 모니터별로 다른 이름. 처음부터 다시 받으려면 `resetState: true` 1회.
- `changeStatus`는 `new` / `updated` / (`includeClosed: true`일 때) `closed`. `deltaOnly`에서는 **new·updated만 전달되고 과금**, 변동 없는 공고는 $0.
- **첫 실행 주의**: 첫 실행은 전부 new → `maxItems`만큼 과금(50건 = **$0.45**). `titleInclude`로 좁히거나 `maxItems: 25`로 시작하세요.

**매핑할 출력 필드**: `jobKey`, `changeStatus`, `title`, `company`, `ats`, `location`, `remote`, `seniority`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryAnnualMin`, `salaryAnnualMax`, `salaryText`, `techTags`, `applyUrl`, `publishedAt`

**스케줄·비용** — `job` 1건 **$0.0090**.
| 시나리오 | 새 공고/일 | 비용/일 | 월 환산 |
|---|---:|---:|---:|
| 첫 실행(시드 148 · maxItems 50) | 50 | $0.45 | (1회성) |
| 매일 · 좁힌 필터(보드 3–5개 + `titleInclude: ["engineer"]`) | 5 | $0.045 | ≈ $1.35 |
| 매일 · 전체 시드 + engineer 필터 | 30 | $0.27 | ≈ $8.10 |
| 변동 없는 날 | 0 | ~$0 (+start) | — |
- 시드 148보드 전체 스캔은 실측 ~112초 — Make 동기 120초에 아슬아슬합니다. 전체 시드는 **패턴 B**(Make에서 `Run synchronously = No` + `Watch Actor Runs`, 또는 Apify Console Schedule)로 돌리세요. 좁힌 보드는 수초 안에 끝나 패턴 A OK.

---

## 5. 4호 — Government Tenders Aggregator (`iBidoLiKY78FmaCuc`)

**권장**: 매일 · `deltaOnly: true` · 패턴 A(기본 실행 8.6초 실측). Store 페이지 공개(2026-12-27) · Store 검색 색인 대기(`isListed` null) — Actor ID를 직접 입력하세요.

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
- `keywords`는 "하나라도 일치"(대소문자 무시). TED는 공식 전문검색(언어 무관), SAM·UK는 부분 문자열/공식 키워드.
- `countries`는 ISO alpha-2/alpha-3 또는 `EU`(27개국). `UK`는 `GB` 별칭.
- `opportunitiesOnly: true`가 입찰 가능한 공고만 남깁니다(수주·낙찰 공고 제외).
- `deltaOnly: true` → `stateStoreName`에 기억된 `source:noticeId` 키 기준으로 새/변경(`isNew`/`updated`)만 전달, 변동 없는 공고 $0. `webhookUrl`/`webhookSecret`을 넣으면 Actor가 요약을 직접 POST하기도 합니다(선택).

**매핑할 출력 필드**: `source`, `noticeId`, `title`, `buyer`, `country`, `type`, `noticeType`, `postedDate`, `deadline`, `value`, `valueHigh`, `currency`, `codes.naics`, `codes.cpv`, `contactEmail`, `url`, `isNew`, `updated`

**스케줄·비용** — `notice` 1건 **$0.0027**.
| 시나리오 | 공고/일 | 비용/일 | 월 환산 |
|---|---:|---:|---:|
| 첫 실행 · 7일 창 · 키워드 "cleaning"(README 실측 427건) | 427(1회성) | $1.15 | — |
| 매일 delta · 키워드 좁힘 · `maxItems 50` 상한 | ≤ 50 | ≤ $0.135 | **≤ ≈ $4.05** |
| 매일 delta · 신규 10건 | 10 | $0.027 | ≈ $0.81 |
| 변동 없는 날 | 0 | ~$0 (+start) | — |
- 첫 실행 비용이 크니 **`postedWithinDays: 2` + `maxItems: 50`**으로 시작해 하루치만 받고, 그다음 날부터 delta로 이어가세요.

---

## 6. 5호 — Image Converter & Compressor (`mR4OyGenxCTnLFPOy`)

**권장**: 대량 배치는 패턴 B, 소배치(≤ 50장)는 패턴 A. v0.1.4 기본값: **입력 최대 10MB(하드 캡 12MB) · 최대 24MP · 실행 메모리 2048MB**.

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
- `imageUrl`(단일 URL 문자열)로 1장만 넣어도 됩니다. `maxWidth`/`maxHeight` 0 = 제한 없음, `fit` `cover`/`contain`/`fill`은 가로·세로 둘 다 > 0이어야 함.
- 초대형 이미지는 `TOO_LARGE`(10MB 초과) / `TOO_MANY_PIXELS`(24MP 초과)로 거부되며 **과금되지 않음**.
- `createZip: true` → 변환 파일 전체가 키-값 스토어 레코드 **`images.zip`**에 묶입니다(실행 Output 탭 / `defaultKeyValueStoreId`). Make에서 ZIP 파일을 자동으로 받으려면 HTTP 모듈로 `GET https://api.apify.com/v2/key-value-stores/{{defaultKeyValueStoreId}}/records/images.zip?token=…`(Parse response = No, Redirect 따라가기)을 붙이세요. 아이콘·개별 파일은 각 행의 `outputUrl`로도 받을 수 있습니다.

**매핑할 출력 필드 (행 = 입력 URL 1개)**: `inputUrl`, `status`, `errorType`, `sourceFormat`, `sourceBytes`, `sourceWidth`, `sourceHeight`, `outputFormat`, `outputBytes`, `outputWidth`, `outputHeight`, `savingsBytes`, `savingsPercent`, `hadExif`, `hadGps`, `exifRemoved`, `outputKey`, `outputUrl`, `billable`

**스케줄·비용** — `image` 1건 **$0.0018** (실패·URL 차단·용량 초과는 $0).
| 배치 | 비용 | 비고 |
|---|---:|---|
| 50장 | $0.09 | 동기 가능(소형~중형 이미지) |
| 100장 | $0.18 | 10MB/24MP면 ~150초 → **비동기**로 |
| 1,000장 | $1.80 | 기본 `maxImages: 100` 단위로 여러 번 나눠 실행 (1회 600초 timeout 주의) |
- 실측: 10MB·24MP 10장(2048MB) 정상 12–15초(드물게 94초). **대량은 패턴 B**, 소배치는 패턴 A.
- `maxImages` 기본 100, 최대 1,000. Make의 Memory 필드는 비워 두면 Actor 기본(2048MB)을 씁니다 — 낮추지 마세요(24MP 배치는 512MB에서 OOM).

---

## 7. 공통 체크리스트

- [ ] Apify 연결(OAuth 또는 API 토큰)을 만들었는가
- [ ] `Run an Actor`의 **Actor** 필드에 Actor ID(예: `ecnF7C7UA1N7Rwq8L`) 또는 슬러그를 넣었는가 — 이름이 안 보이면 ID를 직접 입력
- [ ] `Run synchronously = Yes`면 120초 안에 끝나는 입력인가(위 표의 "권장 패턴" 확인)
- [ ] `Get Dataset Items`에 `defaultDatasetId`를 매핑했는가 · Format = JSON · Data transformation = Clean
- [ ] `deltaOnly` Actor(3·4호)는 **같은 `stateStoreName`**을 매번 써야 하는가 (새 이름 = 처음부터 다시 받음)
- [ ] 알림 전에 필터(`changedFromPrevious`, `changeStatus`, `isNew`)로 0건 실행을 걸러내는가
- [ ] 각 시나리오 첫 실행은 **소량**(limit·maxItems 낮게)으로 돌려 비용·시간 확인
- [ ] 월 비용: Apify Console → Billing에서 실제 사용량 확인 (위 표는 FREE 티어 단가 기준 상한 추정)
