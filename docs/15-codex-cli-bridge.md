# Codex Desktop <-> `codex app-server` Bridge

This document focuses on the **runtime coupling** between:
- the Electron desktop app (from `Codex.dmg`), and
- the embedded `codex` CLI (`codex app-server`) backend process.

Key idea: the desktop UI does **not** implement Codex logic directly. Instead, it spawns a
`codex app-server` process and speaks JSON-RPC-over-JSONL on stdio; the renderer exchanges JSON-RPC
messages with the main process using an internal `mcp-*` message envelope.

## Where The Bridge Lives
The per-host context (`wue`) wires the pieces together:
- `appServerConnection = new kse(messageChannel, { ... hostConfig ... })`
- The renderer-facing message handler (`Sue`) holds that connection as `this.mcpConnection`

Source: `codex_app_asar/.vite/build/main.js:534`

## Renderer -> Main: Forward JSON-RPC Messages
The renderer sends desktop-internal messages of type:
- `mcp-request` (client->server JSON-RPC request)
- `mcp-notification` (client->server JSON-RPC notification)
- `mcp-response` (client->server JSON-RPC response, used for server-initiated requests like approvals)

The main process forwards these to the app-server connection:
```js
case "mcp-request":      await this.mcpConnection.handleClientRequest(webContents, msg.request);
case "mcp-notification": await this.mcpConnection.handleClientNotification(msg.request);
case "mcp-response":     await this.mcpConnection.handleClientResponse(msg.response);
```

Source: `codex_app_asar/.vite/build/main.js:533`

## Main -> CLI: Spawn + JSONL Transport
The bridge spawns `codex app-server` via `child_process.spawn` and uses `readline` to parse stdout
line-by-line as JSON:
- `spawn(executablePath, args, { stdio: ["pipe","pipe","pipe"], env })`
- `readline.createInterface({ input: proc.stdout }).on("line", line => handleIncomingLine(line))`

Source: `codex_app_asar/.vite/build/main.js:527` (search for `"Spawning Codex CLI"`)

### Environment
When spawning, it sets (at least):
- `RUST_LOG` (defaulting to `warn`)
- `CODEX_INTERNAL_ORIGINATOR_OVERRIDE = "Codex Desktop"`

Source: `codex_app_asar/.vite/build/main.js:527`

### CLI Resolution (Local vs SSH)
The bridge resolves what to spawn as:
1) If `hostConfig.codex_cli_command` is set, use it as `[executablePath, ...args]`
2) Else find a local `codex` binary and run:
   - `codex app-server --analytics-default-enabled`

It also supports environment overrides for the local CLI path:
- `CODEX_CLI_PATH` / `CUSTOM_CLI_PATH`

Source: `codex_app_asar/.vite/build/main.js:530` (search for `resolveCliCommand(){`)

This is how the same UI can talk to:
- a local embedded `codex` binary, or
- a remote `codex app-server` over SSH (by setting `codex_cli_command` to `ssh ... "codex app-server"`).

## Initialization Handshake (ClientInfo)
Immediately after spawn, the bridge sends an `initialize` request:
```json
{
  "id": "<constant request id>",
  "method": "initialize",
  "params": {
    "clientInfo": {
      "name": "Codex Desktop",
      "title": "Codex Desktop",
      "version": "<Electron app version>"
    }
  }
}
```

Source: `codex_app_asar/.vite/build/main.js:527` (search for `sendInitializeRequest(){`)

This matches the open-source `codex app-server` contract:
- JSONL over stdio
- JSON-RPC 2.0 semantics, `"jsonrpc":"2.0"` omitted
- must `initialize` before other methods

Source: `codex/codex-rs/app-server/README.md:19` and `codex/codex-rs/app-server/README.md:45`

## CLI -> Main: Message Classification + Routing
For each stdout line (JSON object), the bridge categorizes and routes:
- JSON-RPC **response** -> `routeResponse(...)`
- JSON-RPC **server request** (e.g., approvals) -> broadcast `{ type:"mcp-request", request }` to windows
- JSON-RPC **notification** -> broadcast `{ type:"mcp-notification", method, params }` to windows

Source: `codex_app_asar/.vite/build/main.js:527` (search for `handleIncomingLine(t){`)

### Response Routing
Responses are delivered either:
- back to the originating renderer request sender (`pendingRequests`), or
- to internal waiters (`internalResponseHandlers`) used by the desktop itself

Additionally, there is special handling for automation/archive flows:
- `thread/archive`, `thread/unarchive`, `turn/start` can trigger internal bookkeeping and UI refresh

Source: `codex_app_asar/.vite/build/main.js:527` (search for `routeResponse(t){`)

### Writing Messages
All messages to the CLI are written as JSON + newline (JSONL):
```js
proc.stdin.write(`${JSON.stringify(msg)}\n`)
```

Source: `codex_app_asar/.vite/build/main.js:527` (search for `sendMessage(t){`)

## Practical Implication For Architecture
The complete stack is:
1) Renderer UI (React bundle) speaks **desktop-internal IPC** to main (`mcp-*`, `terminal-*`, etc)
2) Main process acts as a router/supervisor:
   - spawns `codex app-server`
   - forwards JSON-RPC messages to/from the CLI
   - owns OS integrations (windows, terminal PTY, updates, keychain-ish services, file dialogs)
3) `codex app-server` implements the actual agent runtime, tools, and streaming turn/item events

For renderer-side details (how `mcp-request`/`mcp-response` are constructed, and which JSON-RPC
methods the UI references), see:
- `docs/20-renderer-app-server-client.md`
