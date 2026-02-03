# M-10 App-Server Protocol (Published Language) - DDD Requirements Mirror

This document mirrors `docs/10-app-server-protocol.md` while treating the app-server protocol as
a DDD "Published Language": a stable contract between the Local Backend (`codex app-server`) and
first-party clients (e.g., the Desktop Shell, other rich clients).

## Sources and traceability

Primary source notes:
- `docs/10-app-server-protocol.md`

Protocol specification (transport + lifecycle + primitives):
- `codex/codex-rs/app-server/README.md:22` (JSONL over stdio; JSON-RPC 2.0 semantics with omitted `"jsonrpc":"2.0"`)
- `codex/codex-rs/app-server/README.md:37` (Thread/Turn/Item definitions)
- `codex/codex-rs/app-server/README.md:45` (lifecycle overview: initialize -> thread -> turn -> stream -> complete)
- `codex/codex-rs/app-server/README.md:53` (initialization gating + "Not initialized"/"Already initialized")

Generated contract artifacts (authoritative for this workspace snapshot):
- JSON Schema bundle: `docs/_generated/app-server-schema/`
  - Envelope types: `docs/_generated/app-server-schema/JSONRPCRequest.json`,
    `docs/_generated/app-server-schema/JSONRPCResponse.json`,
    `docs/_generated/app-server-schema/JSONRPCNotification.json`,
    `docs/_generated/app-server-schema/JSONRPCError.json`
  - Method unions:
    - Client -> server: `docs/_generated/app-server-schema/ClientRequest.json`
    - Server -> client notifications: `docs/_generated/app-server-schema/ServerNotification.json`
    - Server -> client requests: `docs/_generated/app-server-schema/ServerRequest.json`
- TypeScript bindings: `docs/_generated/app-server-ts/` (`index.ts` exports the generated surface)

Reproduction commands (selected):
```bash
# Generate JSON schema + TS types from the embedded codex binary (overwrites output dirs)
./codex/codex app-server generate-json-schema --out docs/_generated/app-server-schema
./codex/codex app-server generate-ts --out docs/_generated/app-server-ts

# Inspect the JSON-RPC-like envelope (note: no "jsonrpc" property required)
cat docs/_generated/app-server-schema/JSONRPCRequest.json

# Enumerate protocol method names directly from the schema unions (no guesswork)
python - <<'PY'
import json
def methods(path):
  obj=json.load(open(path))
  return [e["properties"]["method"]["enum"][0] for e in obj.get("oneOf",[])]
print("ClientRequest", len(methods("docs/_generated/app-server-schema/ClientRequest.json")))
print("ServerNotification", len(methods("docs/_generated/app-server-schema/ServerNotification.json")))
print("ServerRequest", len(methods("docs/_generated/app-server-schema/ServerRequest.json")))
PY
```

## Bounded context and purpose

Bounded context: Local Backend (codex app-server) - Published Language

Purpose:
- Provide a stable, machine-checkable contract for clients to:
  - configure a session,
  - create/resume/fork threads,
  - start/interrupt turns,
  - stream item-level progress and side effects as notifications,
  - coordinate human-in-the-loop approvals and user input requests.

DDD framing:
- The protocol is a Published Language (contracts in `docs/_generated/**`) consumed by multiple
  clients. Clients should treat it as the source of truth for request/response/notification
  shapes, and avoid relying on backend implementation details.

## Published language: transport and envelope

Transport requirements (spec text):
- Bidirectional JSONL (newline-delimited JSON) over stdio.
- JSON-RPC 2.0 semantics, but the `"jsonrpc":"2.0"` header is omitted.

Source: `codex/codex-rs/app-server/README.md:22`.

Envelope shapes (schema facts):
- Requests have `{ id, method, params? }` (no `"jsonrpc"` key):
  `docs/_generated/app-server-schema/JSONRPCRequest.json`
- Notifications have `{ method, params? }`:
  `docs/_generated/app-server-schema/JSONRPCNotification.json`
- Successful responses have `{ id, result }`:
  `docs/_generated/app-server-schema/JSONRPCResponse.json`
- Error responses have `{ id, error: { code, message, data? } }`:
  `docs/_generated/app-server-schema/JSONRPCError.json`
- `RequestId` can be a string or an int64:
  `docs/_generated/app-server-schema/RequestId.json`

Requirements interpretation:
- Clients must not require `"jsonrpc":"2.0"` to be present on the wire.
- Clients must tolerate `RequestId` being either integer or string.

## Lifecycle policy: initialization handshake (required)

Initialization requirement:
1) Client sends `initialize` request (includes `clientInfo`).
2) Client emits `initialized` notification.
3) Server rejects all other requests before initialization.

Source: `codex/codex-rs/app-server/README.md:45` and `codex/codex-rs/app-server/README.md:53`.

Policy notes (spec text):
- Requests before initialization receive a `"Not initialized"` error.
- Repeated `initialize` calls receive an `"Already initialized"` error.
- `clientInfo.name` is used for OpenAI Compliance Logs Platform identification.

Source: `codex/codex-rs/app-server/README.md:53` and `codex/codex-rs/app-server/README.md:57`.

DDD interpretation:
- This is a protocol-level invariant enforced by the Local Backend. It acts as an ACL-like
  handshake to establish a session boundary and client identity before any domain commands run.

## Core primitives (domain vocabulary in the published language)

The protocol is centered on three primitives:
- Thread: a conversation (contains multiple turns).
- Turn: one user -> agent cycle (contains multiple items).
- Item: a persisted unit of input/output and side effects within a turn (message, reasoning,
  command, file edit, etc.).

Source: `codex/codex-rs/app-server/README.md:37`.

Requirements interpretation:
- Client UX and persistence expectations should be expressed in terms of Thread/Turn/Item, because
  the protocol streams and persists at the Item granularity.

## Contract surface: methods and notifications

### Client -> Server requests (`ClientRequest`, 56 methods)

Source of truth: `docs/_generated/app-server-schema/ClientRequest.json` (the union has 56 `oneOf` variants).

Lifecycle + conversation (v2):
- `thread/start`, `thread/resume`, `thread/fork`, `thread/read`, `thread/list`, `thread/loaded/list`
- `thread/archive`, `thread/unarchive`, `thread/name/set`, `thread/rollback`
- `turn/start`, `turn/interrupt`
- `review/start`

Conversation compatibility surface (v1-style):
- `newConversation`, `listConversations`, `getConversationSummary`
- `sendUserMessage`, `sendUserTurn`
- `interruptConversation`, `archiveConversation`
- `resumeConversation`, `forkConversation`
- `addConversationListener`, `removeConversationListener`

Configuration:
- `config/read`, `config/value/write`, `config/batchWrite`
- `configRequirements/read`
- `getUserSavedConfig`

Models and skills:
- `model/list`, `setDefaultModel`
- `skills/list`, `skills/config/write`
- `app/list`
- `collaborationMode/list`

Auth/account:
- `loginApiKey`
- `loginChatGpt`, `cancelLoginChatGpt`, `logoutChatGpt`, `getAuthStatus`
- `account/login/start`, `account/login/cancel`, `account/logout`, `account/read`
- `account/rateLimits/read`
- `userInfo`
- MCP integration:
  - `mcpServer/oauth/login`, `mcpServerStatus/list`, `config/mcpServer/reload`

Tools / utilities:
- `command/exec`, `execOneOffCommand`
- `fuzzyFileSearch`
- `gitDiffToRemote`
- `feedback/upload`
- `getUserAgent`

DDD interpretation (commands/queries):
- The method surface mixes:
  - commands (state-changing): `thread/start`, `turn/start`, `config/value/write`, `skills/config/write`, ...
  - queries (read-only): `thread/read`, `thread/list`, `model/list`, `account/read`, ...
  - orchestration utilities: `command/exec`, `fuzzyFileSearch`, `gitDiffToRemote`
- The Local Backend acts as an application service facade: it exposes multiple subdomains via one
  Published Language rather than separate transport endpoints.

### Server -> Client notifications (`ServerNotification`, 31 methods)

Source of truth: `docs/_generated/app-server-schema/ServerNotification.json` (31 `oneOf` variants).

Session/config:
- `sessionConfigured`
- `configWarning`
- `deprecationNotice`
- `windows/worldWritableWarning`

Auth/account:
- `authStatusChange`
- `loginChatGptComplete`
- `account/login/completed`
- `account/updated`
- `account/rateLimits/updated`
- `mcpServer/oauthLogin/completed`

Thread/turn lifecycle:
- `thread/started`
- `thread/name/updated`
- `thread/compacted`
- `thread/tokenUsage/updated`
- `turn/started`
- `turn/completed`
- `turn/diff/updated`
- `turn/plan/updated`

Streaming items and deltas:
- `item/started`
- `item/completed`
- `rawResponseItem/completed`
- `item/agentMessage/delta`
- `item/reasoning/textDelta`
- `item/reasoning/summaryTextDelta`
- `item/reasoning/summaryPartAdded`
- `item/commandExecution/outputDelta`
- `item/commandExecution/terminalInteraction`
- `item/fileChange/outputDelta`
- `item/plan/delta`
- `item/mcpToolCall/progress`

Errors:
- `error`

DDD interpretation (events):
- Notifications are effectively Published Events that clients consume to build streaming UX and
  to synchronize local state with server-side turn progression and side effects.

### Server -> Client requests (`ServerRequest`, 7 methods)

Source of truth: `docs/_generated/app-server-schema/ServerRequest.json` (7 `oneOf` variants).

Observed server-initiated request methods:
- `item/commandExecution/requestApproval`
- `item/fileChange/requestApproval`
- `applyPatchApproval`
- `execCommandApproval`
- `item/tool/requestUserInput`
- `item/tool/call`
- `account/chatgptAuthTokens/refresh`

Associated approval/user-input shapes (examples):
- `docs/_generated/app-server-schema/CommandExecutionRequestApprovalParams.json` /
  `docs/_generated/app-server-schema/CommandExecutionRequestApprovalResponse.json`
- `docs/_generated/app-server-schema/FileChangeRequestApprovalParams.json` /
  `docs/_generated/app-server-schema/FileChangeRequestApprovalResponse.json`
- `docs/_generated/app-server-schema/ApplyPatchApprovalParams.json` /
  `docs/_generated/app-server-schema/ApplyPatchApprovalResponse.json`
- `docs/_generated/app-server-schema/ToolRequestUserInputParams.json` /
  `docs/_generated/app-server-schema/ToolRequestUserInputResponse.json`

Requirements interpretation:
- The protocol is not "client-initiated only": the backend may initiate requests that require
  a user decision or user-provided answers.

## Invariants and constraints

Protocol invariants (contract-level):
- JSONL over stdio; messages are JSON objects delimited by newline.
- JSON-RPC-like semantics with omitted `"jsonrpc"` key.
- The `initialize` + `initialized` handshake is required once per process lifetime before other methods.
- Method names are enumerated by the schema unions (`ClientRequest`, `ServerNotification`, `ServerRequest`).

Versioning constraints (spec text):
- Generated schema/TS artifacts are specific to the codex version used to generate them, and are
  guaranteed to match that version.

Source: `codex/codex-rs/app-server/README.md:26`.

