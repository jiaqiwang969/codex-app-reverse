# M-18 `kse`: Electron Main's `codex app-server` Connection (Internals) - DDD Requirements Mirror

This document mirrors `docs/18-app-server-connection-internals.md` by re-walking the Desktop Shell
implementation of the app-server connection (`class kse`, logger `ElectronAppServerConnection`)
and translating it into DDD-oriented integration requirements (policies, invariants, and adapter
responsibilities).

## Sources and traceability

Primary source notes:
- `docs/18-app-server-connection-internals.md`

Implementation anchors:
- Connection implementation: `codex_app_asar/.vite/build/main.js:527` (`class kse`, logger label)
- Incoming message classification: `codex_app_asar/.vite/build/main.js:528` (`handleIncomingLine`)
- Response routing + automation bookkeeping: `codex_app_asar/.vite/build/main.js:528` (`routeResponse`)
- Seed-turn heuristic + JSONL writes: `codex_app_asar/.vite/build/main.js:529` (`isAutomationSeedTurn`, `sendMessage`)
- Broadcast + error helpers: `codex_app_asar/.vite/build/main.js:530` (`broadcastToWindows`, `sendErrorResponse`, `broadcastFatalError`)
- Feature flag mapping helper (`features.` prefix): `codex_app_asar/.vite/build/main.js:31` (`Nw="features."`, `cG/uG`)
- Desktop sqlite migrations for automation runs + statuses + helpers:
  - `codex_app_asar/.vite/build/main.js:51` (migration creates `automation_runs`)
  - `codex_app_asar/.vite/build/main.js:62` (status constants include `IN_PROGRESS`, `PENDING_REVIEW`, `ACCEPTED`, `ARCHIVED`)
  - `codex_app_asar/.vite/build/main.js:69` (update helper functions like `DH`, `PE`, `$U`, `RH`)

Published Language references:
- App-server protocol overview: `codex/codex-rs/app-server/README.md:22` (JSONL stdio; JSON-RPC semantics)
- Approvals are server-initiated requests: `codex/codex-rs/app-server/README.md:513`

Cross-references (mirror set):
- `docs/M-15-codex-cli-bridge.md` (spawn/transport, `mcp-*` envelope bridge)
- `docs/M-17-approvals-and-server-requests.md` (ServerRequest methods and approval flows)
- `docs/M-08-storage-config.md` (sqlite presence and CODEX_HOME storage boundary)

Reproduction commands (selected):
```bash
# Locate the connection class and logger label
rg -n 'class kse\\b|ElectronAppServerConnection' codex_app_asar/.vite/build/main.js

# Inspect initialization + message classification
rg -n 'sendInitializeRequest\\(\\)|handleIncomingLine\\(|Server request received|Message before initialization' \
  codex_app_asar/.vite/build/main.js

# Inspect routing + automation bookkeeping hooks
rg -n 'routeResponse\\(|electron-auto-archive:|captureAutomationArchiveMessages\\(|isAutomationSeedTurn\\(' \
  codex_app_asar/.vite/build/main.js

# Inspect fatal/per-request error helpers
rg -n 'sendErrorResponse\\(|broadcastFatalError\\(' codex_app_asar/.vite/build/main.js
```

## Bounded context and purpose

Bounded context: Desktop Shell (Backend Connection and Routing)

Purpose:
- Provide a long-lived, per-host connection to a `codex app-server` transport stream.
- Enforce lifecycle invariants (initialize-first) and supervise the backend process.
- Act as the in-process router/ACL between:
  - Desktop Internal Messaging (`mcp-*` envelopes, renderer-originated requests), and
  - the Local Backend Published Language (app-server JSON-RPC-like messages over JSONL).
- Apply Desktop Shell application policies layered on top of the Published Language:
  - auth token caching and invalidation,
  - ephemeral thread suppression,
  - automation run bookkeeping in a local sqlite table,
  - feature-flag config injection into `thread/start`.

DDD framing:
- Treat `kse` as an application service inside the Desktop Shell bounded context. It is stateful
  (holds correlation maps and caches) but its "domain" is orchestration and integration, not the
  user conversation domain itself.

## Responsibilities (validated)

### 1) Process supervision and transport framing

Process lifecycle:
- Spawns or restarts the backend transport process and monitors `error` and `exit` events.
  (`codex_app_asar/.vite/build/main.js:527`)

Exit policy (non-fatal vs fatal):
- Treat exit as non-fatal when:
  - exit code is `0`, or
  - the app is quitting and the signal is `SIGHUP|SIGTERM|SIGINT`.
- Otherwise, broadcast a fatal error including the most recent stderr line.
  (`codex_app_asar/.vite/build/main.js:527`)

Transport framing:
- Outbound: write JSON + newline (JSONL) to stdin.
  (`codex_app_asar/.vite/build/main.js:529`)
- Inbound: parse stdout line-by-line as JSON objects.
  (`codex_app_asar/.vite/build/main.js:528`)

### 2) Initialize-first lifecycle invariant

Handshake:
- Sends `initialize` with a constant request id (`mO`) and `clientInfo` identifying Codex Desktop.
  (`codex_app_asar/.vite/build/main.js:528`)

Invariant:
- Before `initialized` is set, the connection only accepts the matching initialize response.
- Any other inbound message before initialization is logged and dropped.
  (`codex_app_asar/.vite/build/main.js:528`)

### 3) Message classification and routing

Inbound classification (backend -> Desktop Shell):
- Response: route via `routeResponse`.
- Server request: broadcast to windows as `{ type: "mcp-request", request: ... }`.
- Notification: broadcast to windows as `{ type: "mcp-notification", method, params }`, with
  additional internal handlers and suppression policies (ephemeral threads).
  (`codex_app_asar/.vite/build/main.js:528`)

Outbound routing (renderer -> backend):
- Renderer-originated requests are correlated via `pendingRequests` (sender webContents, method,
  params, derived conversationId) and forwarded to the backend.
  (`codex_app_asar/.vite/build/main.js:527`)
- Desktop-originated internal requests are correlated via `internalResponseHandlers` with a
  30-second timeout and forwarded to the backend as normal JSON-RPC-like requests.
  (`codex_app_asar/.vite/build/main.js:527`)

## Correlation model (maps as application-level state)

Renderer request correlation (`pendingRequests`):
- Key: `toRequestKey(request.id)`.
- Value includes:
  - `sender` (webContents),
  - `method`, `params`,
  - `conversationId` derived from params when possible.
  (`codex_app_asar/.vite/build/main.js:527`)

Internal request correlation (`internalResponseHandlers`):
- Key: `toRequestKey(request.id)`.
- Value: `{ resolve, reject, timeout }`, with a fixed 30-second timeout.
- Duplicate ids are rejected early.
  (`codex_app_asar/.vite/build/main.js:527`)

Policy: when a window is destroyed:
- Remove it from listeners and drop any pending requests originating from it.
  (`codex_app_asar/.vite/build/main.js:527`)

## Desktop Shell policies layered on the Published Language

### Feature flag injection into `thread/start` params

Observed behavior:
- When starting a thread, the Desktop Shell reads a shared object named:
  - `statsig_default_enable_features`
- It merges that object into the `thread/start` params as config keys with `features.` prefix,
  unless already prefixed.
  (`codex_app_asar/.vite/build/main.js:527`, `codex_app_asar/.vite/build/main.js:31`)

DDD interpretation:
- This is a client-side configuration layering policy applied at the boundary. It allows the UI
  (or Desktop Shell runtime state) to influence backend feature gating without changing the
  Published Language itself.

### Per-request errors vs fatal errors

Per-request error (renderer request cannot be delivered):
- Send a JSON-RPC-like error response to the originating window with:
  - `code: -32000` (`-32e3` in bundle),
  - `message` derived from thrown error or a default "not available" string,
  - optional `error.data.code` when the thrown object carries a string `code`.
  (`codex_app_asar/.vite/build/main.js:530`)

Fatal error (backend transport unusable):
- Record `fatalErrorMessage`, report via errorReporter, reject all internal requests, clear auth
  token cache, then broadcast:
  - `{ type: "codex-app-server-fatal-error", errorMessage }`
  (`codex_app_asar/.vite/build/main.js:530`)

Late join behavior:
- When a new window registers, it immediately receives the last fatal error (if any).
  (`codex_app_asar/.vite/build/main.js:527`)

### Auth token caching and invalidation

Observed behavior:
- The Desktop Shell exposes `getAuthToken({ refreshToken })`:
  - returns cached token when `refreshToken` is false and a cached value exists,
  - otherwise performs an internal request `getAuthStatus` with `includeToken: true`.
  (`codex_app_asar/.vite/build/main.js:527`)

Invalidation policy:
- Clear token cache on `account/updated` server notification.
  (`codex_app_asar/.vite/build/main.js:528`)
- Clear token cache when the process stops or on fatal errors (via `stopProcess` /
  `broadcastFatalError` path).
  (`codex_app_asar/.vite/build/main.js:527`, `codex_app_asar/.vite/build/main.js:530`)

DDD interpretation:
- This is a local read-through cache owned by the Desktop Shell bounded context. It reduces backend
  round-trips and centralizes credential material handling in the privileged main process.

### Ephemeral thread suppression (UI policy)

Observed behavior:
- When starting a thread with `ephemeral: true`, the connection increments a counter before sending
  the request and decrements it in a `finally` block.
  (`codex_app_asar/.vite/build/main.js:527`)
- When a `thread/started` notification arrives while `pendingEphemeralThreadStarts > 0` and the
  thread has `path == null`, the Desktop Shell marks the thread id as ephemeral and suppresses the
  broadcast to windows.
  (`codex_app_asar/.vite/build/main.js:528`)
- For subsequent notifications that carry that thread id, the Desktop Shell drops them while the
  thread is considered ephemeral.
  (`codex_app_asar/.vite/build/main.js:528`)
- Ephemeral marking uses a TTL of `Ose = 10 * 6e4` ms (10 minutes).
  (`codex_app_asar/.vite/build/main.js:527`)

DDD interpretation:
- This is a presentation-layer policy implemented in the Desktop Shell to hide "no-path" threads
  that are meant to be temporary. It is not part of the backend Published Language.

### Automation runs bookkeeping (Desktop-side projection)

Observed local projection:
- The Desktop Shell maintains an `automation_runs` table in its sqlite store and updates it based
  on certain backend responses.
  (`codex_app_asar/.vite/build/main.js:51`, `codex_app_asar/.vite/build/main.js:528`)

Statuses (observed set):
- `IN_PROGRESS`, `PENDING_REVIEW`, `ACCEPTED`, `ARCHIVED`
  (`codex_app_asar/.vite/build/main.js:62`)

Update helpers (examples):
- `DH(threadId)` sets `ACCEPTED` unless already `ARCHIVED`.
- `PE(threadId, reason)` sets `ARCHIVED` and stores `archived_reason` if missing.
- `$U(threadId, userMsg, assistantMsg)` stores archived last messages.
- `RH(threadId, title)` persists thread title.
  (`codex_app_asar/.vite/build/main.js:69`)

Trigger points (response routing policy):
- On successful `turn/start` for a non-seed automation turn, update status and broadcast an update.
- On successful `thread/archive` / `thread/unarchive`, update status and broadcast an update.
  (`codex_app_asar/.vite/build/main.js:528`)

Seed-turn heuristic:
- Treat a turn as an "automation seed turn" when an input text chunk includes the substring
  `"Automation ID:"`.
  (`codex_app_asar/.vite/build/main.js:529`)

Archive message capture:
- After archiving, the Desktop Shell may `thread/resume` and extract the last user/assistant
  messages to persist into `automation_runs`.
  (`codex_app_asar/.vite/build/main.js:528`)

Auto-archive responses (Electron-originated request ids):
- If a response id starts with `electron-auto-archive:` and there is no tracked renderer request,
  the Desktop Shell broadcasts the response to all windows and requests task reload on success.
  (`codex_app_asar/.vite/build/main.js:528`)

DDD interpretation:
- `automation_runs` is a local read model (projection) maintained by the Desktop Shell to support
  inbox/task UX. It is derived from backend protocol outcomes but is owned and persisted locally.

## Ports and adapters (integration architecture)

Ports required by the Desktop Shell application service:
- BackendTransportPort: spawn/obtain a bidirectional stdio stream for the app-server protocol.
- WindowBroadcastPort: deliver events and server requests to all registered windows.
- CorrelationStorePort: track pending/in-flight requests and internal waiters.
- LocalProjectionPort: update desktop-owned read models (sqlite automation runs).
- FeatureFlagSourcePort: provide default feature flags (shared object repository).
- ObservabilityPort: spans/logs/error reporting for failures and latencies.

Adapters observed:
- Node child-process + readline adapter (JSONL over stdio).
  (`codex_app_asar/.vite/build/main.js:527`, `codex_app_asar/.vite/build/main.js:528`)
- Electron webContents adapter for broadcast/targeted replies.
  (`codex_app_asar/.vite/build/main.js:527`, `codex_app_asar/.vite/build/main.js:530`)
- better-sqlite3 adapter for local projections.
  (`codex_app_asar/.vite/build/main.js:37`, `codex_app_asar/.vite/build/main.js:51`)
- SharedObjectRepository adapter for runtime feature defaults.
  (`codex_app_asar/.vite/build/main.js:527`, `codex_app_asar/.vite/build/main.js:533`)

## Open questions

- The connection applies several Desktop-specific policies (ephemeral threads, automation runs).
  As the docs evolve, decide whether these should be treated as explicit application services with
  their own published events, rather than embedded in the transport/router layer.

