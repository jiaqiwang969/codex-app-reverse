# `kse`: Electron Main's `codex app-server` Connection (Deep Dive)

This document digs into the Electron main-process class that manages the lifecycle and routing for
the embedded `codex app-server` backend.

It is a more detailed companion to:
- `docs/15-codex-cli-bridge.md` (high-level spawn + JSONL forwarding)
- `docs/17-approvals-and-server-requests.md` (server-initiated requests like approvals)

## Where This Lives
- `codex_app_asar/.vite/build/main.js:527` (`class kse`)

The class name is minified (`kse`) but its logger label is human-readable:
`"ElectronAppServerConnection"`.

## Core Responsibilities
`kse` owns:
- process supervision (spawn/restart/stop + exit/error handling)
- JSONL transport + JSON-RPC message classification
- routing between:
  - renderer-originated JSON-RPC requests (`pendingRequests`)
  - desktop-originated internal JSON-RPC requests (`internalResponseHandlers`)
  - notifications + server-initiated requests (broadcast to windows)
- desktop-side bookkeeping layered on top of protocol messages:
  - auth-token caching/invalidation
  - ephemeral-thread suppression
  - automation-runs sqlite updates (archive/unarchive/accept flows)

Source: `codex_app_asar/.vite/build/main.js:527`

## Internal State (Fields)
Notable fields on `kse`:
- `proc`, `rl`: child process + `readline.Interface`
- `initialized`, `initializingPromise`, `resolveInitialize`, `rejectInitialize`
- `listeners: Set<WebContents>`: windows registered to receive broadcasts
- `pendingRequests: Map<idKey, { sender, method, params, conversationId? }>`:
  tracks renderer requests so responses can be routed back
- `internalResponseHandlers: Map<idKey, { resolve, reject, timeout }>`:
  tracks desktop-internal requests (auth/config/skills/etc)
- `internalNotificationHandlers: Set<(notification)=>void>`:
  hooks for internal consumers
- `fatalErrorMessage`, `mostRecentErrorMessage`
- `authTokenCache`, `authTokenPromise`
- `ephemeralThreadTimeouts: Map<threadId, Timeout>`, `pendingEphemeralThreadStarts`
- `archiveThreadCwds`, `archiveThreadActions`

Source: `codex_app_asar/.vite/build/main.js:527`

## CLI Resolution + Spawn
### Local vs Host Override
The executable and args come from:
1) `hostConfig.codex_cli_command` (e.g., `["ssh", "...", "codex", "app-server"]`)
2) otherwise resolve a local `codex` executable and run:
   - `codex app-server --analytics-default-enabled`

Source: `codex_app_asar/.vite/build/main.js:530` (`resolveCliCommand(){...}`)

### Local CLI Candidate Search
The main process tries multiple candidates (first existing wins):
- `CODEX_CLI_PATH` / `CUSTOM_CLI_PATH` env override (if points to an existing file)
- `process.resourcesPath/codex` (or `codex.exe` on Windows)
- `process.resourcesPath/app.asar.unpacked/codex`
- `${repoRoot}/extension/bin/codex` (dev-ish fallback)

Source: `codex_app_asar/.vite/build/main.js:530` (`resolveLocalCliExecutable(){...}`)

### Spawn Details
Spawn:
- `child_process.spawn(executablePath, args, { stdio: ["pipe","pipe","pipe"], env })`
- stdout parsed line-by-line; each line is `JSON.parse`d

Env injects:
- `RUST_LOG` default `"warn"`
- `CODEX_INTERNAL_ORIGINATOR_OVERRIDE = "Codex Desktop"`
- plus `PATH` gets appended with `binDirectory` (when CLI resolved from a directory)

Source: `codex_app_asar/.vite/build/main.js:527`

### Exit/Error Handling
On child `exit`, the main process:
- treats exit as non-fatal if code is `0` or the app is quitting and signal is
  `SIGHUP|SIGTERM|SIGINT`
- otherwise broadcasts a fatal error including the most recent stderr line
- calls `stopProcess()` which clears maps and rejects internal waiters

Source: `codex_app_asar/.vite/build/main.js:527`

## Initialization Handshake
The connection is ready only after `initialize` succeeds:
- sends `{ id: mO, method: "initialize", params: { clientInfo: {...} } }`
- waits for a response with matching `id`

If a JSON message arrives before `initialized` and it is not that initialize response, it logs a
warning and drops the message.

Source: `codex_app_asar/.vite/build/main.js:527` (`sendInitializeRequest`, `handleIncomingLine`)

## Feature Flags Injected Into `thread/start` (`features.*` Config)
When the desktop starts a thread, it augments the `thread/start` params with a config layer derived
from a shared object named:
- `"statsig_default_enable_features"`

Mechanism:
1) `startThread(...)` reads that shared object and calls `cG(threadStartParams, statsigFeatures)`
2) `cG(...)` merges the values into `params.config`, mapping each key to `features.<key>` (unless
   already prefixed).

Relevant code:
- `statsig_default_enable_features` access: `codex_app_asar/.vite/build/main.js:527`
- `cG/uG/sG` feature mapping (prefix constant `Nw="features."`): `codex_app_asar/.vite/build/main.js:31`

This ties to the open-source `codex` config system, which includes feature gating under
`config.features.*` (example: `"features.experimental_windows_sandbox"`).

Source example: `codex/codex-rs/app-server/src/codex_message_processor.rs:1540`

## Routing Model
### Two Parallel Request Tracks
1) **Renderer-originated requests** (`pendingRequests`)
   - created by `handleClientRequest(webContents, request)`
   - response goes back to that same `webContents` if still alive

Source: `codex_app_asar/.vite/build/main.js:527` (`handleClientRequest`)

2) **Desktop-internal requests** (`internalResponseHandlers`)
   - created by `sendInternalRequest({ id, method, params })`
   - used for auth/config/skills/thread resume for automation bookkeeping
   - hard timeout: `3e4` ms (30s)

Source: `codex_app_asar/.vite/build/main.js:527` (`sendInternalRequest`)

### Message Classification
For each parsed JSON line:
- response -> `routeResponse(...)`
- server request -> broadcast `{ type:"mcp-request", request }`
- notification -> broadcast `{ type:"mcp-notification", method, params }`

Source: `codex_app_asar/.vite/build/main.js:528` (`handleIncomingLine`)

### Broadcasting to Windows
Broadcast iterates `listeners` (webContents), drops destroyed ones, and sends on the configured
`messageChannel`.

Source: `codex_app_asar/.vite/build/main.js:530` (`broadcastToWindows`)

## Error Surface
### Per-request Errors (Renderer)
If a renderer request fails before it can be forwarded (or the CLI is unavailable), the main
process responds with a JSON-RPC-ish error:
- `code: -32000` (`-32e3`)
- `message`: derived from the thrown error / string
- optional `data.code` if the thrown error carries a string `code`

Source: `codex_app_asar/.vite/build/main.js:530` (`sendErrorResponse`)

### Fatal Errors (CLI Not Usable)
`broadcastFatalError(message)`:
- stores `fatalErrorMessage`
- reports fatal via `errorReporter`
- rejects all internal requests and clears auth token cache
- broadcasts `{ type:"codex-app-server-fatal-error", errorMessage }` to all windows

Source: `codex_app_asar/.vite/build/main.js:530`

New windows that register later immediately receive the last fatal error.

Source: `codex_app_asar/.vite/build/main.js:527` (`registerWebContents`)

For the renderer-side fatal error page and the restart wiring, see:
- `docs/64-fatal-error-and-cli-restart-loop.md`

## Auth Token Caching + Invalidation
The desktop caches the ChatGPT auth token in the main process:
- `getAuthToken({ refreshToken })` returns cached token if possible
- cache fill uses `getAuthStatus` internal request with `includeToken:true`
- cache is cleared on:
  - `account/updated` notification
  - `stopProcess()` / fatal error

Source: `codex_app_asar/.vite/build/main.js:527` (`getAuthToken`, `requestAuthStatus`)
Source: `codex_app_asar/.vite/build/main.js:528` (`account/updated` notification handling)

## Ephemeral Threads (Hide No-Path Threads)
The desktop treats some threads as ephemeral and suppresses their notifications in the UI.

Mechanism:
- when starting a thread with `ephemeral:true`, it increments `pendingEphemeralThreadStarts`
  before sending `thread/start`
- on `thread/started` notification, if `pendingEphemeralThreadStarts > 0` and the thread has
  `path == null`, it calls `markEphemeralThread(threadId)` and **does not broadcast** the
  notification to windows
- for any later notifications, if `threadId` exists in `ephemeralThreadTimeouts`, it drops the
  notification entirely

The suppression TTL is:
- `Ose = 10 * 6e4` ms (10 minutes)

Source: `codex_app_asar/.vite/build/main.js:527` (`startThread`, `markEphemeralThread`, `Ose`)
Source: `codex_app_asar/.vite/build/main.js:528` (`thread/started` notification handling)

## Automation Runs Bookkeeping (Desktop-Side)
Even though turn execution lives in `codex app-server`, the desktop maintains an `automation_runs`
sqlite table and updates it in response to certain JSON-RPC responses.

### Table Schema + Statuses
Migrations define:
- `automation_runs(thread_id PRIMARY KEY, automation_id, status, read_at, thread_title, source_cwd, inbox_title, inbox_summary, created_at, updated_at, archived_user_message, archived_assistant_message, archived_reason, ...)`
- status values include: `IN_PROGRESS`, `PENDING_REVIEW`, `ACCEPTED`, `ARCHIVED`

Source: `codex_app_asar/.vite/build/main.js:51` (create table)
Source: `codex_app_asar/.vite/build/main.js:62` (status constants)

### Update Helpers
- `DH(threadId)`: set status to `ACCEPTED` (unless already `ARCHIVED`)
- `PE(threadId, reason)`: set status to `ARCHIVED`, set `archived_reason` if missing
- `kH(threadId)`: unarchive: `ARCHIVED` -> `ACCEPTED`, clear `archived_reason`, set `read_at` if missing
- `$U(threadId, userMsg, assistantMsg)`: store last messages for archived run
- `RH(threadId, title)`: persist thread title

Source: `codex_app_asar/.vite/build/main.js:69`

### When These Updates Trigger
In `routeResponse`, after a successful renderer-originated request:
- `turn/start`: if the request was associated with a `conversationId` and the input is *not* an
  "automation seed turn", it calls `DH(conversationId)` and broadcasts
  `{ type:"automation-runs-updated" }`
- `thread/unarchive`: clears local archive bookkeeping, calls `kH(threadId)`, and emits the same
  update event
- `thread/archive`: clears local archive bookkeeping, calls `PE(threadId, "auto")`, emits update,
  then fetches the thread via `thread/resume` to capture last user/assistant messages into
  `automation_runs`

Source: `codex_app_asar/.vite/build/main.js:528` (`routeResponse`, `captureAutomationArchiveMessages`)

The "automation seed turn" heuristic is a string match on input text:
`"Automation ID:"`.

Source: `codex_app_asar/.vite/build/main.js:529` (`isAutomationSeedTurn`)

### Auto-Archive Responses Originating From Electron
If `routeResponse` receives a response whose `id` starts with:
- `"electron-auto-archive:"`

and it does *not* correspond to a tracked renderer request, the main process:
- broadcasts `{ type:"mcp-response", message:<response> }` to all windows
- if successful, also broadcasts `{ type:"tasks-reload-requested" }`

Source: `codex_app_asar/.vite/build/main.js:528`
