# M-26 Workspace Roots + `cwd` Propagation - DDD Requirements Mirror

This document mirrors `docs/26-workspace-roots-and-cwd.md` by re-walking the desktop artifacts and
open-source backend anchors, then translating the "workspace roots" subsystem into DDD-oriented
integration requirements focused on how a selected workspace root becomes `cwd` and influences
backend configuration.

## Sources and traceability

Primary source notes:
- `docs/26-workspace-roots-and-cwd.md`

Desktop artifacts (extracted asar):
- Global state key map (includes workspace root keys): `codex_app_asar/.vite/build/main.js:31`
  (`ACTIVE_WORKSPACE_ROOTS`, `WORKSPACE_ROOT_OPTIONS`, `WORKSPACE_ROOT_LABELS`)
- Workspace roots read/write helpers (normalization + getters/setters):
  `codex_app_asar/.vite/build/main.js:515` (`iO(...)`, `Xoe(...)`, `Nr/Kn/Joe`, `kr/ca/ua`)
- VSCode scheme handler map (workspace endpoints + update messages):
  `codex_app_asar/.vite/build/main.js:531`
  (`"active-workspace-roots"`, `"workspace-root-options"`, `"add-workspace-root-option"`,
  `workspace-root-options-updated`, `active-workspace-roots-updated`)

Renderer artifacts:
- Read workspace root options: `codex_app_asar/webview/assets/index-C4i7VkvA.js:1626`
  (`useFetchFromVSCode("workspace-root-options")`)
- Read active workspace roots: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2283`
  (`useFetchFromVSCode("active-workspace-roots")`)
- Write (add option) mutation: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2820`
  (`useMutationFromVSCode("add-workspace-root-option")`)
- Cache invalidation on desktop notifications:
  `codex_app_asar/webview/assets/index-C4i7VkvA.js:2853`
  (`case "active-workspace-roots-updated" / "workspace-root-options-updated" -> invalidateQueries`)

Published language (App-Server API contracts):
- `cwd` in thread start params: `docs/_generated/app-server-schema/v2/ThreadStartParams.json:29`
- `cwd` in turn start params: `docs/_generated/app-server-schema/v2/TurnStartParams.json:32`

Open-source backend anchors (why `cwd` matters):
- Backend reads `cwd` from `ThreadStartParams`: `codex/codex-rs/app-server/src/codex_message_processor.rs:1603`
- Project config layers depend on scanning for `.codex/` directories between project root and cwd:
  `codex/codex-rs/core/src/config_loader/mod.rs:700`

Related bridge mechanism:
- VSCode scheme transport (`vscode://codex/*`): `docs/25-vscode-protocol-rpc-bridge.md`
  (DDD mirror: `docs/M-25-vscode-protocol-rpc-bridge.md`)

## Bounded contexts and purpose

Primary bounded contexts involved:
- Desktop Shell (Electron main process)
- Renderer UI (Webview Client)
- App-Server (Local Backend, `codex app-server`)

Purpose (this layer):
- Maintain a user-visible notion of "workspace roots" (projects) in the desktop UX.
- Provide a desktop-internal RPC surface to read/update workspace roots.
- Propagate the selected workspace root into App-Server requests via `cwd`, affecting backend
  config resolution and downstream behaviors (e.g., skill discovery).

DDD framing:
- "Workspace Root Selection" is an application-level policy inside the Desktop Shell bounded
  context. It does not model a rich domain; it coordinates path-based configuration across
  contexts using filesystem contracts and Published Language parameters (`cwd`).

## Ubiquitous language (local to this layer)

Term: Workspace Root Option
- Definition: A persisted candidate root path (string) that can be chosen as an active workspace
  root, optionally associated with a human-readable label.
- Storage keys: `WORKSPACE_ROOT_OPTIONS`, `WORKSPACE_ROOT_LABELS`.
  (`codex_app_asar/.vite/build/main.js:31`, `codex_app_asar/.vite/build/main.js:515`)

Term: Active Workspace Roots
- Definition: The current list of selected root paths used as the "active project(s)" context in
  the desktop UX.
- Storage key: `ACTIVE_WORKSPACE_ROOTS`. (`codex_app_asar/.vite/build/main.js:31`)

Term: `cwd` (Working Directory)
- Definition: A Published Language parameter supplied to the App-Server to scope configuration and
  filesystem operations for a thread/turn.
- Contracts: `ThreadStartParams.cwd`, `TurnStartParams.cwd`.
  (`docs/_generated/app-server-schema/v2/ThreadStartParams.json:29`,
  `docs/_generated/app-server-schema/v2/TurnStartParams.json:32`)

## Storage model (desktop global state)

Workspace-root-related keys are declared in the main bundle:
- `ACTIVE_WORKSPACE_ROOTS = "active-workspace-roots"`
- `WORKSPACE_ROOT_OPTIONS = "electron-saved-workspace-roots"`
- `WORKSPACE_ROOT_LABELS = "electron-workspace-root-labels"`
(`codex_app_asar/.vite/build/main.js:31`)

Normalization policy:
- When reading persisted values, the desktop normalizes untrusted JSON into safe shapes:
  - arrays -> `string[]` via `iO(...)` (filter non-strings)
  - maps -> `Record<string,string>` via `Xoe(...)` (filter non-string values)
  (`codex_app_asar/.vite/build/main.js:515`)

Requirements interpretation:
- The global-state store is treated as an integration repository; it is not assumed to be typed.
- The Desktop Shell enforces invariants at the boundary by normalizing on read.

## Desktop-internal RPC contracts (VSCode scheme endpoints)

These endpoints are implemented by the Desktop Shell handler map (invoked via
`vscode://codex/<method>`; see `docs/M-25-vscode-protocol-rpc-bridge.md`).

### Query: `active-workspace-roots`

Contract:
- Returns `{ roots: string[] }` derived from `Nr(this.globalState)` (active roots).
(`codex_app_asar/.vite/build/main.js:531`, `codex_app_asar/.vite/build/main.js:515`)

Renderer usage:
- `useFetchFromVSCode("active-workspace-roots")`.
(`codex_app_asar/webview/assets/index-C4i7VkvA.js:2283`)

### Query: `workspace-root-options`

Contract:
- Returns `{ roots: string[], labels: Record<string,string> }` where:
  - `roots` comes from `Kn(this.globalState)` (options list)
  - `labels` comes from `Joe(this.globalState)` (labels map)
(`codex_app_asar/.vite/build/main.js:531`, `codex_app_asar/.vite/build/main.js:515`)

Renderer usage:
- `useFetchFromVSCode("workspace-root-options")`.
(`codex_app_asar/webview/assets/index-C4i7VkvA.js:1626`)

### Command: `add-workspace-root-option`

Inputs (observed):
- `{ root, label?, setActive?, origin }`
(`codex_app_asar/.vite/build/main.js:531`)

Side effects (observed):
- If `label` is provided, upsert into label map: `{ [root]: label }`.
- Prepend `root` into the options list (dedupe existing entry).
- Notify the origin renderer with `workspace-root-options-updated`.
- If `setActive` is true, set active roots to `[root]` and notify the origin renderer with
  `active-workspace-roots-updated`.
(`codex_app_asar/.vite/build/main.js:531`)

Return value:
- `{ success: true }`
(`codex_app_asar/.vite/build/main.js:531`)

Renderer usage:
- `useMutationFromVSCode("add-workspace-root-option")`.
(`codex_app_asar/webview/assets/index-C4i7VkvA.js:2820`)

## Desktop -> renderer notifications (cache invalidation)

Observed desktop notification messages:
- `workspace-root-options-updated`
- `active-workspace-roots-updated`
(`codex_app_asar/.vite/build/main.js:531`)

Renderer handling policy:
- On either message, invalidate all VSCode-scheme query caches by key prefix:
  `invalidateQueries({ queryKey: [VSCODE_QUERY_KEY_PREFIX] })` where `VSCODE_QUERY_KEY_PREFIX` is
  `"vscode"`.
(`codex_app_asar/webview/assets/index-C4i7VkvA.js:2853`,
`codex_app_asar/webview/assets/index-C4i7VkvA.js:180`)

Requirements interpretation:
- These messages act as internal domain events inside the desktop bounded context. Their role is
  to keep renderer read models consistent with main-process state.

## Why workspace roots matter to the App-Server (`cwd` coupling)

Published language:
- Both thread start and turn start accept `cwd` (nullable string), allowing the client to scope
  backend behavior per thread/turn.
  (`docs/_generated/app-server-schema/v2/ThreadStartParams.json:29`,
  `docs/_generated/app-server-schema/v2/TurnStartParams.json:32`)

Backend behavior (open-source):
- The app-server consumes `cwd` during `thread/start` handling and uses it to derive the effective
  configuration (including config layer stack). (`codex/codex-rs/app-server/src/codex_message_processor.rs:1603`)
- The config loader constructs project layers by scanning for `.codex/` directories between
  project root and `cwd`. (`codex/codex-rs/core/src/config_loader/mod.rs:700`)

Requirements interpretation:
- Workspace root selection is a cross-context coupling point:
  - Desktop chooses active roots (paths)
  - Renderer translates selection into `cwd` in App-Server requests
  - App-Server derives config layers (and downstream behaviors) from `cwd`

## Observability and reproduction (selected)

```bash
# Main: global state keys (workspace roots)
rg -n 'ACTIVE_WORKSPACE_ROOTS|WORKSPACE_ROOT_OPTIONS|WORKSPACE_ROOT_LABELS|active-workspace-roots|electron-saved-workspace-roots|electron-workspace-root-labels' \
  codex_app_asar/.vite/build/main.js

# Main: workspace root normalization + getters/setters
rg -n 'function iO\\(|function Xoe\\(|function iS\\(|function Nr\\(|function Kn\\(|function Joe\\(|function kr\\(|function Qoe\\(|function ua\\(' \
  codex_app_asar/.vite/build/main.js

# Main: VSCode handler map entries for workspace roots + notifications
rg -n 'handlers=\\{|\"active-workspace-roots\"|\"workspace-root-options\"|\"add-workspace-root-option\"|workspace-root-options-updated|active-workspace-roots-updated' \
  codex_app_asar/.vite/build/main.js

# Renderer: query/mutation call sites
rg -n 'useFetchFromVSCode\\(\"workspace-root-options\"\\)|useFetchFromVSCode\\(\"active-workspace-roots\"\\)|useMutationFromVSCode\\(\"add-workspace-root-option\"\\)' \
  codex_app_asar/webview/assets/index-C4i7VkvA.js

# Renderer: invalidate VSCode query caches on update messages
rg -n 'active-workspace-roots-updated|workspace-root-options-updated|VSCODE_QUERY_KEY_PREFIX|invalidateQueries\\(\\{queryKey:\\[VSCODE_QUERY_KEY_PREFIX\\]\\}\\)' \
  codex_app_asar/webview/assets/index-C4i7VkvA.js

# Published language: cwd fields
nl -ba docs/_generated/app-server-schema/v2/ThreadStartParams.json | sed -n '24,40p'
nl -ba docs/_generated/app-server-schema/v2/TurnStartParams.json | sed -n '28,45p'

# Backend: thread_start consumes cwd
nl -ba codex/codex-rs/app-server/src/codex_message_processor.rs | sed -n '1600,1630p'

# Backend: project layers are discovered by scanning for .codex between project root and cwd
nl -ba codex/codex-rs/core/src/config_loader/mod.rs | sed -n '690,760p'
```

## Open questions

- Are multiple active workspace roots (multi-root workspaces) supported end-to-end, or is the
  intended policy "single active root" (note: `add-workspace-root-option` sets active roots to
  `[root]` when `setActive` is true)?
- Should workspace root update notifications fan out to *all* windows/renderer instances, or is
  notifying only the request origin sufficient for consistency?

