# M-15 Codex Desktop <-> `codex app-server` Bridge - DDD Requirements Mirror

This document mirrors `docs/15-codex-cli-bridge.md` by re-walking the Desktop Shell bridge that
spawns and communicates with `codex app-server`, then translating the result into DDD-oriented
integration requirements (bounded contexts, ports/adapters, published language, policies).

## Sources and traceability

Primary source notes:
- `docs/15-codex-cli-bridge.md`

Composition root (per-host context wires the bridge):
- `codex_app_asar/.vite/build/main.js:534`
  - `this.appServerConnection = new kse(messageChannel, { ... hostConfig ... })`
  - `this.messageHandler = new Sue(..., this.appServerConnection, ...)`

Renderer -> Desktop Shell forwarding (Desktop internal protocol -> bridge):
- `codex_app_asar/.vite/build/main.js:533`
  - `case "mcp-request": await this.mcpConnection.handleClientRequest(webContents, payload.request)`
  - `case "mcp-notification": await this.mcpConnection.handleClientNotification(payload.request)`
  - `case "mcp-response": await this.mcpConnection.handleClientResponse(payload.response)`

Backend process selection (local vs override command, default args):
- `codex_app_asar/.vite/build/main.js:530` (`resolveCliCommand()`, `resolveLocalCliExecutable()`)

Backend transport (spawn + JSONL parsing + initialize handshake + routing):
- `codex_app_asar/.vite/build/main.js:527` (spawn + env: `RUST_LOG`, `CODEX_INTERNAL_ORIGINATOR_OVERRIDE`)
- `codex_app_asar/.vite/build/main.js:528` (`sendInitializeRequest()`, stdout line parsing, message classification)
- `codex_app_asar/.vite/build/main.js:529` (`sendMessage()` writes JSON + newline)

Backend Published Language contract (open-source reference in this repo):
- `codex/codex-rs/app-server/README.md:22` (JSONL over stdio; JSON-RPC 2.0 semantics; `"jsonrpc":"2.0"` omitted)
- `codex/codex-rs/app-server/README.md:45` (initialize-first lifecycle requirement; pre-init requests rejected)
- `codex/codex-rs/app-server/README.md:53` (initialize rules and `clientInfo` usage)

Cross-references (mirror set):
- `docs/M-10-app-server-protocol.md` (app-server Published Language)
- `docs/M-13-hosts-and-ssh.md` (hostConfig and SSH remote mode)
- `docs/M-14-electron-message-protocol.md` (Desktop internal message protocol and `mcp-*` types)

Reproduction commands (selected):
```bash
# Bridge wiring (per-host context, connection + message handler)
rg -n 'appServerConnection=new kse\\(|messageHandler=new Sue\\(' codex_app_asar/.vite/build/main.js

# Renderer -> main MCP forwarding (in electron-message-handler switch)
rg -n 'case\"mcp-request\"|handleClientRequest|handleClientNotification|handleClientResponse' \
  codex_app_asar/.vite/build/main.js

# Backend spawn + initialize + JSONL parsing
rg -n 'Spawning Codex CLI|sendInitializeRequest\\(\\)|createInterface\\(\\{input:|handleIncomingLine\\(' \
  codex_app_asar/.vite/build/main.js

# CLI resolution policy (override vs local; --analytics-default-enabled)
rg -n 'resolveCliCommand\\(\\)|codex_cli_command|--analytics-default-enabled|CODEX_CLI_PATH|CUSTOM_CLI_PATH' \
  codex_app_asar/.vite/build/main.js
```

## Bounded context and purpose

Bounded contexts involved:
- Desktop Shell (Electron main process): privileged orchestrator and integration hub.
- Desktop Internal Messaging (Renderer <-> Desktop Shell): internal published language for UI to
  request privileged operations (see `docs/M-14-electron-message-protocol.md`).
- Local Backend (codex app-server): backend runtime speaking a JSON-RPC-like Published Language
  over JSONL stdio (see `docs/M-10-app-server-protocol.md`).

Purpose of the bridge:
- Provide a per-host backend session by spawning (or otherwise obtaining) a stdio stream that
  speaks the app-server Published Language.
- Mediate and translate between:
  - renderer-visible `mcp-*` envelopes (Desktop Internal Messaging), and
  - app-server JSON-RPC-like messages (Published Language).
- Route backend-originated notifications/requests to renderer windows, while correlating responses
  to the original initiating window (when applicable).

DDD framing:
- The bridge is an Anti-Corruption Layer (ACL) and adapter: it preserves the app-server Published
  Language as a nested payload while enforcing Desktop Shell policies (host selection, lifecycle,
  multi-window broadcast).

## Published language and message mapping (Desktop internal <-> app-server)

Backend Published Language:
- JSONL over stdio, JSON-RPC 2.0 semantics with omitted `"jsonrpc":"2.0"`.
  (`codex/codex-rs/app-server/README.md:22`)

Desktop-internal carrier (envelope):
- `mcp-request`, `mcp-notification`, `mcp-response` are Desktop-internal `type` values that carry
  nested JSON-RPC-like objects across the renderer/main boundary.
  (`codex_app_asar/.vite/build/main.js:533`, `codex_app_asar/.vite/build/main.js:528`)

Direction-specific payload shapes (validated in this build):

Renderer -> Desktop Shell (client traffic forwarded to backend):
- `mcp-request`: `{ type: "mcp-request", request: <ClientRequest> }`
- `mcp-notification`: `{ type: "mcp-notification", request: <ClientNotification> }`
- `mcp-response`: `{ type: "mcp-response", response: <ClientResponse> }`
Source: `codex_app_asar/.vite/build/main.js:533`.

Desktop Shell -> renderer windows (backend traffic forwarded to UI):
- `mcp-request`: `{ type: "mcp-request", request: <ServerRequest> }`
- `mcp-notification`: `{ type: "mcp-notification", method: string, params: any }`
- `mcp-response`: `{ type: "mcp-response", message: <JSON-RPC response|error> }`
Source: `codex_app_asar/.vite/build/main.js:528`.

Requirements interpretation:
- The Desktop Shell owns the ACL boundary: renderer code never reads/writes the stdio stream
  directly, and never spawns the backend process.
- The Desktop Shell must maintain compatibility with both contracts:
  - Desktop Internal Messaging shapes (`mcp-*` envelopes), and
  - the app-server Published Language (JSON-RPC-like messages).

## Backend session lifecycle (policies and invariants)

CLI resolution policy (local vs override command):
- If `hostConfig.codex_cli_command` is present and non-empty, the Desktop Shell uses it as the
  `[executablePath, ...args]` to spawn.
  (`codex_app_asar/.vite/build/main.js:530`)
- Otherwise it resolves a local `codex` executable via:
  - `CODEX_CLI_PATH` / `CUSTOM_CLI_PATH` overrides, and
  - bundled candidate paths under `process.resourcesPath` and `app.asar.unpacked`.
  (`codex_app_asar/.vite/build/main.js:530`)
- For the local path, it defaults to:
  - `codex app-server --analytics-default-enabled`
  (`codex_app_asar/.vite/build/main.js:530`)

Spawn policy (local transport):
- The Desktop Shell spawns with env overlays including:
  - `RUST_LOG` defaulting to `warn`
  - `CODEX_INTERNAL_ORIGINATOR_OVERRIDE` (desktop originator string)
  (`codex_app_asar/.vite/build/main.js:527`)

Initialize-first invariant:
- The Desktop Shell sends an `initialize` request immediately after establishing the transport:
  - `method: "initialize"`
  - `params.clientInfo = { name: "Codex Desktop", title: "Codex Desktop", version: appVersion }`
  (`codex_app_asar/.vite/build/main.js:528`)
- The backend contract requires this handshake before any other method; other requests are
  rejected pre-initialize.
  (`codex/codex-rs/app-server/README.md:45`, `codex/codex-rs/app-server/README.md:53`)

Transport framing invariant (JSONL):
- Outbound messages are written as `JSON.stringify(msg) + "\\n"` to stdin.
  (`codex_app_asar/.vite/build/main.js:529`)
- Inbound messages are read line-by-line from stdout and parsed as JSON objects.
  (`codex_app_asar/.vite/build/main.js:528`)

## Routing and correlation (bridge responsibilities)

Message classification and fan-out:
- Backend responses are correlated to requests using `id` and routed via:
  - `pendingRequests` (renderer-initiated requests), and
  - `internalResponseHandlers` (Desktop Shell initiated requests).
  (`codex_app_asar/.vite/build/main.js:528`)
- Backend server requests are broadcast to renderer windows as `mcp-request`.
  (`codex_app_asar/.vite/build/main.js:528`)
- Backend notifications are broadcast as `mcp-notification` with `method` and `params`.
  (`codex_app_asar/.vite/build/main.js:528`)

Renderer -> backend forwarding:
- The Desktop Shell message handler forwards renderer-sent `mcp-request` and `mcp-notification`
  payloads into the app-server connection, and forwards renderer `mcp-response` payloads as
  responses to backend server requests (e.g., approvals).
  (`codex_app_asar/.vite/build/main.js:533`)

Observed special-case response policies (internal bookkeeping):
- `routeResponse(...)` contains method-specific side effects for:
  - `turn/start`
  - `thread/archive`
  - `thread/unarchive`
  (`codex_app_asar/.vite/build/main.js:528`)
This indicates the Desktop Shell is not a pure transport adapter; it also coordinates UI refresh
and automation/archive-related state.

## Ports and adapters (integration architecture)

Ports (capabilities the Desktop Shell requires):
- BackendTransportPort: obtain a bidirectional stdio stream speaking the app-server protocol.
- BackendSessionPort: manage lifecycle (start/stop), enforce initialize-first invariant.
- WindowBroadcastPort: broadcast backend events to renderer windows.
- HostCommandPort: choose the appropriate spawn command from `hostConfig`.

Adapters (observed):
- Local process adapter: `spawn(executablePath, args, { env, stdio })` + JSONL parser.
  (`codex_app_asar/.vite/build/main.js:527`, `codex_app_asar/.vite/build/main.js:528`)
- Host override adapter: `hostConfig.codex_cli_command` provides an alternate spawn command,
  including SSH-based transports (see `docs/M-13-hosts-and-ssh.md`).
  (`codex_app_asar/.vite/build/main.js:530`)
- Renderer IPC adapter: `mcp-*` envelopes carried over the Desktop Internal Messaging protocol.
  (`codex_app_asar/.vite/build/main.js:533`, `codex_app_asar/.vite/build/main.js:528`)

## Open questions

- The renderer-side shaping of `mcp-response` payloads (the `{response: ...}` form) is outside
  this layer; reconcile with the renderer app-server client implementation in
  `docs/20-renderer-app-server-client.md`.
- The bridge has multiple internal special cases (automation and archive flows); determine whether
  these should be treated as "Desktop Shell application policies" or extracted into an explicit
  local application service contract as the docs evolve.

