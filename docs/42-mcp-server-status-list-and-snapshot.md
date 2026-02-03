# MCP Server Status Snapshot (`mcpServerStatus/list`)

Codex Desktop's MCP settings UI needs a "catalog" view of configured MCP servers, including:
- auth status (logged in vs not),
- available tools (by server),
- available resources + resource templates.

Rather than deriving this from local config alone, the desktop calls `codex app-server`
`mcpServerStatus/list`, which builds a live snapshot by initializing MCP connections and listing
capabilities.

This is a direct coupling point between the Electron UI and the open-source `codex` MCP stack.

## Renderer: `listMcpServers` Wrapper + In-flight Deduping

The renderer app-server manager exposes:

- `listMcpServers(params)` -> JSON-RPC `mcpServerStatus/list`

It also caches in-flight promises by `JSON.stringify(params)` to avoid duplicate concurrent calls
for the same `{ cursor, limit }`.

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`listMcpServers(...)` and `mcpServerStatusPromises`)

## Renderer: MCP Settings Polling Behavior

The MCP settings UI fetches a first page (limit 100) with a short staleness window:

- `Ye.listMcpServers({ cursor: null, limit: 100 })`
- `staleTime: FIVE_SECONDS`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2294` (`useListMcpServersStatus`)

## Protocol Shapes (Generated JSON Schema)

Params:
- `docs/_generated/app-server-schema/v2/ListMcpServerStatusParams.json`
  - `cursor?: string | null`
  - `limit?: number | null`

Response:
- `docs/_generated/app-server-schema/v2/ListMcpServerStatusResponse.json`
  - `data: McpServerStatus[]`
  - `nextCursor?: string | null`

Each `McpServerStatus` includes:
- `name: string`
- `authStatus: "unsupported" | "notLoggedIn" | "bearerToken" | "oAuth"`
- `tools: { [toolName: string]: Tool }`
- `resources: Resource[]`
- `resourceTemplates: ResourceTemplate[]`

## Open-Source Implementation (`codex`)

### Request handler

The app-server routes `mcpServerStatus/list` to `list_mcp_server_status(...)`, which spawns a task
that:

1. Calls `collect_mcp_snapshot(&config)` to build a live MCP snapshot.
2. Groups tools by server name (tool names are qualified as `mcp__<server>__<tool>`).
3. Builds the response page using a numeric cursor (stringified index).

Anchors:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:521` (`ClientRequest::McpServerStatusList` dispatch)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:3186` (`list_mcp_server_status_task`)

### Snapshot details: ephemeral connection manager + ReadOnly sandbox

`collect_mcp_snapshot` (core) constructs an ephemeral `McpConnectionManager`, initializes it with
the effective MCP servers, then lists tools/resources/templates. Key details:

- Uses `SandboxPolicy::ReadOnly` for snapshot collection (safest default).
- Builds auth status entries via `compute_auth_statuses(...)` and includes them in the snapshot.
- Cancels startup via a cancellation token after collection.

Anchor:
- `codex/codex-rs/core/src/mcp/mod.rs:140` (`collect_mcp_snapshot`)

### Hidden coupling: synthetic `codex_apps` MCP server

The effective MCP server map is not only the user's `mcp_servers` table:

- If `Feature::Apps` is enabled, `effective_mcp_servers(...)` injects a synthetic server named
  `codex_apps` (streamable HTTP) whose URL is derived from `chatgpt_base_url`, and whose auth
  headers come from the current ChatGPT token/account id (or `CODEX_CONNECTORS_TOKEN` env var).

This means `mcpServerStatus/list` can surface `codex_apps` even if the user never explicitly
configured it in `config.toml`.

Anchors:
- `codex/codex-rs/core/src/mcp/mod.rs:31` (`CODEX_APPS_MCP_SERVER_NAME = "codex_apps"`)
- `codex/codex-rs/core/src/mcp/mod.rs:128` (`effective_mcp_servers`)
- `codex/codex-rs/core/src/mcp/mod.rs:53` (`codex_apps_mcp_http_headers` uses bearer token + `ChatGPT-Account-ID`)
- `codex/codex-rs/core/src/mcp/mod.rs:68` (`codex_apps_mcp_url` base URL rewriting rules)

## Notes / Observations

- Although schema describes `cursor` as "opaque", the current open-source implementation treats it
  as a stringified integer index into a sorted server-name list.
- Desktop UI also supports initiating login for servers that report `authStatus: "notLoggedIn"`
  via `mcpServer/oauth/login` (see `docs/41-mcp-server-oauth-login-flow.md`).
