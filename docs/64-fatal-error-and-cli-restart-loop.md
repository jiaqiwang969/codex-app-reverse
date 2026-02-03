# Fatal Error -> Restart Loop (Desktop <-> `codex app-server`)

This note documents the end-to-end path when the embedded `codex app-server` (spawned from
`codex-cli`) becomes unusable (spawn failure, stderr error, unexpected exit), and how the Electron
UI surfaces a fatal error page that can request a backend restart.

This is a coupling point between:
- Electron **main** process process-supervision (`kse`)
- Electron **renderer** fatal-error UX (`FatalErrorGate`)
- Desktop-internal IPC message `codex-app-server-restart`

Non-goal: bypassing auth/licensing/integrity checks. This is about resiliency and UX wiring.

## Main Process: Detecting Fatal Backend Failures

### Spawn and stderr capture
`kse.startLocalTransport()`:
- resolves the CLI command (local `codex` or `hostConfig.codex_cli_command`)
- spawns via `child_process.spawn(..., { stdio:["pipe","pipe","pipe"], env })`
- tracks `mostRecentErrorMessage` from:
  - `proc.on("error", ...)` (`error.message`)
  - `proc.stderr.on("data", ...)` (trimmed line)

Anchors:
- `codex_app_asar/.vite/build/main.js:527` (`async startLocalTransport()`)

### Unexpected exit -> broadcast fatal
When the backend process exits:
- exit is treated as *non-fatal* if:
  - `code === 0`, or
  - app is quitting and `signal in {SIGHUP,SIGTERM,SIGINT}`
- otherwise, the main process constructs a user-facing fatal message:

`Codex app-server exited unexpectedly (code=<code>, signal=<signal>).\nMost recent error: <line>`

and calls `broadcastFatalError(...)`, which broadcasts to all windows:
- `{ type: "codex-app-server-fatal-error", errorMessage: <string> }`

Anchors:
- `codex_app_asar/.vite/build/main.js:527` (exit handler in `startLocalTransport`)
- `codex_app_asar/.vite/build/main.js:527` (`broadcastFatalError`)

## Renderer: Showing A Fatal Error Page

### Message reception
The renderer `MessageHandler` listens for desktop messages and routes them via a big `switch`.
On:
- `type: "codex-app-server-fatal-error"`

it sets a global atom `aFatalError`.

Anchors:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2853` (`case "codex-app-server-fatal-error": { ft(yt); ... }`)
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2853` (`const aFatalError=atom(null)`)

Note: this renderer bundle does **not** reference a `codex-app-server-initialized` message type; it
only contains `codex-app-server-fatal-error` and `codex-app-server-restart`.

### FatalErrorGate -> restart request
When `aFatalError` is non-null, `FatalErrorGate` renders `FatalErrorPage`.
The “reset” path clears `aFatalError` and dispatches:
- `messageBus.dispatchMessage("codex-app-server-restart", { errorMessage: null })`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2298` (`messageBus.dispatchMessage("codex-app-server-restart" ...)`)

## Main Process: Handling The Restart Request

The Electron main `electron-message-handler` (`Sue.handleMessage`) handles:
- `type: "codex-app-server-restart"`

by calling:
- `await this.mcpConnection.restart()`

Anchor:
- `codex_app_asar/.vite/build/main.js:533` (`case "codex-app-server-restart": { await this.mcpConnection.restart() ... }`)

`kse.restart()` (in the app-server connection) then:
- `stopProcess()`
- clears `fatalErrorMessage`
- `ensureReady()` (respawns and re-initializes)

Anchor:
- `codex_app_asar/.vite/build/main.js:527` (`async restart(){...}`)

## Related Docs
- `docs/14-electron-message-protocol.md` (desktop-internal message type catalog; includes `codex-app-server-restart`)
- `docs/18-app-server-connection-internals.md` (deep dive on `kse`: spawn, initialize handshake, fatal error broadcast)
