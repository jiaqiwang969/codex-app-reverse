# Storage + Configuration

This app uses `CODEX_HOME` (default `~/.codex`) as its primary on-disk root, even though it is an
Electron desktop app.

Note: desktop log files are *not* stored under `CODEX_HOME` on all platforms. The main process uses
an OS log directory (e.g. `~/Library/Logs/com.openai.codex` on macOS) and supports an in-app export
flow. See:
- `docs/63-desktop-logs-file-logger-and-export.md`

## CODEX_HOME Resolution
The Desktop Shell treats `CODEX_HOME` as the root of state/config for both local and multi-host
mode.

Local host (macOS/Linux):
- `CODEX_HOME = process.env.CODEX_HOME ?? path.join(os.homedir(), ".codex")`

Windows nuance:
- if a call site sets `preferWsl: true` and the app is on Windows, the Desktop Shell attempts to
  resolve CODEX_HOME from WSL first, otherwise it falls back to the host home directory.

Remote SSH hosts:
- the Desktop Shell also has a helper that resolves the *remote* CODEX_HOME by running a remote
  shell command over the host’s `terminal_command`:
  - `sh -lc 'if [ -n "$CODEX_HOME" ]; then printf "%s" "$CODEX_HOME"; else printf "%s" "$HOME/.codex"; fi'`
  - has a ~10s timeout and caches results (TTL ~24h)

Anchor:
- `codex_app_asar/.vite/build/main.js:35` (functions `zn(...)` and `mH(...)` / log tags
  `[resolveCodexHome]` and `[resolveRemoteSshCodexHome]`)

## Global State File
Electron main process uses a JSON file:
- `${CODEX_HOME}/.codex-global-state.json` (constant embedded in main bundle)

This appears to hold UI-related preferences (theme, window state, host configs, etc).

Per-host behavior:
- for the local host (`hostId: "local"`), the file path is exactly `.codex-global-state.json`
- for non-local hosts (e.g. `hostId: "ssh:<hostname>"`), the app derives a host-specific file
  by inserting an 8-char hash into the filename before the extension

Evidence:
- base filename constant: `Ile=".codex-global-state.json"`
- base path: `vB=path.join(CODEX_HOME, Ile)`
- host store: `new qF(vB, { hostId })` chooses `vB` for `"local"` and a hashed variant otherwise

Anchor:
- `codex_app_asar/.vite/build/main.js:552` (search for `Ile=".codex-global-state.json"` and `new qF(vB,{hostId:...})`)

## SQLite Database
Electron bundles `better-sqlite3` and creates a sqlite directory under `CODEX_HOME`:
- `${CODEX_HOME}/sqlite/`

DB filename depends on build flavor (prod vs dev), see `codex_app_asar/.vite/build/main.js:37`:
- `codex.db` (production)
- `codex-dev.db` (development)

The main bundle also contains schema migrations for tables like:
- `inbox_items`
- `automations`
- `automation_runs`
(`codex_app_asar/.vite/build/main.js:37`)

## Automations (TOML on Disk)
Automations are stored as TOML files under `CODEX_HOME`, not only in sqlite:
- `$CODEX_HOME/automations/<id>/automation.toml`

This behavior is described directly in the main bundle:
- `codex_app_asar/.vite/build/main.js:302`
