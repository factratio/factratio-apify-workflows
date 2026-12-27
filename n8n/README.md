# n8n workflows — factratio Apify Actors (3종)

n8n에 **파일 그대로 Import** 해 바로 쓸 수 있는 workflow JSON 3개입니다.
전부 **n8n 코어 노드만** 사용합니다(Schedule Trigger · HTTP Request · Code · Google Sheets · Gmail · Sticky Note) — 커뮤니티 노드 설치 불필요, n8n Cloud/self-hosted(≥ 1.57) 모두 동작.

| 파일 | 주기 | Actor | 하는 일 |
|---|---|---|---|
| `01-wayback-change-monitor.json` | 주간 (월 09:00) | `ecnF7C7UA1N7Rwq8L` Wayback CDX | 지난 7일 안에 **본문이 바뀐** Wayback 스냅샷만 추려 Slack / Gmail 알림 |
| `02-psi-geo-weekly-audit.json` | 주간 (월 08:00) | `OcjxJSj1YXGhbAMAB` PageSpeed + GEO | URL별 PageSpeed·CrUX·GEO 점수 → Google Sheets 행 추가 → Slack 요약 |
| `03-ats-new-jobs-alert.json` | 일간 (08:00) | `GY3aZbKRQ7WI5v58F` ATS Jobs | `deltaOnly: true`로 **새/변경 공고만** 받아 Slack + 내 Webhook POST |

검증: 구조·표현식·스키마 **448 체크 통과**(실패 0), Code 노드 JS 로직 **20 테스트 통과**(실패 0) — 2026-12-27. 자세한 내용은 문서 끝 "7. 검증 노트".

---

## 1. 가져오기

**n8n Cloud / self-hosted 공통**
1. Workflows → 우측 상단 **⋯** → **Import from File…** → JSON 파일 선택
   (또는 파일 내용을 복사해 워크플로 캔버스에서 `Ctrl+V` / `⌘+V`)
2. 각 workflow는 `active: false` 상태로 들어옵니다(자동 실행 안 됨). 먼저 **Execute workflow**로 한 번 수동 실행해 확인한 뒤 켜세요.

## 2. 가져온 뒤 바꿀 것 (placeholder)

| placeholder | 위치 | 바꿀 값 |
|---|---|---|
| `<APIFY_API_TOKEN>` | Apify HTTP 노드의 `token` 쿼리 파라미터 | Apify Console → Settings → API & Integrations의 API 토큰 |
| `<SLACK_WEBHOOK_URL>` | Slack 알림 HTTP 노드의 URL | Slack Incoming Webhook URL (`https://hooks.slack.com/services/...`) |
| `<YOUR_EMAIL@example.com>` | 01호 Gmail 노드 `sendTo` + Gmail 자격증명 | 받는 사람. Gmail 노드에서 OAuth2 자격증명을 다시 선택 |
| `<YOUR_GOOGLE_SHEET_ID>` | 02호 Google Sheets 노드 `documentId` | 스프레드시트 ID(URL의 `/d/<ID>/` 부분). 탭 이름 `PageSpeed GEO`도 원하는 이름으로 |
| `<YOUR_WEBHOOK_URL>` | 03호 Webhook POST 노드 URL | 새 공고 JSON을 받을 내 엔드포인트 (안 쓰면 노드 삭제) |

**토큰을 안전하게 두려면 (권장)**: `token` 쿼리 파라미터를 지우고 HTTP Request 노드의
**Authentication → Generic Credential Type → Query Auth** 자격증명(이름 `token`, 값 = Apify 토큰)을 연결하세요. 공개 저장소에 올리는 파일에는 토큰을 절대 적지 마세요.
Slack/Webhook도 같은 방식(Generic Credential Type → Header Auth)으로 옮길 수 있습니다.

**쓰지 않는 알림 노드는 삭제**하세요: 01호는 Slack + Gmail 둘 다 연결돼 있고, 03호는 Slack + Webhook 둘 다 연결돼 있습니다 — 원하는 쪽만 남기면 됩니다(남긴 노드가 안 맞으면 Code 노드가 `[]`를 돌려줄 때 아무것도 실행되지 않음).

## 3. Apify 호출 방식 (왜 이렇게 생겼나)

세 workflow 모두 **동기 실행 + 데이터셋 반환 엔드포인트**를 HTTP Request 노드로 직접 호출합니다:

```
POST https://api.apify.com/v2/acts/{ACTOR_ID}/run-sync-get-dataset-items?token=<APIFY_API_TOKEN>&clean=true&format=json
Content-Type: application/json

{ …Actor input JSON… }
```

- 응답(데이터셋 아이템 JSON 배열)이 **바로 다음 노드의 item**으로 들어옵니다 — Run → 폴링 → Get dataset 3단계가 필요 없음.
- Apify 공식 문서 기준으로 이 엔드포인트는 **run이 300초를 넘으면 408**을 반환합니다(`docs.apify.com/api/v2/actor-run-sync-get-dataset-items-post`). 세 workflow 입력은 모두 300초 안에 끝나도록 잡았습니다(실측: 01호 1 URL 25행 8.2초, 02호 1 URL 2행 5.1–10.4초 → URL 20개는 대략 30–60초 예상, 03호 148보드 전체 스캔 ~112초).
- 응답이 빈 배열(`[]`)이면 n8n은 0개 item을 내보내고 다음 노드가 **실행되지 않습니다** — "변경 없음 → 알림 없음"이 이렇게 구현됩니다. 4xx/5xx(잘못된 토큰, 408 등)는 노드 에러로 표시됩니다.
- 입력값은 각 HTTP 노드의 **JSON body expression** 안에 실제 Actor input schema 필드명으로 들어 있습니다(아래 표는 검증 결과).

### 입력 필드 교차 검증 (Actor `.actor/input_schema.json` 대비, 2026-12-27)

| workflow | Actor ID | jsonBody 필드 (전부 schema에 존재 확인) |
|---|---|---|
| 01 | `ecnF7C7UA1N7Rwq8L` | `urls`, `statusCodes`, `mimeTypes`, `collapse`, `snapshotSelection`, `limit`, `includeContent` |
| 02 | `OcjxJSj1YXGhbAMAB` | `urls`, `strategy`, `includeCrUX`, `includeGeo`, `newOnly`, `maxUrls`, `maxChargeUsd`, `concurrency` |
| 03 | `GY3aZbKRQ7WI5v58F` | `useDefaultSeeds`, `deltaOnly`, `stateStoreName`, `titleInclude`, `remoteOnly`, `includeClosed`, `includeDescription`, `parseSalaryFromDescription`, `maxItems`, `maxConcurrency` |

샘플 입력은 각 Actor의 `input_schema.json`에 대해 **JSON Schema(jsonschema) 검증**까지 통과했습니다(정수 범위·enum 포함).
출력 필드는 Code 노드가 읽는 필드 전부를 `dataset_schema.json` 및 Actor 소스와 대조 확인했습니다(01호 9개 · 02호 21개 · 03호 16개).

## 4. workflow별 메모

### 01 · Wayback Machine change monitor (weekly) — `01-wayback-change-monitor.json`
- 흐름: `Weekly trigger` → `Apify – Wayback CDX scan` → `Keep changed captures` (Code) → `Slack alert` + `Email alert (Gmail)`.
- 입력: `urls`(예시 2개 — **여기를 고치세요**), `statusCodes ['200']`, `mimeTypes ['text/html']`, `collapse 'digest'`, `snapshotSelection 'latest'`, `limit 3`, `includeContent true`.
- 동작: URL마다 **내용이 다른 최신 스냅샷 3개**(`collapse: digest`, 최신순 선택 → Actor가 시간 오름차순으로 반환)를 가져옵니다. 각 행의 `changedFromPrevious`는 같은 페이지의 **직전 캡처와 텍스트를 비교**한 결과(직전 캡처가 아무리 오래돼도 비교 — 날짜 창을 두지 않는 이유)이므로, Code 노드에서 **최근 7일 캡처 + `changedFromPrevious === true`**만 남기면 "이번 주에 새 내용 버전이 생김"만 알림이 됩니다. 최근 7일 캡처가 없으면 알림 없음.
- 상한: URL 1개 = 최대 3캡처 × ($0.0020 `snapshot` + $0.0040 `snapshot-content`) = **$0.018/주** → 예시 2 URL = **$0.036/주** (변경 없는 페이지는 보통 1캡처 = $0.006/주).
- 날짜 창을 넣고 싶으면 `fromDate`를 추가하면 되지만, 창 안에 직전 캡처가 없으면 `changedFromPrevious`가 `null`이 된다는 점을 기억하세요.
- 삭제된 페이지를 감시하려면 `statusCodes`를 `['404','410']`으로 한 번 더 돌리거나 목록에 추가하세요.

### 02 · PageSpeed + GEO weekly audit — `02-psi-geo-weekly-audit.json`
- 흐름: `Weekly trigger` → `Apify – PageSpeed + GEO audit` → `Shape audit rows` (Code) → `Google Sheets – append rows` → `Build Slack summary` (Code) → `Slack report`.
- 입력: `urls`(예시 1개), `strategy ['mobile','desktop']`, `includeCrUX true`, `includeGeo true`, `newOnly false`, `maxUrls 20`, `maxChargeUsd 1`(안전 상한), `concurrency 4`.
- **Google Sheets 헤더 행(1행)이 아래 컬럼명과 정확히 같아야** `autoMapInputData`가 붙습니다:
  `date`, `url`, `strategy`, `psi_status`, `performance`, `accessibility`, `best_practices`, `seo`, `lcp_ms`, `cls`, `tbt_ms`, `crux_rating`, `crux_lcp_p75_ms`, `geo_score`, `geo_grade`, `ai_bots_blocked`, `llms_txt`, `top_issues`, `changed`, `performance_delta`, `charged`
- 시트 탭 이름은 기본 `PageSpeed GEO` — 노드의 `sheetName`을 본인 탭 이름으로 바꾸거나, 시트에 같은 이름의 탭을 만드세요.
- 비용: URL 1개당 `audit` 1건(모바일+데스크톱 포함) = **$0.0036**. 10 URL = 주 $0.036, 50 URL = 주 $0.18. PageSpeed 실패 행(GEO만 나온 행)은 무과금.

### 03 · ATS Jobs — new postings alert (daily) — `03-ats-new-jobs-alert.json`
- 흐름: `Daily trigger` → `Apify – ATS Jobs delta` → `Format new jobs` (Code) → `Slack alert` + `Webhook POST`.
- 입력: `useDefaultSeeds true`(148개 시드 보드 · 13 ATS), `deltaOnly true`, `stateStoreName 'ats-jobs-daily-monitor'`, `titleInclude []`, `remoteOnly false`, `includeClosed false`, `includeDescription false`, `parseSalaryFromDescription true`, `maxItems 50`, `maxConcurrency 4`.
- `stateStoreName`(named key-value store)이 델타 상태를 기억합니다 — 매 실행 **같은 이름 유지**, 감시 종류마다 다른 이름. 처음부터 다시 받으려면 `resetState: true` 1회.
- **첫 실행 주의**: 첫 실행은 모든 공고가 "new"라서 `maxItems`(50)만큼 전달·과금($0.009/건 → 최대 **$0.45**). 처음엔 `titleInclude: ['engineer']` 같은 필터나 `maxItems: 25`로 낮춰 시작하세요. 이후 실행은 새/변경 공고에만 과금되고 변동 없는 실행은 ~$0.
- `includeClosed: true`로 바꾸면 사라진 공고(`changeStatus: 'closed'`)도 이벤트 행으로 받습니다 (Code 노드는 `closed`를 메시지에서 뺌).
- 148보드 전체 delta 스캔은 실측 ~112초(README 인용) — 300초 sync 한도 안.

## 5. 대안: Apify 공식 커뮤니티 노드 (`@apify/n8n-nodes-apify`)

n8n Cloud는 캔버스 노드 패널에서 "Apify" 검색 → **Install node**, self-hosted는 Settings → Community Nodes → `@apify/n8n-nodes-apify`.
자격증명: **Apify API**(API key, cloud/self-hosted) 또는 **Apify OAuth2 API**(n8n Cloud 전용).

| 이 템플릿의 노드 | Apify 노드로 바꾸면 |
|---|---|
| `HTTP Request` (run-sync-get-dataset-items) | **Actors → Run and Get Dataset** (Run an Actor, waits for finish, returns dataset items) — 입력 JSON을 `Custom input`에 붙여넣기 |
| (분리형) | **Actors → Run** → **Datasets → Get Items** (`defaultDatasetId`) |

커뮤니티 노드는 편하지만 설치가 필요하고 "Run and Get Dataset"도 내부적으로는 같은 동기 엔드포인트를 씁니다(노드 문서: Apify가 Actor 응답을 최대 300초 대기). 템플릿을 코어 노드로 유지한 이유는 **설치 없이 바로 Import·동작**하기 때문입니다.

## 6. 문제 해결

| 증상 | 원인 / 조치 |
|---|---|
| `401` / `token is not valid` | `<APIFY_API_TOKEN>`을 안 바꿨거나 토큰 앞뒤 공백 |
| `408 run-timeout-exceeded` | 300초 초과 — `urls`/`maxUrls`/`maxItems` 줄이기. 03호는 보드를 줄이거나 비동기(Run + 폴링)로 |
| 실행은 성공인데 알림이 안 옴 | Code 노드가 `[]`를 반환한 것(변경·새 공고 0건) — 정상 동작. 실행 로그에서 HTTP 노드 응답 개수를 확인 |
| 02호 Google Sheets 노드가 컬럼을 못 붙임 | 시트 1행 헤더명이 Code 노드가 내보내는 필드명과 다름(대소문자까지 일치) |
| 스케줄이 이상한 시각에 돎 | n8n 인스턴스 시간대 기준입니다. 워크플로 Settings → Timezone 확인 |
| Slack이 400 | Incoming Webhook URL이 아닌 다른 URL이거나 채널이 삭제됨 |

## 7. 검증 노트

이 템플릿은 배포 전에 다음을 프로그램으로 검사했습니다(2026-12-27).

- 구조·표현식·스키마 **448 체크 · 실패 0**: JSON 문법 · 필수 top-level 키 · 노드 타입/typeVersion 허용 목록 · 이름/ID 유일성 · 연결 대상 존재 · 트리거 도달성 · sticky note 비연결 · `={{ … }}` 표현식 JS 파싱 · Code 노드 JS 파싱(함수 래핑) · ES2017 안전(옵셔널 체이닝/널리시 없음) · Actor ID 일치 · 토큰 placeholder · 입력 필드 schema 대조 · 샘플 입력 jsonschema 검증 · 출력 필드 dataset_schema 대조 · 개인정보/실토큰 누출 없음.
- Code 노드 로직 실행 **20 테스트 · 실패 0**: Actor README의 실측 행 모양으로 모의 데이터를 만들어(01: 변경/무변경/7일 밖/첫 캡처, 02: 모바일·데스크톱·PSI 실패 행, 03: new·updated·closed + 25건) Code 노드 JS를 실제로 실행하고 Slack/Email/시트 컬럼/웹훅 payload를 검증.
- 실제 n8n 인스턴스에서의 Import·실행은 아직 검증하지 않았습니다 — 첫 실행은 소량 입력으로 직접 확인하세요.
