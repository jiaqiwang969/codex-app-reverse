# `config/read` + `configRequirements/read` (Desktop <-> `codex app-server`)

Codex Desktop relies on the Rust `codex app-server` not only for chat/turn execution, but also
for **effective configuration resolution** (layering) and **policy constraints** (sandbox /
approval / residency).

The Electron main process exposes these via the app-server connection wrapper methods:

- `readConfig(...)` -> JSON-RPC `config/read`
- `getUserSavedConfiguration(cwd)` -> `config/read` (and returns only `.config`)
- `getConfigRequirements()` -> JSON-RPC `configRequirements/read`

These are coupling points between the desktop shell and the open-source `codex` tree.

## Main Process: App-Server Connection Helpers

The main-process `appServerConnection` (spawned `codex app-server` over stdio JSONL) implements:

- `async readConfig(params)`:
  - sends `{ method: "config/read", params }` via `sendInternalRequest(...)`
- `async getUserSavedConfiguration(cwd)`:
  - calls `readConfig({ includeLayers: false, cwd: cwd ?? null })`
  - returns `response.config`
- `async getConfigRequirements()`:
  - sends `{ method: "configRequirements/read", params: undefined }`

Anchor:
- `codex_app_asar/.vite/build/main.js:527` (`readConfig`, `getUserSavedConfiguration`, `getConfigRequirements`)

## Protocol Shapes (Generated JSON Schema)

### `config/read`

Params:
- `cwd?: string | null` - resolve project layers relative to this directory
- `includeLayers?: boolean` (default `false`)

Schema:
- `docs/_generated/app-server-schema/v2/ConfigReadParams.json`

Response:
- `config` - effective config object (merged)
- `layers?: ConfigLayer[] | null` - only when `includeLayers=true`
- `origins` - per-key metadata describing which layer contributed values

Schema:
- `docs/_generated/app-server-schema/v2/ConfigReadResponse.json`

### `configRequirements/read`

Response:
- `requirements: null | { allowedApprovalPolicies?: AskForApproval[] | null, allowedSandboxModes?: SandboxMode[] | null, enforceResidency?: "us" | null }`

Schema:
- `docs/_generated/app-server-schema/v2/ConfigRequirementsReadResponse.json`

## How Desktop Uses These Results

### 1) Constraining sandbox + approval policy for automations

Automation runs fetch requirements first:
- `const requirements = (await appServerConnection.getConfigRequirements()).requirements`

Then the desktop picks a sandbox/approval policy that fits the constraints (and user overrides):
- prefers `"auto"` unless the effective config explicitly sets `sandbox_mode` / `approval_policy`
- if requirements constrain allowed values, it falls back to a permitted mode
- forces `approvalPolicy = "never"` when allowed (desktop runs with approval-policy never by design)

Anchor:
- `codex_app_asar/.vite/build/main.js:478` (`function KR(...) { ... allowedApprovalPolicies ... allowedSandboxModes ... }`)
- `codex_app_asar/.vite/build/main.js:478` (`async function KF(...) { const a=(await t.getConfigRequirements()).requirements; ... }`)

### 2) Reading per-workspace effective config

The desktop requests effective config \"as seen from cwd\" to drive UX decisions and prompt
construction. For example, automations call:
- `appServerConnection.getUserSavedConfiguration(cwd)` (implemented via `config/read`)

Anchor:
- `codex_app_asar/.vite/build/main.js:527` (`getUserSavedConfiguration(...)`)
- `codex_app_asar/.vite/build/main.js:478` (`async function e5(...) { ... c=await t.getUserSavedConfiguration(cwd) ... }`)

## Open-Source Implementation (`codex`)

In the open-source Rust backend, these methods are handled by `ConfigApi`, which wraps
`codex_core::config::ConfigService`:

- `ConfigApi::read` implements `config/read`
- `ConfigApi::config_requirements_read` implements `configRequirements/read` by calling
  `ConfigService::read_requirements()` (requirements.toml / MDM / legacy managed config)

Anchor:
- `codex/codex-rs/app-server/src/config_api.rs:46` (`read(...)`)
- `codex/codex-rs/app-server/src/config_api.rs:53` (`config_requirements_read(...)`)

Requirements file context (open-source):
- `/etc/codex/requirements.toml` (and platform equivalents) is a primary source of enforced
  constraints.

Anchor:
- `codex/codex-rs/core/src/config_loader/mod.rs:61` (default requirements.toml paths)

## Notes

- Desktop also has a separate *Electron-global* config surface (`vscode://codex/get-configuration`,
  `set-configuration`) which writes to the desktop global-state JSON. That is distinct from
  `codex`'s layered config resolution handled by `config/read`.
