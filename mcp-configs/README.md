# MCP config snippets — factratio Apify Actors (#1–#5)

A set of config files that narrow Apify's official **hosted MCP server (`https://mcp.apify.com`)** to our five Actors as tools via the `tools` query parameter.
Official docs checked: `docs.apify.com/mcp`, `docs.apify.com/integrations/claude-desktop`, `docs.apify.com/agents/quickstart` — as of **2026-12-27**.

**Official MCP Registry:** this server is published as `io.github.factratio/apify-actors` v1.0.0 (active) — the registry remote URL is the all-five `https://mcp.apify.com/?tools=…` URL used in `generic-remote.json`. A 30-second copy-paste setup for Cursor, Claude Desktop and generic clients is at the top of the [main README](../README.md).

## Files

| File | Client | Auth | Where to paste |
|---|---|---|---|
| `generic-remote.json` | Any client that supports remote MCP + OAuth | OAuth | the client's `mcpServers` JSON |
| `remote-bearer-token.json` | Remote clients without OAuth | `Authorization: Bearer <APIFY_TOKEN>` | `mcpServers` JSON (never commit the token) |
| `cursor.json` | Cursor | OAuth | `~/.cursor/mcp.json` (global) or `<project>/.cursor/mcp.json` |
| `windsurf.json` | Windsurf | Bearer header | `~/.codeium/windsurf/mcp_config.json` (Windows `%USERPROFILE%\.codeium\windsurf\mcp_config.json`; latest Devin Desktop: `~/.config/devin/mcp_config.json`) |
| `vscode.json` | VS Code (Copilot) | token entered via an `inputs` prompt | workspace `.vscode/mcp.json` (or the user `mcp.json`) |
| `claude-desktop.json` | Claude Desktop config file (local stdio) | `APIFY_TOKEN` env var | macOS `~/Library/Application Support/Claude/claude_desktop_config.json` · Windows `%APPDATA%\Claude\claude_desktop_config.json` |
| `local-stdio.json` | Any client that can run npx | `APIFY_TOKEN` env var | `mcpServers` JSON (shared by Claude Desktop, Cursor, etc.) |

> **For Claude Desktop, the official docs do not cover putting a remote URL (`https://mcp.apify.com`) in the config file** — the recommended route is **Settings → Connectors → Add custom connector**, enter `https://mcp.apify.com` (optionally with `?tools=…`) and sign in with OAuth. If you prefer the config file, use `claude-desktop.json` (local stdio, `npx @apify/actors-mcp-server`). Apify also offers a Desktop extension (.mcpb). Restart the client after saving so the tools load.

- JSON keys differ by client: most use `mcpServers` + `url`, **Windsurf uses `serverUrl`**, and **VS Code uses `servers` + `type: "http"`**. (Per docs and verified public configs.)
- If you already use other MCP servers, just merge the `"apify-factratio"` key into your `mcpServers` object.
- If you have the Apify CLI, commands like `apify mcp install cursor` can generate per-client configs automatically (official docs).

## Per-Actor URL examples

Passing **`username/actor-name`** in the `tools` parameter exposes that Actor as a dedicated tool. The tool name is `username--actor-name` (dots become `-dot-`).

| # | Actor | Single-Actor MCP URL | Tool name |
|---|---|---|---|
| 1 | Wayback CDX | `https://mcp.apify.com?tools=factratio/wayback-machine-cdx-scraper` | `factratio--wayback-machine-cdx-scraper` |
| 2 | PageSpeed + GEO | `https://mcp.apify.com?tools=factratio/pagespeed-cwv-geo-audit` | `factratio--pagespeed-cwv-geo-audit` |
| 3 | ATS Jobs API | `https://mcp.apify.com?tools=factratio/ats-jobs-api` | `factratio--ats-jobs-api` |
| 4 | Government Tenders | `https://mcp.apify.com?tools=factratio/public-tenders-aggregator` | `factratio--public-tenders-aggregator` |
| 5 | Image Converter | `https://mcp.apify.com?tools=factratio/image-converter-compressor` | `factratio--image-converter-compressor` |

```text
# All five at once (the value in the config files)
https://mcp.apify.com?tools=factratio/wayback-machine-cdx-scraper,factratio/pagespeed-cwv-geo-audit,factratio/ats-jobs-api,factratio/public-tenders-aggregator,factratio/image-converter-compressor

# Also include the search and docs tools (tools replaces the default selection, so list everything)
https://mcp.apify.com?tools=actors,docs,factratio/pagespeed-cwv-geo-audit

# Turn off remote-server telemetry
https://mcp.apify.com?tools=factratio/ats-jobs-api&telemetry-enabled=false
```

- Specifying `tools` **replaces the entire default tool selection** (default: the `actors` and `docs` categories + `apify/web-search` + `apify/web-fetch` + `send-feedback`). To keep the defaults too, list `actors,docs,apify/web-search,apify/web-fetch` alongside.
- Once any Actor tool is loaded, `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, and `abort-actor-run` are loaded **automatically** as well. `call-actor` doesn't return the result items directly — it returns the run/dataset ID — so read the results with `get-dataset-items(datasetId)`.
- When calling by name with `call-actor`, use `"actor": "factratio/ats-jobs-api"` or the Actor ID (`"GY3aZbKRQ7WI5v58F"`).

## Authentication

- **OAuth (recommended)**: the first time you connect to the remote server `https://mcp.apify.com`, a browser opens and you sign in and approve in Apify — no token in the config file.
- **Bearer token**: `headers: { "Authorization": "Bearer <APIFY_TOKEN>" }` (or `env.APIFY_TOKEN` for local stdio). Create a token in Apify Console → Settings → API & Integrations; it is shown only once right after creation, so copy it immediately. **Never commit a config file that contains a token.**
- Even without a token or account, the discovery tools (`search-actors`, `fetch-actor-details`, `search-apify-docs`, `fetch-apify-docs`) work, but **running Actors and reading storage require authentication**.
- Rate limit: **20 requests per second** per user (official docs).

## Cost notes (make sure your agent knows)

These Actors are **pay-per-event** (2026-12-27 FREE tier): Wayback `snapshot` $0.0020 · `snapshot-content` $0.0040 / PageSpeed `audit` $0.0036 / ATS `job` $0.0090 / Tenders `notice` $0.0027 / Image `image` $0.0018 (+ the shared `apify-actor-start` $0.00005).
- Put something like "state the estimated cost before running, and stay within the budget" in your prompt to the agent.
- When launching via `call-actor`, put `maxTotalChargeUsd` (e.g. `{"maxTotalChargeUsd": 0.5}`) or `maxItems` in `callOptions` — **only `callOptions` enforces the spend cap**; putting it inside the Actor input does not cap the charge (official docs).
- When using a dedicated Actor tool (e.g. `factratio--ats-jobs-api`), limit the workload with `maxItems` (an Actor input field).
- Setting the Connector tools to "Ask first" in Claude Desktop makes it ask for approval before every run.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Empty tool list | Restart the client · in Claude Desktop, check that tools aren't blocked in the connector settings (Always allow / Ask first) · remove and re-add the Desktop extension |
| `Unauthorized` / `Invalid token` | With OAuth, remove the connector and re-authenticate; with Bearer, re-check the token value |
| Claude Desktop "Unable to connect to extension server" | Switch to the connector (remote), or remove and reinstall the Desktop extension, clear the npx cache (`rm -rf ~/.npm/_npx`; Windows `rmdir /s /q %LOCALAPPDATA%\npm-cache\_npx`) |
| Runs take long | `call-actor` waits at most 45 seconds (`waitSecs`) → poll `get-actor-run` with the run ID, then `get-dataset-items` |
| The prompt keeps looking for other Actors | Check that only our Actors are in `tools` (enabling the `actors` category lets `search-actors` search the whole Store) |

## Example prompts

`prompts.md` — five copy-paste natural-language prompts, one for each Actor (#1–#5).
