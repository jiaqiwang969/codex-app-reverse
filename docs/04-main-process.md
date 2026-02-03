# Electron Main Process (app.asar: `.vite/build/main.js`)

Source bundle: `codex_app_asar/.vite/build/main.js`

This file is the Electron **main process** entrypoint (declared in `codex_app_asar/package.json:6`).
It owns window lifecycle, IPC routing, spawning background workers, and spawning the embedded
`codex` app-server.

## High-Level Responsibilities
- Bootstraps Electron app lifecycle (`app.whenReady()`, activation/focus handlers, quit handling)
- Creates and manages BrowserWindows (primary + auxiliary windows like file previews/debug)
- Defines a message channel to the renderer via `ipcMain.handle(...)` and `webContents.send(...)`
- Spawns and supervises the `codex` CLI in `app-server` mode
- Provides local persistence helpers (global state file + sqlite + automation runs)

## Key Constants / Endpoints
In the main bundle there are explicit API base URLs:
- Prod API base: `https://chatgpt.com/backend-api` (`codex_app_asar/.vite/build/main.js:486`)
- Dev API base: `http://localhost:8000/api` (`codex_app_asar/.vite/build/main.js:486`)

These appear to be used for the "cloud" / remote task surfaces rather than the local app-server.

## CODEX_HOME Resolution
The app treats `CODEX_HOME` as the root of on-disk state (default `~/.codex`):
- `zn({})` returns `process.env.CODEX_HOME ?? path.join(os.homedir(), ".codex")`
  (`codex_app_asar/.vite/build/main.js:35`)

## Global State File
The main process stores a per-host global state JSON file:
- Filename constant: `.codex-global-state.json` (embedded in `codex_app_asar/.vite/build/main.js`)
- Resolved path: `${CODEX_HOME}/.codex-global-state.json`

This is distinct from the sqlite database used for automations/inbox bookkeeping.

## CLI (codex-cli) Spawn and Resolution
The main process resolves a `codex` executable and launches it as:
`codex app-server --analytics-default-enabled`

Resolution logic (selected):
- Optional override via `CODEX_CLI_PATH` / `CUSTOM_CLI_PATH`
  (`codex_app_asar/.vite/build/main.js:530`)
- Fallback candidates include:
  - `${process.resourcesPath}/codex`
  - `${process.resourcesPath}/app.asar.unpacked/codex` (if present)
  (`codex_app_asar/.vite/build/main.js:530`)

## Renderer Message Routing (IPC Skeleton)
The preload and main process agree on channel names like:
- `codex_desktop:message-from-view`
- `codex_desktop:message-for-view`
(`codex_app_asar/.vite/build/main.js:486`, `codex_app_asar/.vite/build/preload.js:1`)

The main process gates incoming IPC by checking the sender is "trusted" (origin/path validation)
before dispatching into a per-window/per-host message handler.

