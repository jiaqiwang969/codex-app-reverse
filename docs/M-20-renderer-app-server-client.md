# M-20 Renderer <-> App-Server Client (Webview Bundle) - DDD Requirements Mirror

This document mirrors `docs/20-renderer-app-server-client.md` by re-walking the renderer-side
client logic inside the webview bundle and translating it into DDD-oriented integration
requirements (bounded context, published language/contract consumption, policies, invariants).

## Sources and traceability

Primary source notes:
- `docs/20-renderer-app-server-client.md`

Primary artifacts (renderer bundle):
- `codex_app_asar/webview/assets/index-C4i7VkvA.js`
  - Server notification handler: `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`onNotification(...)`)
  - Server request handler: `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`onRequest(...)`)
  - Client request sender: `codex_app_asar/webview/assets/index-C4i7VkvA.js:182` (`sendRequest(...)` + `mcp-request`)
  - Client response sender (server-initiated requests): `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` and `:182` (`mcp-response`)

Published language (authoritative contract surface):
- `docs/_generated/app-server-schema/ClientRequest.json` (56 client->server methods)
- `docs/_generated/app-server-schema/ServerRequest.json` (7 server->client request methods)
- `docs/_generated/app-server-schema/ServerNotification.json` (31 server->client notification methods)

Cross references (transport + protocol framing):
- `docs/M-10-app-server-protocol.md` (published language framing)
- `docs/M-14-electron-message-protocol.md` and `docs/M-15-codex-cli-bridge.md` (desktop-internal forwarding envelopes)
- `docs/M-17-approvals-and-server-requests.md` (approval decision shapes and policies)

## Bounded context and purpose

Bounded context: Renderer UI (Webview Client)

Component (within the renderer context): Renderer App-Server Client

Purpose:
- Provide an in-renderer application-layer facade for invoking the App-Server published language
  (`ClientRequest` methods) and awaiting results.
- Consume server-originated integration events (`ServerNotification`) to maintain a UI projection
  (conversation/turn/item state) and fan out updates to UI subscribers.
- Consume server-originated interactive requests (`ServerRequest`) that require user input (e.g.,
  approvals) and emit the chosen response back to the App-Server.

DDD framing:
- The renderer is downstream of the App-Server bounded context and largely acts as a Conformist to
  the App-Server Published Language (`docs/_generated/app-server-schema/**`).
- The renderer client is an application service + projection builder, not a domain model of the
  backend; it translates protocol messages into UI-facing state and callbacks.

## Ports and adapters (integration points)

### Upstream port: App-Server Published Language

Contract:
- Requests are selected by `method` strings from `ClientRequest` and carry method-specific `params`
  (see `docs/_generated/app-server-schema/ClientRequest.json`).
- The server emits:
  - notifications by `method` strings from `ServerNotification`
    (`docs/_generated/app-server-schema/ServerNotification.json`)
  - server-initiated requests by `method` strings from `ServerRequest`
    (`docs/_generated/app-server-schema/ServerRequest.json`)

### Transport adapter: Desktop-internal message bus (`mcp-*` envelopes)

The renderer does not speak stdio JSONL directly. It dispatches desktop-internal message types:
- `mcp-request` for client->server requests (renderer emits `request:{id,method,params}`).
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:182`)
- `mcp-response` for client->server responses to server-initiated requests (renderer emits
  `response:{id,result}`).
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`, `codex_app_asar/webview/assets/index-C4i7VkvA.js:182`)

The Desktop Shell is the transport/ACL that forwards these envelopes to/from the backend (see
`docs/M-15-codex-cli-bridge.md` and `docs/M-18-app-server-connection-internals.md`).

## Application responsibilities (renderer-side)

### 1) Client->server request correlation and timeout policy

Observed behavior:
- The renderer client generates a request id using `v4()` and stores promise resolvers in a
  `requestPromises` map keyed by id.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:182`)
- If `timeoutMs` is provided, the client starts a timer and rejects the promise with
  `new Error("Timeout")` when it elapses.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:182`)
- On response:
  - `onResult(id, result)` resolves and removes the stored promise; missing ids are logged.
    (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`)
  - `onError(id, error)` rejects and removes the stored promise.
    (`codex_app_asar/webview/assets/index-C4i7VkvA.js:182`)

Requirements interpretation:
- The renderer must treat `RequestId` as a correlation key and provide "exactly once resolve or
  reject" semantics per outbound request id.
- Timeouts are a client-side policy; they do not cancel server work by themselves (no cancellation
  signal is observed in this layer).

### 2) Server->client notifications as integration events (projection updates)

Observed behavior:
- The renderer processes server notifications in a large `switch` over `method` and updates its
  in-memory conversation/turn/item projection accordingly.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`, `onNotification(...)`)

Examples of notification families handled:
- Thread/turn lifecycle: `thread/started`, `turn/started`, `turn/completed`, `turn/diff/updated`,
  `turn/plan/updated`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`)
- Item lifecycle and streaming deltas: `item/started`, `item/completed`, `item/agentMessage/delta`,
  `item/plan/delta`, `item/reasoning/*`, `item/commandExecution/outputDelta`, `item/mcpToolCall/progress`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`)
- Account/config UX: `account/updated`, `account/login/completed`, `account/rateLimits/updated`,
  `deprecationNotice`, `configWarning`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`)
- Error notifications: `error` (creates an error item for the turn).
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`)

Requirements interpretation:
- The renderer maintains a denormalized read model ("projection") driven by server notifications.
- The read model is designed for UI responsiveness (incremental deltas) rather than full replay of
  backend state.

### 3) Server-initiated requests (human-in-the-loop)

Observed behavior (`onRequest(...)`):
- Approval requests:
  - `item/commandExecution/requestApproval`
  - `item/fileChange/requestApproval`
  are recorded into the conversation state's `requests` list and trigger approval listeners.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`)
- Tool elicitation request:
  - `item/tool/requestUserInput`
  is recorded into the conversation state's `requests` list and may create a synthetic UI item.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`)
- Dynamic tool call request:
  - `item/tool/call`
  is explicitly rejected with `{ success: false, output: "Dynamic tools are not supported in this client." }`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`)
- Legacy request types:
  - `applyPatchApproval`
  - `execCommandApproval`
  are logged as ignored.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`)
- `account/chatgptAuthTokens/refresh` is present in the method switch but behavior is not expanded
  in the source notes.
  (`docs/20-renderer-app-server-client.md`, see also method presence in `codex_app_asar/webview/assets/index-C4i7VkvA.js:181`)

Observed behavior (replying):
- Approval decisions are replied via `mcp-response` as `{ id: <requestId>, result: { decision } }`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:182`)
- User input is replied via `mcp-response` as `{ id: <requestId>, result: <userInputResult> }`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:182`)

Requirements interpretation:
- The renderer owns the "interactive decision" loop for server requests: store the request in the
  UI projection, surface it via UI callbacks, and emit a response selected by the user.
- The renderer enforces a local capability policy: dynamic tool execution is not supported by
  this client and must not be attempted in-process.

## Contract surface: method coverage (static string scan)

This section mirrors the coverage tables in `docs/20-renderer-app-server-client.md`. The method
lists come from the generated schema, and "referenced vs not referenced" is determined by static
string presence in `codex_app_asar/webview/assets/index-C4i7VkvA.js` (line numbers are the first
line where the string occurs).

### ClientRequest methods referenced by renderer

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

### ClientRequest methods not referenced by renderer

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

### ServerRequest methods referenced by renderer

Count: 7 / 7

| method | first_line |
|---|---|
| item/commandExecution/requestApproval | 157 |
| item/fileChange/requestApproval | 157 |
| item/tool/requestUserInput | 157 |
| item/tool/call | 157 |
| account/chatgptAuthTokens/refresh | 157 |
| applyPatchApproval | 157 |
| execCommandApproval | 157 |

### ServerNotification methods referenced by renderer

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

### ServerNotification methods not referenced by renderer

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

## Invariants and constraints

- The renderer must correlate every app-server request by `id`; responses without a matching
  pending promise are treated as an error (logged).
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`)
- If `timeoutMs` is configured for a request, the request must either resolve/reject before the
  timer fires or be rejected with `Error("Timeout")` and cleaned up from `requestPromises`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:182`)
- Approval and user-input server requests must contain a `threadId` string; missing `threadId`
  causes the request to be rejected locally (logged and returned early).
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`)
- Dynamic tool execution (`item/tool/call`) is not supported by this renderer client and must be
  answered with a failure response.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:181`)

## Observability and reproduction (selected)

```bash
# Confirm renderer dispatches app-server requests via mcp-request
rg -n 'messageBus\\.dispatchMessage\\(\"mcp-request\"' codex_app_asar/webview/assets/index-C4i7VkvA.js | head

# Confirm renderer replies to server-initiated requests via mcp-response
rg -n 'messageBus\\.dispatchMessage\\(\"mcp-response\"' codex_app_asar/webview/assets/index-C4i7VkvA.js | head

# Recompute method-coverage tables by scanning schema method unions vs bundle string presence
python - <<'PY'
import json
from pathlib import Path

bundle_lines = Path('codex_app_asar/webview/assets/index-C4i7VkvA.js').read_text('utf-8', errors='replace').splitlines()

def schema_methods(p):
  s = json.loads(Path(p).read_text('utf-8'))
  out=[]
  for entry in s.get('oneOf', []):
    try:
      out.append(entry['properties']['method']['enum'][0])
    except Exception:
      pass
  return out

def first_line(m):
  for i, line in enumerate(bundle_lines, 1):
    if m in line:
      return i
  return None

for schema in [
  'docs/_generated/app-server-schema/ClientRequest.json',
  'docs/_generated/app-server-schema/ServerRequest.json',
  'docs/_generated/app-server-schema/ServerNotification.json',
]:
  methods=schema_methods(schema)
  found=[(m, first_line(m)) for m in methods if first_line(m) is not None]
  missing=[m for m in methods if first_line(m) is None]
  print(schema, 'total', len(methods), 'found', len(found), 'missing', len(missing))
PY
```

## Open questions

- What is the expected end-to-end behavior for `account/chatgptAuthTokens/refresh` in this build
  (the method is present but not expanded in the source notes)?
- Is dynamic tool call support expected to be added to this renderer client, or is it expected to
  remain unsupported and be handled elsewhere (e.g., Desktop Shell or backend-only)?

