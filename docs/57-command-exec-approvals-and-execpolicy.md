# Command Execution Approvals + Execpolicy Amendments (Desktop UI <-> `codex app-server`)

This layer documents the **command execution approval loop** between:
- `codex app-server` (server-initiated request),
- the Electron/renderer UI (approval prompt + UX), and
- the open-source `codex` execpolicy implementation (policy + optional rule amendment).

Non-goal: bypassing approvals/sandbox. This is a protocol/UX wiring note.

## Protocol: Approval Request + Decision Shapes

The server requests approval with:
- `method: "item/commandExecution/requestApproval"`
- params include:
  - `command` (string)
  - `commandActions` (best-effort parsed “friendly” actions)
  - `reason` (optional)
  - `proposedExecpolicyAmendment` (optional string array)

Schema:
- `docs/_generated/app-server-schema/CommandExecutionRequestApprovalParams.json`
- `docs/_generated/app-server-schema/CommandExecutionRequestApprovalResponse.json`

Decision enum includes:
- `"accept"`
- `"acceptForSession"`
- `{ acceptWithExecpolicyAmendment: { execpolicy_amendment: string[] } }`
- `"decline"` / `"cancel"`

Anchor:
- `docs/_generated/app-server-schema/CommandExecutionRequestApprovalResponse.json:17`

## Renderer: How The Request Shows Up In The Conversation UI

The renderer transforms the server request into a conversation “exec” item with:
- `approvalRequestId` = request id
- `approvalReason` = params.reason
- `proposedExecpolicyAmendment` = params.proposedExecpolicyAmendment

Command output streaming for exec items (after approval) is handled separately via
`item/commandExecution/outputDelta`; see
`docs/62-command-execution-output-delta-buffering-and-truncation.md`.

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:157` (case `"item/commandExecution/requestApproval"`)

## Renderer: ApprovalRequestPanel UX -> Decision Mapping

The UI renders an approval panel with options:
- **Yes** -> `"accept"`
- **Yes, and don't ask again this session** -> `"acceptForSession"`
- **Yes, and don't ask again for commands that start with …** -> `acceptWithExecpolicyAmendment`
  (only if `getValidExecpolicyAmendment(...)` returns a prefix)
- **No** -> `"cancel"` (desktop chooses `cancel` rather than `decline` here)

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2325` (`function ApprovalRequestPanel(...) { ... }`)

## Renderer: Sending The Response Back To The Server

The `appServerManager` exposes a helper:
- `replyWithCommandExecutionApprovalDecision(conversationId, requestId, decision)`
  - forwards via `replyWithApprovalDecision(..., "item/commandExecution/requestApproval", decision)`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (method defs include `replyWithCommandExecutionApprovalDecision(...)`)

Main-process bridging (JSONL stdio) is documented separately:
- `docs/17-approvals-and-server-requests.md`

## Open-Source: Where Execpolicy Lives

In open-source `codex`, execpolicy lives in:
- `codex/codex-rs/core/src/exec_policy.rs`
- `codex/codex-rs/execpolicy/` (policy evaluation and rule parsing)

Key points (from code structure):
- `ExecPolicyManager` evaluates commands against a ruleset and heuristics.
- If execpolicy is enabled, the server can propose an amendment (prefix allow rule) that the user
  may accept via the approval decision shape above.

Anchors:
- `codex/codex-rs/core/src/exec_policy.rs:35` (imports `codex_execpolicy` + approval policy types)
- `codex/codex-rs/core/src/exec_policy.rs:54` (`RULES_DIR_NAME`, `DEFAULT_POLICY_FILE`)

## Quick Repro Commands

```bash
# Renderer UX for command approvals
rg -n 'function ApprovalRequestPanel\\(' codex_app_asar/webview/assets/index-*.js

# Protocol request/response shapes
sed -n '1,220p' docs/_generated/app-server-schema/CommandExecutionRequestApprovalParams.json
sed -n '1,120p' docs/_generated/app-server-schema/CommandExecutionRequestApprovalResponse.json

# Open-source execpolicy entrypoint
sed -n '1,120p' codex/codex-rs/core/src/exec_policy.rs
```
