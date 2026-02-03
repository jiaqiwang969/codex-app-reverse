# MCP Server OAuth Login (`mcpServer/oauth/login`)

Codex Desktop supports authenticating configured MCP servers via an OAuth browser flow. The
desktop UI triggers `codex app-server` to start the login, opens the returned authorization URL
in the system browser, and then waits for the app-server to emit a completion notification.

This is a coupling point between:
- the renderer MCP settings UI (which initiates login and updates status),
- the Electron main process (which opens the browser), and
- the open-source Rust backend (which runs the local OAuth callback listener and persists creds).

## Renderer: Start Login + Open Browser

The renderer-side app-server client exposes:

- `loginMcpServer(params)` -> JSON-RPC `mcpServer/oauth/login`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`loginMcpServer`)

The MCP settings chunk wires the "Authenticate" button to:

1. Call `appServerManager.loginMcpServer({ name })`
2. If `authorizationUrl` is present, dispatch an internal IPC message to open the URL:
   - `dispatchMessage("open-in-browser", { url: authorizationUrl })`
3. Cache the URL per server name so repeat clicks can re-open without re-requesting.

Anchor (minified, single-line chunk):
- `codex_app_asar/webview/assets/mcp-settings-9_5v777Z.js:1` (function `R=async n=>{ ... await d.loginMcpServer({name:n}); ... dispatchMessage(\"open-in-browser\", ...) }`)

## Renderer: Completion Handling (Callback Fanout)

The app-server emits a completion notification:

- `mcpServer/oauthLogin/completed` with `{ name, success, error? }`

The renderer app-server manager converts this notification into a callback fanout:

- `addMcpLoginCallback(cb)` / `removeMcpLoginCallback(cb)`
- on notification: `mcpLoginCallbacks.forEach(cb => cb({ name, success, error? }))`

Anchors:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:180` (`addMcpLoginCallback`, `removeMcpLoginCallback`)
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`case "mcpServer/oauthLogin/completed": ... mcpLoginCallbacks ...`)

The MCP settings UI registers a callback, clears any cached authorization URL, and refreshes the
server status query when the flow completes (success or failure).

Anchor:
- `codex_app_asar/webview/assets/mcp-settings-9_5v777Z.js:1` (`return d.addMcpLoginCallback(n)`)

## Protocol Shapes (Generated JSON Schema)

Start login:
- Params: `docs/_generated/app-server-schema/v2/McpServerOauthLoginParams.json`
- Response: `docs/_generated/app-server-schema/v2/McpServerOauthLoginResponse.json` (`authorizationUrl`)

Completion notification:
- `docs/_generated/app-server-schema/v2/McpServerOauthLoginCompletedNotification.json`

## Open-Source Implementation (`codex`)

### Request handler and notification

The `codex app-server` request dispatcher routes `mcpServer/oauth/login` to a handler that:

1. Loads latest effective config to find the named MCP server.
2. Validates the server transport is `StreamableHttp` (OAuth is only supported there).
3. Calls `perform_oauth_login_return_url(...)` to start the OAuth flow and get an authorization URL.
4. Spawns a task that waits for completion and then emits:
   - `ServerNotification::McpServerOauthLoginCompleted(...)`
5. Returns `McpServerOauthLoginResponse { authorization_url }` to the caller immediately.

Anchors:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:515` (`ClientRequest::McpServerOauthLogin` dispatch)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:3071` (`mcp_server_oauth_login`)

### Public method doc (open-source)

The open-source app-server README explicitly documents this flow:

Anchors:
- `codex/codex-rs/app-server/README.md:98` (`mcpServer/oauth/login`)
- `codex/codex-rs/app-server/README.md:686` (`mcpServer/oauthLogin/completed` notify)

