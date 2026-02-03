# M-17 Approvals + Server-Initiated Requests (CLI -> Desktop UI) - DDD Requirements Mirror

This document mirrors `docs/17-approvals-and-server-requests.md` by re-walking the app-server
contract (generated schema + codex-cli docs) and the Desktop Shell bridge behavior, then
translating the result into DDD-oriented integration requirements.

## Sources and traceability

Primary source notes:
- `docs/17-approvals-and-server-requests.md`

Published Language: server-initiated request union:
- `docs/_generated/app-server-schema/ServerRequest.json` (method union and per-method params)

Method-specific params/response schemas (selected):
- `docs/_generated/app-server-schema/CommandExecutionRequestApprovalParams.json`
- `docs/_generated/app-server-schema/CommandExecutionRequestApprovalResponse.json`
- `docs/_generated/app-server-schema/FileChangeRequestApprovalParams.json`
- `docs/_generated/app-server-schema/FileChangeRequestApprovalResponse.json`
- `docs/_generated/app-server-schema/ApplyPatchApprovalParams.json`
- `docs/_generated/app-server-schema/ApplyPatchApprovalResponse.json`
- `docs/_generated/app-server-schema/ExecCommandApprovalParams.json`
- `docs/_generated/app-server-schema/ExecCommandApprovalResponse.json`
- `docs/_generated/app-server-schema/ToolRequestUserInputParams.json`
- `docs/_generated/app-server-schema/ToolRequestUserInputResponse.json`
- `docs/_generated/app-server-schema/DynamicToolCallParams.json`
- `docs/_generated/app-server-schema/DynamicToolCallResponse.json`
- `docs/_generated/app-server-schema/ChatgptAuthTokensRefreshParams.json`
- `docs/_generated/app-server-schema/ChatgptAuthTokensRefreshResponse.json`

Semantics (codex-cli source docs):
- `codex/codex-rs/app-server/README.md:513` (approvals are server-initiated JSON-RPC requests)
- `codex/codex-rs/app-server/README.md:520` (commandExecution approval ordering)
- `codex/codex-rs/app-server/README.md:529` (fileChange approval ordering)

Desktop Shell bridge (CLI -> windows broadcast; windows -> CLI response forwarding):
- Server request broadcast to windows: `codex_app_asar/.vite/build/main.js:528`
  - `this.broadcastToWindows({ type: "mcp-request", request: serverRequest })`
- Window response forwarding: `codex_app_asar/.vite/build/main.js:533`
  - `case "mcp-response": await this.mcpConnection.handleClientResponse(payload.response)`
- Response write to backend transport (JSONL): `codex_app_asar/.vite/build/main.js:527`
  - `handleClientResponse(response) -> sendMessage({ id: response.id, result: response.result })`

Cross-references (mirror set):
- `docs/M-10-app-server-protocol.md` (Published Language framing)
- `docs/M-15-codex-cli-bridge.md` (spawn/JSONL transport + `mcp-*` envelopes)

Reproduction commands (selected):
```bash
# Enumerate server-request methods in the Published Language
cat docs/_generated/app-server-schema/ServerRequest.json | rg '\"enum\": \\[' -n

# Confirm Desktop Shell broadcasts server requests as mcp-request
rg -n 'Server request received|broadcastToWindows\\(\\{type:\"mcp-request\"' codex_app_asar/.vite/build/main.js

# Confirm Desktop Shell forwards mcp-response payloads to handleClientResponse(...)
rg -n 'case\"mcp-response\"|handleClientResponse\\(' codex_app_asar/.vite/build/main.js

# Inspect approval decision unions
cat docs/_generated/app-server-schema/CommandExecutionRequestApprovalResponse.json
cat docs/_generated/app-server-schema/FileChangeRequestApprovalResponse.json
cat docs/_generated/app-server-schema/ExecCommandApprovalResponse.json
```

## Bounded context and purpose

Bounded context: Approvals and Server-Initiated Requests (Human-in-the-loop)

Purpose:
- Allow the Local Backend (codex app-server) to pause side effects and request an explicit decision
  from the user interface before proceeding.
- Reuse the same Published Language transport (JSONL/JSON-RPC-like messages over stdio) for:
  - approvals (commands, file changes, legacy exec/patch), and
  - other client-resolved requests (e.g., token refresh, dynamic tool calls, user input elicitation).

DDD framing:
- Approvals are policies that gate side effects. The policy is enforced in the backend, but the
  decision is delegated to the client UI via a server-initiated request.
- The Desktop Shell is an adapter/ACL that forwards server requests to renderer windows and
  forwards renderer responses back to the backend transport.

## Published language: ServerRequest method surface (validated)

The server->client request surface is defined by a method union:
- `docs/_generated/app-server-schema/ServerRequest.json`

Observed method values in this build (7):
- `item/commandExecution/requestApproval` (turn/start flow approvals)
- `item/fileChange/requestApproval` (turn/start flow approvals)
- `applyPatchApproval` (deprecated, legacy APIs)
- `execCommandApproval` (deprecated, legacy APIs)
- `item/tool/requestUserInput` (experimental elicitation)
- `item/tool/call` (dynamic tool call)
- `account/chatgptAuthTokens/refresh` (credential refresh)

Requirement:
- A client that implements the app-server Published Language must be able to receive and respond
  to any of the above methods, using the method-specific `params` schema and returning the
  method-specific response payload as the JSON-RPC `result`.

## Approval flows as policies (command/file side effects)

### Turn-scoped approvals (turn/start)

Command execution approval:
- Request: `item/commandExecution/requestApproval`
  - Required correlation keys: `threadId`, `turnId`, `itemId`
    (`docs/_generated/app-server-schema/CommandExecutionRequestApprovalParams.json`)
  - Optional UX fields: `command`, `cwd`, `commandActions`, `reason`, `proposedExecpolicyAmendment`
    (`docs/_generated/app-server-schema/CommandExecutionRequestApprovalParams.json`)
- Response payload: `decision` is a union, not just accept/decline:
  - `accept`, `acceptForSession`, `decline`, `cancel`, or
  - `acceptWithExecpolicyAmendment: { execpolicy_amendment: string[] }`
  (`docs/_generated/app-server-schema/CommandExecutionRequestApprovalResponse.json`)

File change approval:
- Request: `item/fileChange/requestApproval`
  - Required correlation keys: `threadId`, `turnId`, `itemId`
    (`docs/_generated/app-server-schema/FileChangeRequestApprovalParams.json`)
  - Optional UX fields: `reason`, `grantRoot` (unstable)
    (`docs/_generated/app-server-schema/FileChangeRequestApprovalParams.json`)
- Response payload: `decision` union:
  - `accept`, `acceptForSession`, `decline`, `cancel`
  (`docs/_generated/app-server-schema/FileChangeRequestApprovalResponse.json`)

Ordering guidance (from codex-cli docs):
- The backend emits the item first (`item/started`), then requests approval, then completes the
  item (`item/completed`) after receiving the decision.
  (`codex/codex-rs/app-server/README.md:520`, `codex/codex-rs/app-server/README.md:529`)

DDD interpretation:
- `item/*/requestApproval` is a domain policy checkpoint surfaced over the Published Language.
- `itemId` ties the approval decision to a specific side-effect item, while `threadId`/`turnId`
  scope the UI state to the active conversation context.

### Legacy approvals (deprecated APIs)

The Published Language also includes deprecated approval methods:
- `applyPatchApproval`
  - Request params include `conversationId` and `callId` (legacy correlation keys)
    (`docs/_generated/app-server-schema/ApplyPatchApprovalParams.json`)
  - Response uses `ReviewDecision` with legacy enum names:
    `approved`, `approved_for_session`, `denied`, `abort`, and `approved_execpolicy_amendment`
    (`docs/_generated/app-server-schema/ApplyPatchApprovalResponse.json`)
- `execCommandApproval`
  - Request params include `conversationId`, `callId`, `command[]`, `cwd`, `parsedCmd`
    (`docs/_generated/app-server-schema/ExecCommandApprovalParams.json`)
  - Response uses the same `ReviewDecision` union
    (`docs/_generated/app-server-schema/ExecCommandApprovalResponse.json`)

Requirement:
- Clients must either support these legacy methods (for backwards compatibility) or constrain
  themselves to backends/builds that will never emit them. The contract is authoritative in the
  schema, not in UI assumptions.

## Non-approval server requests (client-resolved work)

Dynamic tool call:
- Request: `item/tool/call` with `{ tool, arguments, callId, threadId, turnId }`
  (`docs/_generated/app-server-schema/DynamicToolCallParams.json`)
- Response: `{ success: boolean, output: string }`
  (`docs/_generated/app-server-schema/DynamicToolCallResponse.json`)

Tool user input (elicitation):
- Request: `item/tool/requestUserInput` includes `questions[]` and correlation keys
  (`docs/_generated/app-server-schema/ToolRequestUserInputParams.json`)
- Response: `{ answers: { [questionId]: { answers: string[] } } }`
  (`docs/_generated/app-server-schema/ToolRequestUserInputResponse.json`)

ChatGPT auth token refresh:
- Request: `account/chatgptAuthTokens/refresh` includes `reason` and optional `previousAccountId`
  (`docs/_generated/app-server-schema/ChatgptAuthTokensRefreshParams.json`)
- Response: `{ accessToken, idToken }`
  (`docs/_generated/app-server-schema/ChatgptAuthTokensRefreshResponse.json`)

DDD interpretation:
- These are server-initiated requests where the backend delegates an integration responsibility to
  the client context (UI + local platform integrations), while keeping the orchestration in the
  backend.

## Desktop Shell bridge requirements (integration adapter)

Observed bridge behavior:
- When the Desktop Shell receives a JSON object from the backend that matches the ServerRequest
  shape (`id`, `method`, `params`), it broadcasts it to renderer windows as:
  - `{ type: "mcp-request", request: serverRequest }`
  (`codex_app_asar/.vite/build/main.js:528`)
- Renderer windows respond by sending:
  - `{ type: "mcp-response", response: jsonRpcResponse }`
  and the Desktop Shell forwards it to the backend connection:
  - `handleClientResponse(response)`
  (`codex_app_asar/.vite/build/main.js:533`)
- The backend connection writes the response as JSONL with only `{ id, result }`:
  (`codex_app_asar/.vite/build/main.js:527`)

Requirements interpretation:
- The Desktop Shell must preserve the backend Published Language as nested payloads and act as an
  ACL for privileged transport:
  - renderer does not talk to stdio directly,
  - backend does not talk to Electron IPC directly.
- Server requests are broadcast at this layer; window targeting and UI selection policies (e.g.,
  only the active thread window responds) are client/UI responsibilities.

## Invariants and constraints

Contract invariants (Published Language):
- ServerRequest messages always contain `id`, `method`, `params` and are limited to the method set
  enumerated by `ServerRequest.json` for this build.
  (`docs/_generated/app-server-schema/ServerRequest.json`)

Bridge invariants (Desktop Shell implementation):
- Server requests are forwarded to windows via `mcp-request`.
  (`codex_app_asar/.vite/build/main.js:528`)
- Client responses are forwarded to the backend as `{ id, result }` (no error path observed for
  client->server responses in this adapter).
  (`codex_app_asar/.vite/build/main.js:527`)

## Open questions

- The codex-cli docs describe responding with `{ decision: "accept" | "decline" }` plus optional
  settings, but the generated schema defines richer decision unions (including `acceptForSession`,
  `cancel`, and execpolicy amendment objects). Treat the schema as authoritative and reconcile any
  client UX assumptions accordingly.

