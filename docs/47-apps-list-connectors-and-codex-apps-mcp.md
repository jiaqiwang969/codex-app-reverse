# Apps/Connectors (`app/list`) and the `codex_apps` Bridge

The open-source `codex app-server` exposes an `app/list` method that returns "apps" (connectors).
Internally, this is implemented as a ChatGPT-directory query plus an MCP-derived accessibility
signal from a synthetic MCP server named `codex_apps`.

This is an important architecture junction between:
- desktop-managed ChatGPT auth (tokens persisted in `CODEX_HOME/auth.json`),
- `codex`'s ChatGPT HTTP client (directory listing APIs), and
- `codex`'s MCP layer (the `codex_apps` MCP server that surfaces accessible connectors as tools).

Even if a given desktop build does not call `app/list` directly, the method and the `codex_apps`
server exist inside the bundled CLI and are part of the overall DMG architecture.

## Protocol Shapes (Generated JSON Schema)

Method:
- `app/list`

Params:
- `docs/_generated/app-server-schema/v2/AppsListParams.json`
  - `cursor?: string | null`
  - `limit?: number | null`

Response:
- `docs/_generated/app-server-schema/v2/AppsListResponse.json`
  - `data: AppInfo[]`
  - `nextCursor?: string | null`

`AppInfo` includes fields like:
- `id`, `name`, `description?`, `logoUrl?`, `logoUrlDark?`, `distributionChannel?`, `installUrl?`
- `isAccessible: boolean`

## Open-Source App-Server Handler (`codex`)

`app/list` is implemented by `CodexMessageProcessor::apps_list(...)`:

1. Loads latest config (`load_latest_config`).
2. If `Feature::Apps` is disabled, returns an empty list.
3. Otherwise calls `connectors::list_connectors(&config)` to build the list.
4. Uses a numeric cursor (stringified index) over a sorted vector of connectors.

Anchors:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:467` (`ClientRequest::AppsList` dispatch)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:3946` (`apps_list`)

## Connector Listing Strategy (Directory + MCP Accessibility)

The app-server's `connectors::list_connectors` function (ChatGPT client crate) merges:

1) All connectors from the ChatGPT connectors directory (available to the user), and
2) "Accessible" connectors derived from `codex_apps` MCP tools.

Anchor:
- `codex/codex-rs/chatgpt/src/connectors.rs:41` (`list_connectors`)

### 1) ChatGPT directory listing (all connectors)

The directory listing flow:

- Initializes ChatGPT token from `CODEX_HOME/auth.json` via `AuthManager`.
- Calls the ChatGPT backend API:
  - `/connectors/directory/list?tier=categorized` (paged via `token=...`)
  - optionally `/connectors/directory/list_workspace` for workspace accounts
- Normalizes/merges duplicate IDs, fills `install_url`, and sorts results.

Anchors:
- `codex/codex-rs/chatgpt/src/connectors.rs:55` (`list_all_connectors`)
- `codex/codex-rs/chatgpt/src/connectors.rs:90` (`list_directory_connectors`)
- `codex/codex-rs/chatgpt/src/connectors.rs:119` (`list_workspace_connectors`)

ChatGPT HTTP request details:
- uses `config.chatgpt_base_url` (default: `https://chatgpt.com/backend-api/`)
- adds bearer auth with `token.access_token`
- adds header `chatgpt-account-id: <account_id>`

Anchors:
- `codex/codex-rs/core/src/config/mod.rs:306` (`chatgpt_base_url`)
- `codex/codex-rs/chatgpt/src/chatgpt_client.rs:21` (`chatgpt_get_request_with_timeout`)
- `codex/codex-rs/chatgpt/src/chatgpt_token.rs:21` (`init_chatgpt_token_from_auth`)

### 2) MCP-derived accessibility (accessible connectors)

The accessibility signal is derived by spinning up an ephemeral MCP connection manager that
includes only the synthetic `codex_apps` server, then reading tool metadata:

- `with_codex_apps_mcp(HashMap::new(), true, auth, config)` injects a server named `codex_apps`
  whose transport is streamable HTTP and whose headers include:
  - `Authorization: Bearer <chatgpt_token>`
  - `ChatGPT-Account-ID: <account_id>`
  - or `CODEX_CONNECTORS_TOKEN` env var if present (replaces direct headers)
- `list_all_tools()` returns tools tagged with `connector_id`/`connector_name`, which are then
  mapped to `AppInfo { is_accessible: true }`.

Anchors:
- `codex/codex-rs/core/src/connectors.rs:20` (`list_accessible_connectors_from_mcp_tools`)
- `codex/codex-rs/core/src/mcp/mod.rs:31` (`CODEX_APPS_MCP_SERVER_NAME = "codex_apps"`)
- `codex/codex-rs/core/src/mcp/mod.rs:53` (`codex_apps_mcp_http_headers`)
- `codex/codex-rs/core/src/mcp/mod.rs:68` (`codex_apps_mcp_url`)

## Desktop Coupling Notes (DMG Perspective)

- The desktop login flow persists ChatGPT auth to `CODEX_HOME/auth.json`, which the CLI reads back
  via `AuthManager` to call the ChatGPT connectors directory and to authenticate the `codex_apps`
  MCP server.
- In this extracted desktop renderer bundle, a plain string search did not find `app/list`, so the
  desktop UI may not call it directly in this build even though it is available in the bundled
  `codex` backend.

Related docs:
- `docs/38-auth-status-token-cache-and-account-info.md` (token storage + JWT claim extraction)
- `docs/39-login-v2-account-login-start-cancel-and-completed.md` (login persistence into auth.json)
- `docs/42-mcp-server-status-list-and-snapshot.md` (MCP snapshot + `codex_apps` injection)

