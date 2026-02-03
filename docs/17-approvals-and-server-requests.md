# Approvals + Server-Initiated Requests (CLI -> Desktop UI)

`codex app-server` can require explicit user approval before performing side effects (shell
commands, file changes, patch application, tool inputs, etc). This is implemented as **server-
initiated JSON-RPC requests** sent over the same JSONL stdio stream.

This document ties together:
- protocol surface (generated schema),
- the codex-cli source docs, and
- the Electron bridge behavior from the desktop app.

## Protocol: ServerRequest Methods
From the generated schema:
- `docs/_generated/app-server-schema/ServerRequest.json`

Observed server-initiated request `method` values (7):
- `item/commandExecution/requestApproval`
- `item/fileChange/requestApproval`
- `applyPatchApproval`
- `execCommandApproval`
- `item/tool/requestUserInput`
- `item/tool/call`
- `account/chatgptAuthTokens/refresh`

## Where The Desktop Bridges These Requests
In the Electron main process:
1) CLI stdout JSON line is parsed
2) If the message is a **server request**, the bridge broadcasts to renderer windows:
   - `{ type: "mcp-request", request: <json-rpc request> }`
3) Renderer responds with:
   - `{ type: "mcp-response", response: <json-rpc response> }`
4) Main forwards the response back to the CLI over stdin (JSONL)

Bridge entrypoints:
- CLI -> window broadcast: `codex_app_asar/.vite/build/main.js:527` (search for `Server request received`)
- Window -> CLI forwarding: `codex_app_asar/.vite/build/main.js:533` (case `"mcp-response"`)

## Semantics (From codex-cli Source)
The codex project documents the expected UX:
- The server drives approvals by sending a server-initiated JSON-RPC request.
- The client responds with a decision (`accept` / `decline`), optionally including settings for
  command executions.

Source: `codex/codex-rs/app-server/README.md:513`

### Command Execution Approvals
Request method:
- `item/commandExecution/requestApproval`

Schema files:
- `docs/_generated/app-server-schema/CommandExecutionRequestApprovalParams.json`
- `docs/_generated/app-server-schema/CommandExecutionRequestApprovalResponse.json`

High-level order (from source docs):
1) `item/started` (commandExecution item appears)
2) server request `item/commandExecution/requestApproval`
3) client responds with `{ decision: "accept" | "decline", acceptSettings? }`
4) `item/completed` finalizes execution status/output

Source: `codex/codex-rs/app-server/README.md:525`

### File Change Approvals
Request method:
- `item/fileChange/requestApproval`

Schema files:
- `docs/_generated/app-server-schema/FileChangeRequestApprovalParams.json`
- `docs/_generated/app-server-schema/FileChangeRequestApprovalResponse.json`

High-level order:
1) `item/started` (fileChange item with proposed edits)
2) server request `item/fileChange/requestApproval`
3) client responds with `{ decision: "accept" | "decline" }`
4) `item/completed` finalizes patch status

Source: `codex/codex-rs/app-server/README.md:536`

### Patch Apply Approval
Request method:
- `applyPatchApproval`

Schema files:
- `docs/_generated/app-server-schema/ApplyPatchApprovalParams.json`
- `docs/_generated/app-server-schema/ApplyPatchApprovalResponse.json`

### Exec Command Approval (Sandbox Tooling)
Request method:
- `execCommandApproval`

Schema files:
- `docs/_generated/app-server-schema/ExecCommandApprovalParams.json`
- `docs/_generated/app-server-schema/ExecCommandApprovalResponse.json`

### Tool User Input (Elicitation)
Request method:
- `item/tool/requestUserInput`

Schema files:
- `docs/_generated/app-server-schema/ToolRequestUserInputParams.json`
- `docs/_generated/app-server-schema/ToolRequestUserInputResponse.json`

### Dynamic Tool Call
Request method:
- `item/tool/call`

Schema files:
- `docs/_generated/app-server-schema/DynamicToolCallParams.json`
- `docs/_generated/app-server-schema/DynamicToolCallResponse.json`

### ChatGPT Auth Token Refresh
Request method:
- `account/chatgptAuthTokens/refresh`

Schema files:
- `docs/_generated/app-server-schema/ChatgptAuthTokensRefreshParams.json`
- `docs/_generated/app-server-schema/ChatgptAuthTokensRefreshResponse.json`

