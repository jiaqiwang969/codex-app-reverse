# Renderer <-> App-Server Client (Webview Bundle)

This document inspects the *renderer-side* client logic inside the Electron webview bundle.

It focuses on how the renderer:
- sends JSON-RPC requests to `codex app-server` (via Electron main as a transport),
- handles server notifications,
- handles server-initiated requests (approvals / user input),
- and which JSON-RPC `method` values it actually references.

For the server-side runtime + dispatch mapping in the open-source `codex` tree, see:
- `docs/21-codex-app-server-runtime-dispatch.md`

## Where This Lives

- Renderer bundle: `codex_app_asar/webview/assets/index-C4i7VkvA.js`

Note: this JS is minified/bundled; many unrelated modules share lines. Line numbers here indicate the first occurrence of a string in the bundle.

## Transport: `messageBus` + `mcp-*` Envelopes

The renderer uses a message bus that dispatches desktop-internal messages. For the app-server JSON-RPC bridge it uses:
- `mcp-request` (client -> server request)
- `mcp-response` (client -> server response, used when server initiates a request)

Key anchors:

- `async sendRequest(`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:180`
- `messageBus.dispatchMessage("mcp-request"`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:182`
- `messageBus.dispatchMessage("mcp-response"`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:181`
- `Received server request`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:181`
- `Ignored legacy approval request`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:181`
- `Dynamic tools are not supported`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:181`

### Sending Requests

`sendRequest(method, params, {timeoutMs?})`:
- generates a UUID request id
- stores a promise in `requestPromises`
- optionally times out
- dispatches `{ type: "mcp-request", request: { id, method, params } }`

Source: `codex_app_asar/webview/assets/index-C4i7VkvA.js:180` and `codex_app_asar/webview/assets/index-C4i7VkvA.js:182`

### Responding To Server-Initiated Requests

When the server sends a JSON-RPC request (approvals / user input), the renderer responds by dispatching an `mcp-response` envelope with `{ id, result }`.

Source: `codex_app_asar/webview/assets/index-C4i7VkvA.js:181`

## Server-Initiated Requests: What The Renderer Handles

The renderer has explicit handling for (at least) these server request methods:
- approvals: `item/commandExecution/requestApproval`, `item/fileChange/requestApproval`
- tool elicitation: `item/tool/requestUserInput`
- dynamic tool call: `item/tool/call` (explicitly replied as unsupported in this client)
- legacy approvals: `applyPatchApproval`, `execCommandApproval` (logged as ignored)
- token refresh: `account/chatgptAuthTokens/refresh` (present in code; behavior not expanded here)

Anchors: `codex_app_asar/webview/assets/index-C4i7VkvA.js:181`, `codex_app_asar/webview/assets/index-C4i7VkvA.js:181`, `codex_app_asar/webview/assets/index-C4i7VkvA.js:181`

## JSON-RPC Method Coverage (Static String Scan)

Method lists are sourced from the generated app-server schema:
- `docs/_generated/app-server-schema/ClientRequest.json`
- `docs/_generated/app-server-schema/ServerRequest.json`
- `docs/_generated/app-server-schema/ServerNotification.json`

### ClientRequest Methods Referenced By Renderer

Count: 30 / 56

| method | first_line |
|---|---|
| initialize | 26 |
| thread/start | 181 |
| thread/resume | 181 |
| thread/archive | 181 |
| thread/unarchive | 181 |
| thread/list | 181 |
| thread/read | 181 |
| skills/list | 181 |
| skills/config/write | 181 |
| turn/start | 181 |
| turn/interrupt | 181 |
| model/list | 181 |
| collaborationMode/list | 181 |
| mcpServer/oauth/login | 181 |
| mcpServerStatus/list | 181 |
| account/login/start | 181 |
| account/login/cancel | 181 |
| account/logout | 181 |
| feedback/upload | 181 |
| config/read | 181 |
| config/value/write | 181 |
| config/batchWrite | 181 |
| configRequirements/read | 181 |
| account/read | 181 |
| archiveConversation | 181 |
| interruptConversation | 181 |
| gitDiffToRemote | 181 |
| getUserSavedConfig | 181 |
| setDefaultModel | 181 |
| fuzzyFileSearch | 181 |

### ClientRequest Methods *Not* Referenced By Renderer

Count: 26 / 56

| method | first_line |
|---|---|
| thread/fork | - |
| thread/name/set | - |
| thread/rollback | - |
| thread/loaded/list | - |
| app/list | - |
| review/start | - |
| config/mcpServer/reload | - |
| account/rateLimits/read | - |
| command/exec | - |
| newConversation | - |
| getConversationSummary | - |
| listConversations | - |
| resumeConversation | - |
| forkConversation | - |
| sendUserMessage | - |
| sendUserTurn | - |
| addConversationListener | - |
| removeConversationListener | - |
| loginApiKey | - |
| loginChatGpt | - |
| cancelLoginChatGpt | - |
| logoutChatGpt | - |
| getAuthStatus | - |
| getUserAgent | - |
| userInfo | - |
| execOneOffCommand | - |

### ServerRequest Methods Referenced By Renderer

| method | first_line |
|---|---|
| item/commandExecution/requestApproval | 157 |
| item/fileChange/requestApproval | 157 |
| item/tool/requestUserInput | 157 |
| item/tool/call | 157 |
| account/chatgptAuthTokens/refresh | 157 |
| applyPatchApproval | 157 |
| execCommandApproval | 157 |

### ServerNotification Methods Referenced By Renderer

Count: 23 / 31

| method | first_line |
|---|---|
| error | 2 |
| thread/started | 181 |
| thread/tokenUsage/updated | 181 |
| turn/started | 181 |
| turn/completed | 181 |
| turn/diff/updated | 181 |
| turn/plan/updated | 181 |
| item/started | 181 |
| item/completed | 181 |
| item/agentMessage/delta | 181 |
| item/plan/delta | 181 |
| item/commandExecution/outputDelta | 181 |
| item/fileChange/outputDelta | 181 |
| item/mcpToolCall/progress | 181 |
| mcpServer/oauthLogin/completed | 181 |
| account/updated | 181 |
| account/rateLimits/updated | 181 |
| item/reasoning/summaryTextDelta | 181 |
| item/reasoning/summaryPartAdded | 181 |
| item/reasoning/textDelta | 181 |
| deprecationNotice | 181 |
| configWarning | 181 |
| account/login/completed | 181 |

### ServerNotification Methods *Not* Referenced By Renderer

Count: 8 / 31

| method | first_line |
|---|---|
| thread/name/updated | - |
| rawResponseItem/completed | - |
| item/commandExecution/terminalInteraction | - |
| thread/compacted | - |
| windows/worldWritableWarning | - |
| authStatusChange | - |
| loginChatGptComplete | - |
| sessionConfigured | - |
