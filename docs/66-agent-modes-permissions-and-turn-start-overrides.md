# Agent Modes -> Permissions -> `thread/start` + `turn/start` Overrides

This note documents a direct coupling layer between the Desktop UI and `codex-cli` / `codex app-server`:

- the renderer’s **agent mode** selector (`read-only` / `auto` / `full-access` / `custom`)
- the derived **permissions config** (`approvalPolicy` + structured `sandboxPolicy`)
- how those values are applied to:
  - `thread/start` (coarse `sandbox` + `approvalPolicy`)
  - `turn/start` (structured `sandboxPolicy` + optional overrides that “stick” for subsequent turns)

Non-goal: bypassing sandboxing/approvals. This is protocol and UI wiring.

## Renderer: Agent Modes And Default Requirements

The renderer enumerates four modes:
- `read-only`
- `auto`
- `full-access`
- `custom`

It also defines the default (sandboxMode, approvalPolicy) requirement pair per mode:
- `read-only` -> `sandboxMode: "read-only"`, `approvalPolicy: "on-request"`
- `auto` -> `sandboxMode: "workspace-write"`, `approvalPolicy: "on-request"`
- `full-access` -> `sandboxMode: "danger-full-access"`, `approvalPolicy: "never"`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:88` (`AGENT_MODE_LIST`, `AGENT_MODE_REQUIREMENTS`)

## Renderer: Building The Permissions Object

The UI constructs a permissions object of the shape:
- `{ approvalPolicy: AskForApproval, sandboxPolicy: SandboxPolicy }`

### `auto` mode (workspace-write sandbox)
`buildAutoPermissionsConfig(workspaceRoots, sandbox_workspace_write?, approvalPolicy?)` yields:
- `sandboxPolicy.type = "workspaceWrite"`
- `sandboxPolicy.writableRoots = [...workspaceRoots, ...(sandbox_workspace_write.writable_roots || [])]`
- `sandboxPolicy.excludeSlashTmp = sandbox_workspace_write.exclude_slash_tmp ?? false`
- `sandboxPolicy.excludeTmpdirEnvVar = sandbox_workspace_write.exclude_tmpdir_env_var ?? false`
- `sandboxPolicy.networkAccess = sandbox_workspace_write.network_access ?? false`
- `approvalPolicy = approvalPolicy ?? "on-request"`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:88` (`function buildAutoPermissionsConfig(...)`)

### `read-only` mode
`buildReadOnlyPermissionsConfig(approvalPolicy?)` yields:
- `sandboxPolicy.type = "readOnly"`
- `approvalPolicy = approvalPolicy ?? "on-request"`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:88` (`function buildReadOnlyPermissionsConfig(...)`)

### `full-access` mode
`buildFullAccessPermissionsConfig(approvalPolicy?)` yields:
- `sandboxPolicy.type = "dangerFullAccess"`
- `approvalPolicy = approvalPolicy ?? "never"`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:88` (`function buildFullAccessPermissionsConfig(...)`)

### `custom` mode (from config)
If the effective config explicitly sets `sandbox_mode` and/or `approval_policy`, the UI can expose
`custom` mode and map those config keys into a permissions object:
- `sandbox_mode: "danger-full-access" | "read-only" | "workspace-write"` -> selects which builder runs
- `approval_policy: AskForApproval` -> used as `approvalPolicy`
- `sandbox_workspace_write` -> passed through when `sandbox_mode == "workspace-write"`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:88` (`function buildCustomPermissionConfig(...)`)

Related protocol schema (config keys):
- `docs/_generated/app-server-schema/v2/ConfigReadResponse.json` (fields `approval_policy`, `sandbox_mode`, `sandbox_workspace_write`)

## Renderer: Requirements Gating (When Modes Appear)

When the backend provides config requirements (allowed sandbox modes / approval policies), the UI
filters which agent modes are allowed:
- `allowedSandboxModes?: SandboxMode[]`
- `allowedApprovalPolicies?: AskForApproval[]`

Custom mode is only added if:
1) the effective config contains `approval_policy` or `sandbox_mode`, and
2) the derived (sandboxMode, approvalPolicy) pair is permitted by requirements.

Anchors:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:88` (`resolveAvailableAgentModes`, `isPolicyAllowedByRequirements`)
- `docs/37-config-read-and-requirements-bridge.md` (desktop reads `configRequirements/read`)

## How These Values Flow Into `codex app-server`

### 1) `thread/start`: coarse sandbox + approval policy
When creating a new conversation, the renderer builds `ThreadStartParams` via
`buildNewConversationParams(...)` and sends:
- `approvalPolicy: permissions.approvalPolicy`
- `sandbox: <SandboxMode>` derived from `permissions.sandboxPolicy`:
  - `dangerFullAccess` -> `danger-full-access`
  - `readOnly` -> `read-only`
  - `workspaceWrite` -> `workspace-write`
  - `externalSandbox` -> `danger-full-access` (coarse mapping used for `thread/start`)

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:88` (`async function buildNewConversationParams(...)`, `function sandboxModeFromPolicy(...)`)
- `docs/_generated/app-server-schema/codex_app_server_protocol.schemas.json:6619` (`ThreadStartParams`)

### 2) `turn/start`: structured `sandboxPolicy` + “sticky override” semantics
The first turn after `thread/start` calls `turn/start` and includes the structured override fields:
- `approvalPolicy: AskForApproval | null` (override-or-null)
- `sandboxPolicy: SandboxPolicy | null` (override-or-null)

The renderer’s `startTurn(...)` only sends non-null overrides when the caller explicitly provides
them; otherwise it sends `null` and relies on the backend’s “sticky” per-thread defaults.

Anchors:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`async startConversation(...)` calls `startTurn(...)`)
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`async startTurn(...)` builds `St` for `this.sendRequest("turn/start", ...)`)
- `docs/_generated/app-server-schema/codex_app_server_protocol.schemas.json:8238` (`TurnStartParams`)
- `docs/_generated/app-server-schema/codex_app_server_protocol.schemas.json:7972` (`SandboxPolicy`)

## Open-Source Cross-Check (Clean-Room Mapping)

The v2 protocol definitions match these UI structures:
- `AskForApproval`: `codex/codex-rs/app-server-protocol/src/protocol/v2.rs:163`
- `SandboxPolicy`: `codex/codex-rs/app-server-protocol/src/protocol/v2.rs:597`

