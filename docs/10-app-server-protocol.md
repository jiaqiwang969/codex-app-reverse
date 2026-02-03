# App-Server Protocol (Generated JSON Schema)

The embedded `codex` binary can generate JSON Schema for the app-server protocol:
```bash
/Volumes/Codex\\ Installer\\ 1/Codex.app/Contents/Resources/codex \\
  app-server generate-json-schema --out docs/_generated/app-server-schema
```

This repo stores the generated bundle at:
- `docs/_generated/app-server-schema/`

It can also generate TypeScript bindings:
```bash
./codex/codex app-server generate-ts --out docs/_generated/app-server-ts
```

Generated output:
- `docs/_generated/app-server-ts/`

## Transport / Shape
The schema defines JSON-RPC message shapes:
- `JSONRPCRequest`, `JSONRPCResponse`, `JSONRPCNotification`
- `RequestId`, `JSONRPCError`

See generated files:
- `docs/_generated/app-server-schema/JSONRPCRequest.json`
- `docs/_generated/app-server-schema/JSONRPCResponse.json`
- `docs/_generated/app-server-schema/JSONRPCNotification.json`

## Transport + Handshake (From codex-cli Source)
The `codex` source tree in this workspace documents the intended transport:
- Bidirectional JSONL (newline-delimited JSON) over stdio
- JSON-RPC 2.0 semantics, but `"jsonrpc":"2.0"` is omitted

Source: `codex/codex-rs/app-server/README.md:19`

Initialization flow (required before other methods):
1) Client sends `initialize` request with `clientInfo`
2) Client then emits `initialized` notification
3) Server rejects other requests before initialization

Source: `codex/codex-rs/app-server/README.md:45`

## Core Primitives (Thread / Turn / Item)
The protocol is organized around:
- Thread: a conversation
- Turn: one user->agent cycle within a thread
- Item: streaming inputs/outputs inside a turn (agent messages, reasoning deltas, command output, etc)

Source: `codex/codex-rs/app-server/README.md:33`

## Client -> Server Methods (`ClientRequest`)
Source: `docs/_generated/app-server-schema/ClientRequest.json`

Observed `method` values (56 total):
- `initialize`
- `config/read`, `config/value/write`, `config/batchWrite`, `configRequirements/read`
- `model/list`, `setDefaultModel`
- `skills/list`, `skills/config/write`
- `app/list`
- Auth:
  - `loginApiKey`, `loginChatGpt`, `cancelLoginChatGpt`, `logoutChatGpt`
  - `account/login/start`, `account/login/cancel`, `account/logout`, `account/read`
  - `getAuthStatus`, `userInfo`
  - `mcpServer/oauth/login`, `mcpServerStatus/list`, `config/mcpServer/reload`
- Conversation (v1-style):
  - `newConversation`, `listConversations`, `getConversationSummary`
  - `sendUserMessage`, `sendUserTurn`
  - `interruptConversation`, `archiveConversation`
  - `resumeConversation`, `forkConversation`
  - `addConversationListener`, `removeConversationListener`
- Thread/turn (v2-style):
  - `thread/start`, `thread/read`, `thread/list`, `thread/loaded/list`
  - `thread/name/set`, `thread/fork`, `thread/resume`, `thread/rollback`
  - `thread/archive`, `thread/unarchive`
  - `turn/start`, `turn/interrupt`
  - `review/start`
- Tools / utilities:
  - `command/exec`, `execOneOffCommand`, `fuzzyFileSearch`, `gitDiffToRemote`
  - `feedback/upload`
  - `collaborationMode/list`
  - `account/rateLimits/read`

## Server -> Client Notifications (`ServerNotification`)
Source: `docs/_generated/app-server-schema/ServerNotification.json`

Observed `method` values (31 total):
- Session/config:
  - `sessionConfigured`, `configWarning`, `deprecationNotice`
  - `windows/worldWritableWarning`
- Auth/account:
  - `authStatusChange`, `loginChatGptComplete`
  - `account/login/completed`, `account/updated`
  - `account/rateLimits/updated`
  - `mcpServer/oauthLogin/completed`
- Thread/turn lifecycle:
  - `thread/started`, `thread/name/updated`, `thread/compacted`, `thread/tokenUsage/updated`
  - `turn/started`, `turn/completed`, `turn/diff/updated`, `turn/plan/updated`
- Streaming / item deltas:
  - `item/started`, `item/completed`
  - `item/agentMessage/delta`
  - `item/reasoning/textDelta`, `item/reasoning/summaryTextDelta`, `item/reasoning/summaryPartAdded`
  - `item/commandExecution/outputDelta`, `item/commandExecution/terminalInteraction`
  - `item/fileChange/outputDelta`
  - `item/plan/delta`
  - `item/mcpToolCall/progress`
  - `rawResponseItem/completed`
- Errors:
  - `error`

## Approvals / Human-in-the-loop
The schema also includes dedicated request/response shapes for approvals:
- command execution approvals
- file change approvals
- patch apply approvals
- tool user-input requests

See generated files (top-level in `docs/_generated/app-server-schema/`):
- `CommandExecutionRequestApprovalParams.json` / `...Response.json`
- `FileChangeRequestApprovalParams.json` / `...Response.json`
- `ApplyPatchApprovalParams.json` / `...Response.json`
- `ToolRequestUserInputParams.json` / `...Response.json`
