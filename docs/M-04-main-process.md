# M-04 Electron Main Process (Desktop Shell) - DDD Requirements Mirror

This document mirrors `docs/04-main-process.md` while re-walking the same discovery path against
the extracted Electron main-process bundle, then translating the findings into DDD-style
engineering language focused on orchestration and composition.

## Sources and traceability

Primary source notes:
- `docs/04-main-process.md`

Executable entrypoint contract (from extracted asar):
- `codex_app_asar/package.json:6` (`"main": ".vite/build/main.js"`)

Main process bundle (extracted asar):
- `codex_app_asar/.vite/build/main.js`

Reproduction commands (selected):
```bash
# Confirm the declared Electron main entrypoint
nl -ba codex_app_asar/package.json | sed -n "1,40p"

# Pull small context windows for key constants inside the minified bundle
python - <<'PY'
from pathlib import Path
path = Path("codex_app_asar/.vite/build/main.js")
lines = path.read_text(encoding="utf-8", errors="replace").splitlines()
needles = [
  "process.env.CODEX_HOME",
  "i5=\"codex_desktop:message-from-view\"",
  "vt=\"codex_desktop:message-for-view\"",
  "u5=\"https://chatgpt.com/backend-api\"",
  "l5=\"http://localhost:8000/api\"",
  "Ile=\\\".codex-global-state.json\\\"",
  "Hi=e=>zt.isTrustedIpcSender",
  "args:[\\\"app-server\\\",\\\"--analytics-default-enabled\\\"]",
  "CODEX_CLI_PATH",
]
for needle in needles:
  for i, line in enumerate(lines, 1):
    if needle in line:
      j = line.index(needle)
      print(f\"{path}:{i}: ...{line[max(0, j-80):j+len(needle)+120]}...\")
      break
PY
```

## Bounded context and purpose

Bounded context: Desktop Shell (Electron main process)

Purpose:
- Act as the composition root for the desktop runtime: initialize the Electron app, construct the
  window manager and per-host contexts, and wire together IPC, background workers, persistence, and
  the embedded `codex` CLI in app-server mode.
- Provide privileged adapters to OS/Electron APIs that the renderer cannot directly access.
- Enforce trust and policy boundaries for renderer-originated requests (IPC sender validation,
  sandbox/approval policy shaping).

DDD framing:
- This is primarily an Application/Infrastructure orchestration context. It is not a business
  domain model; instead it coordinates multiple bounded contexts through ports/adapters and
  published contracts (IPC channels, process-spawn interfaces, filesystem locations).

See:
- `docs/M-00-context-map.md` (context map, incremental)
- `docs/M-00-ubiquitous-language.md` (terms such as CODEX_HOME, IPC channels)

## Observed facts (validated)

### External HTTP API base URLs (constants)

The main-process bundle contains explicit API base URL constants:
- Prod API base: `https://chatgpt.com/backend-api` (`codex_app_asar/.vite/build/main.js:486`)
- Dev API base: `http://localhost:8000/api` (`codex_app_asar/.vite/build/main.js:486`)

Requirement note:
- Presence of these constants indicates a Desktop Shell adapter capable of calling a remote HTTP
  backend, but this layer does not, by itself, establish which flows use them.

### IPC contract with the renderer (channel names)

The main-process bundle defines canonical IPC channel names:
- inbound: `codex_desktop:message-from-view` (`codex_app_asar/.vite/build/main.js:486`)
- outbound: `codex_desktop:message-for-view` (`codex_app_asar/.vite/build/main.js:486`)

It registers an inbound handler that gates by sender trust before dispatching:
- `Hi=e=>zt.isTrustedIpcSender(e.sender,e.senderFrame??null)` (`codex_app_asar/.vite/build/main.js:552`)
- `ipcMain.handle(i5, async (e, t) => { if(!Hi(e)) return; ... })` (`codex_app_asar/.vite/build/main.js:552`)

DDD interpretation:
- These channels form a published language between "UI client" (renderer) and the Desktop Shell.
  The trust gate is an anti-corruption policy preventing untrusted webContents from invoking shell
  capabilities.

### CODEX_HOME as the root of on-disk state

CODEX_HOME resolution is embedded in the main-process bundle:
- `process.env.CODEX_HOME ?? <homedir>/.codex` (`codex_app_asar/.vite/build/main.js:35`)

DDD interpretation:
- CODEX_HOME is the root of the Desktop Shell's persistence boundary; downstream subsystems
  (global state, sqlite, logs, skills, etc.) hang off this root.

### Global state file (per-host)

The main process constructs a global state path under CODEX_HOME:
- `.codex-global-state.json` (`codex_app_asar/.vite/build/main.js:552`)

DDD interpretation:
- This is an infrastructure persistence mechanism used by the Desktop Shell to store host-scoped
  settings/state outside of the renderer.

### Embedded CLI spawning (app-server mode)

The main process resolves and spawns the embedded CLI as an app-server process:
- Spawn arguments include: `["app-server","--analytics-default-enabled"]`
  (`codex_app_asar/.vite/build/main.js:530`)

CLI executable resolution includes environment overrides:
- `process.env.CODEX_CLI_PATH ?? process.env.CUSTOM_CLI_PATH ?? null`
  (`codex_app_asar/.vite/build/main.js:530`)

And a hard failure if no CLI is found:
- "Unable to locate the Codex CLI binary. Set CODEX_CLI_PATH or ensure the Electron resources include bin/codex."
  (`codex_app_asar/.vite/build/main.js:527`)

DDD interpretation:
- The Desktop Shell depends on an internal "App-Server" capability provided via a local process
  (the CLI). Process spawning is an infrastructure adapter; the CLI path override is a policy hook
  for swapping the implementation of that adapter.

## Responsibilities (engineering language)

This bounded context is responsible for:
- Boot orchestration: `app.whenReady()` initialization, window creation, and lifecycle handling.
- Privileged capability mediation: expose a controlled set of OS/Electron capabilities to the
  renderer through vetted IPC endpoints.
- Backend orchestration: locate and spawn the embedded `codex` CLI in app-server mode and maintain
  the connectivity required by the renderer-facing experience.
- Persistence root management: resolve CODEX_HOME and manage shell-owned state files.
- Policy enforcement: gate renderer-to-shell requests by trust checks and derive effective sandbox
  and approval policies from config (details expanded in later mirror layers).

## Ports and adapters (integration points)

Ports (consumed by the Desktop Shell):
- Electron app/window APIs (`app`, `BrowserWindow`, `ipcMain`).
- Filesystem and process APIs (read/write under CODEX_HOME; spawn child processes).
- Network stack (ability to call remote HTTP endpoints).
- OS integration (deep links, menu, dock icon, etc.).

Adapters (concrete implementations in this workspace):
- Main process bundle: `codex_app_asar/.vite/build/main.js`.
- IPC adapters: `codex_desktop:*` channels (published message shapes; sender trust gate).
- App-server adapter: spawned `codex` CLI process (resolved from env overrides or resourcesPath).

## Commands, events, and policies (orchestration-level)

Commands (conceptual, shell-level):
- InitializeDesktopRuntime (triggered by `app.whenReady()`).
- HandleRendererRequest (via `codex_desktop:message-from-view`).
- EmitRendererNotification (via `codex_desktop:message-for-view`).
- StartAppServerProcess (spawn `codex app-server ...`).

Events (conceptual, observable):
- DesktopReady
- WindowCreated / WindowFocused / AppActivated
- IpcRequestReceived (trusted/untrusted)
- AppServerStarted / AppServerExited

Policies (validated in bundle):
- Trust gate: only trusted IPC senders may access shell handlers (`isTrustedIpcSender`).
- CLI resolution policy: allow `CODEX_CLI_PATH` / `CUSTOM_CLI_PATH` override; otherwise search
  packaged locations; fail fast if unavailable.
- Persistence boundary: all shell-owned on-disk state is rooted at CODEX_HOME.

## Invariants and constraints

- The Desktop Shell must be able to locate a `codex` CLI executable to provide the app-server
  backend; otherwise it emits a fatal error ("Unable to locate the Codex CLI binary...").
- Renderer-to-shell IPC must be validated by a trust check prior to dispatch.
- CODEX_HOME must resolve deterministically (env override or per-user default).

## Open questions

- Clarify which flows use the explicit `prodApiBaseUrl` / `devApiBaseUrl` constants and how those
  flows relate to (or differ from) the local app-server process.

