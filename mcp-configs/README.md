# MCP 설정 스니펫 — factratio Apify Actors (1~5호)

Apify 공식 **호스팅 MCP 서버 (`https://mcp.apify.com`)** 를 우리 Actor 5종만 도구로 노출하도록 `tools` 쿼리 파라미터로 제한한 설정 파일 모음입니다.
공식 문서 확인: `docs.apify.com/mcp`, `docs.apify.com/integrations/claude-desktop`, `docs.apify.com/agents/quickstart` — **2026-12-27** 기준.

## 파일

| 파일 | 대상 클라이언트 | 인증 | 붙여넣는 위치 |
|---|---|---|---|
| `generic-remote.json` | 원격 MCP + OAuth를 지원하는 아무 클라이언트 | OAuth | 클라이언트의 `mcpServers` JSON |
| `remote-bearer-token.json` | OAuth가 없는 원격 클라이언트 | `Authorization: Bearer <APIFY_TOKEN>` | `mcpServers` JSON (토큰은 커밋 금지) |
| `cursor.json` | Cursor | OAuth | `~/.cursor/mcp.json` (전역) 또는 `<project>/.cursor/mcp.json` |
| `windsurf.json` | Windsurf | Bearer 헤더 | `~/.codeium/windsurf/mcp_config.json` (Windows `%USERPROFILE%\.codeium\windsurf\mcp_config.json`; 최신 Devin Desktop은 `~/.config/devin/mcp_config.json`) |
| `vscode.json` | VS Code (Copilot) | `inputs` 프롬프트로 토큰 입력 | 워크스페이스 `.vscode/mcp.json` (또는 사용자 `mcp.json`) |
| `claude-desktop.json` | Claude Desktop 설정 파일(로컬 stdio) | 환경변수 `APIFY_TOKEN` | macOS `~/Library/Application Support/Claude/claude_desktop_config.json` · Windows `%APPDATA%\Claude\claude_desktop_config.json` |
| `local-stdio.json` | npx를 실행할 수 있는 아무 클라이언트 | 환경변수 `APIFY_TOKEN` | `mcpServers` JSON (Claude Desktop·Cursor 등 공통) |

> **Claude Desktop은 설정 파일에 원격 URL(`https://mcp.apify.com`)을 넣는 방식을 공식 문서가 안내하지 않습니다** — 대신 **Settings → Connectors → Add custom connector** 에 `https://mcp.apify.com` (원하면 `?tools=…` 포함)을 넣고 OAuth로 로그인하는 것이 권장 경로입니다. 설정 파일을 쓸 거면 `claude-desktop.json`(로컬 stdio, `npx @apify/actors-mcp-server`)을 쓰세요. Apify는 Desktop 확장(.mcpb)도 제공합니다. 저장 후 클라이언트를 **재시작**해야 도구가 로드됩니다.

- 클라이언트마다 JSON 키가 다릅니다: 대부분 `mcpServers` + `url`, **Windsurf는 `serverUrl`**, **VS Code는 `servers` + `type: "http"`**. (문서·검증된 공개 설정 기준)
- 이미 다른 MCP 서버를 쓰고 있으면 `mcpServers` 객체 안에 `"apify-factratio"` 키만 합치면 됩니다.
- Apify CLI가 있으면 `apify mcp install cursor` 같은 명령으로 클라이언트별 설정을 자동 생성할 수도 있습니다(공식 문서).

## Actor별 URL 지정 예시

`tools` 파라미터에 **`username/actor-name`** 형식으로 넣으면 그 Actor가 전용 도구가 됩니다. 도구 이름은 `username--actor-name` (점은 `-dot-`으로 바뀜).

| # | Actor | 단일 Actor MCP URL | 생성되는 도구 이름 |
|---|---|---|---|
| 1 | Wayback CDX | `https://mcp.apify.com?tools=factratio/wayback-machine-cdx-scraper` | `factratio--wayback-machine-cdx-scraper` |
| 2 | PageSpeed + GEO | `https://mcp.apify.com?tools=factratio/pagespeed-cwv-geo-audit` | `factratio--pagespeed-cwv-geo-audit` |
| 3 | ATS Jobs API | `https://mcp.apify.com?tools=factratio/ats-jobs-api` | `factratio--ats-jobs-api` |
| 4 | Government Tenders | `https://mcp.apify.com?tools=factratio/public-tenders-aggregator` | `factratio--public-tenders-aggregator` |
| 5 | Image Converter | `https://mcp.apify.com?tools=factratio/image-converter-compressor` | `factratio--image-converter-compressor` |

```text
# 5종 한 번에 (설정 파일에 들어 있는 값)
https://mcp.apify.com?tools=factratio/wayback-machine-cdx-scraper,factratio/pagespeed-cwv-geo-audit,factratio/ats-jobs-api,factratio/public-tenders-aggregator,factratio/image-converter-compressor

# 검색·문서 도구도 같이 쓰고 싶을 때 (tools는 기본 선택을 "대체"하므로 전부 나열)
https://mcp.apify.com?tools=actors,docs,factratio/pagespeed-cwv-geo-audit

# 원격 서버 텔레메트리 끄기
https://mcp.apify.com?tools=factratio/ats-jobs-api&telemetry-enabled=false
```

- `tools`를 지정하면 **기본 도구 선택이 통째로 바뀝니다** (기본: `actors`·`docs` 카테고리 + `apify/web-search` + `apify/web-fetch` + `send-feedback`). 기본 도구도 유지하려면 `actors,docs,apify/web-search,apify/web-fetch`를 함께 나열하세요.
- Actor 도구를 하나라도 로드하면 `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, `abort-actor-run`이 **자동으로** 함께 로드됩니다. `call-actor`는 결과 아이템을 직접 주지 않고 run/dataset ID만 돌려주므로, 결과는 `get-dataset-items(datasetId)`로 읽습니다.
- `call-actor`로 이름을 지정해 부를 때는 `"actor": "factratio/ats-jobs-api"` 또는 Actor ID(`"GY3aZbKRQ7WI5v58F"`)를 씁니다.

## 인증

- **OAuth (권장)**: 원격 서버 `https://mcp.apify.com`에 처음 연결하면 브라우저가 열리고 Apify 로그인·승인을 하면 끝 — 설정 파일에 토큰이 없습니다.
- **Bearer 토큰**: `headers: { "Authorization": "Bearer <APIFY_TOKEN>" }` (또는 로컬 stdio의 `env.APIFY_TOKEN`). 토큰은 Apify Console → Settings → API & Integrations에서 생성, 생성 직후 한 번만 보이므로 바로 복사. **토큰을 파일에 적은 설정은 저장소에 커밋하지 마세요.**
- 토큰/계정 없이도 discovery 도구(`search-actors`, `fetch-actor-details`, `search-apify-docs`, `fetch-apify-docs`)는 쓸 수 있지만 **Actor 실행·스토리지 읽기는 인증 필요**.
- 레이트 리밋: 사용자당 **초당 20요청**(공식 문서).

## 비용 주의 (에이전트에게 꼭 알려줄 것)

이 Actor들은 **pay-per-event** 과금입니다(2026-12-27 FREE 티어): Wayback `snapshot` $0.0020 · `snapshot-content` $0.0040 / PageSpeed `audit` $0.0036 / ATS `job` $0.0090 / Tenders `notice` $0.0027 / Image `image` $0.0018 (+ 공통 `apify-actor-start` $0.00005).
- 에이전트에게 "실행 전 예상 비용을 말하고, 예산 한도 내에서만" 이라고 프롬프트에 적어 두세요.
- `call-actor`로 띄울 때는 `callOptions`에 `maxTotalChargeUsd` (예: `{"maxTotalChargeUsd": 0.5}`) 또는 `maxItems`를 넣습니다 — **`callOptions`에 넣어야 과금 상한**이고 Actor input 안에 넣으면 상한으로 안 작동합니다(공식 문서).
- 전용 Actor 도구(예: `factratio--ats-jobs-api`)를 쓰면 입력의 `maxItems`(Actor 자체 필드)로 작업량을 제한하세요.
- Claude Desktop 커넥터 설정에서 도구를 "Ask first"로 두면 매 실행 전에 승인합니다.

## 문제 해결

| 증상 | 조치 |
|---|---|
| 도구 목록이 비어 있음 | 클라이언트 재시작 · Claude Desktop은 커넥터 설정에서 도구가 차단되지 않았는지(Always allow/Ask first) 확인 · Desktop 확장은 껐다 다시 추가 |
| `Unauthorized` / `Invalid token` | OAuth면 커넥터 제거 후 재인증; Bearer면 토큰 값 재확인 |
| Claude Desktop "Unable to connect to extension server" | 커넥터(원격)로 전환하거나, Desktop 확장 제거·재설치, npx 캐시 삭제(`rm -rf ~/.npm/_npx`, Windows `rmdir /s /q %LOCALAPPDATA%\npm-cache\_npx`) |
| 실행이 오래 걸림 | `call-actor`는 `waitSecs` 최대 45초만 기다림 → run ID로 `get-actor-run`을 폴링한 뒤 `get-dataset-items` |
| 프롬프트가 자꾸 다른 Actor를 찾음 | `tools`에 우리 Actor만 넣었는지 확인 (`actors` 카테고리를 켜면 `search-actors`가 Store 전체를 뒤짐) |

## 프롬프트 예시

`prompts.md` — 1~5호 각 1개씩, 복붙용 자연어 프롬프트 5개.
