# Workspace Roots + `cwd` Propagation

This document focuses on how Codex Desktop tracks “workspace roots” and propagates them through
the stack, ultimately influencing `codex app-server` behavior via `cwd` and config-layer
resolution.

## Desktop Storage: Global State Keys

The Electron main bundle defines global-state keys related to workspace roots:
- `ACTIVE_WORKSPACE_ROOTS = "active-workspace-roots"`
- `WORKSPACE_ROOT_OPTIONS = "electron-saved-workspace-roots"`
- `WORKSPACE_ROOT_LABELS = "electron-workspace-root-labels"`

Anchor:
- `codex_app_asar/.vite/build/main.js:31` (global state key map)

These values are persisted under `CODEX_HOME` (see `docs/08-storage-config.md`).

## Desktop RPC Surface (`vscode://codex/*`)

The renderer does not read the global state file directly; instead it calls into Electron main via
the `vscode://codex/*` RPC bridge (see `docs/25-vscode-protocol-rpc-bridge.md`).

### Read APIs

- `vscode://codex/active-workspace-roots` -> `{ roots: string[] }`
- `vscode://codex/workspace-root-options` -> `{ roots: string[], labels: Record<string,string> }`

Anchor:
- main handlers map: `codex_app_asar/.vite/build/main.js:531` (`handlers={"active-workspace-roots":...,"workspace-root-options":...}`)

Renderer call sites:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2283` (`useFetchFromVSCode("active-workspace-roots")`)
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:1626` (`useFetchFromVSCode("workspace-root-options")`)

### Write API: Add Workspace Root Option

- `vscode://codex/add-workspace-root-option` (mutation)
  - params: `{ root, label?, setActive?, origin }`
  - side effects:
    - updates the saved root options + label map
    - optionally sets the root as active
    - emits desktop messages to invalidate renderer caches

Anchor:
- handler implementation: `codex_app_asar/.vite/build/main.js:531` (`"add-workspace-root-option": async({root, label, setActive, origin}) => ...`)

Renderer call site:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2820` (`useMutationFromVSCode("add-workspace-root-option")`)

## Desktop -> Renderer Notifications (Cache Invalidation)

When workspace roots change, main sends view messages:
- `workspace-root-options-updated`
- `active-workspace-roots-updated`

The renderer listens and invalidates all “VSCode query” caches:
- `invalidateQueries({ queryKey: ["vscode"] })`

Anchor:
- renderer message handling: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2853` (cases for `active-workspace-roots-updated` / `workspace-root-options-updated`)

## Why Workspace Roots Matter To `codex`

The selected workspace root influences which `cwd` is used for:
- `thread/start` and `turn/start` requests (client supplies `cwd`)
- config-layer discovery (`.codex/` folders, trust decisions, repo/project markers)
- skill discovery (`.codex/skills`, `.agents/skills`, `$CODEX_HOME/skills`, etc.)

Open-source anchor (config-layer discovery depends on cwd):
- project layers are created by scanning for `.codex/` directories between project root and cwd:
  `codex/codex-rs/core/src/config_loader/mod.rs:700`

Open-source anchor (`thread/start` consumes `cwd`):
- `codex/codex-rs/app-server/src/codex_message_processor.rs:1603` (destructures `ThreadStartParams { cwd, ... }`)

