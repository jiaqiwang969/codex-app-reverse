# M-16 Worker Subsystem (Node Worker Threads) - DDD Requirements Mirror

This document mirrors `docs/16-worker-subsystem.md` by re-walking how the Desktop Shell uses Node
worker threads (`.vite/build/worker.js`) and translating the result into DDD-oriented integration
requirements (bounded context, published language, ports/adapters, policies).

## Sources and traceability

Primary source notes:
- `docs/16-worker-subsystem.md`

What ships:
- Worker bundle: `codex_app_asar/.vite/build/worker.js`

Desktop Shell worker id inventory and registration:
- Worker id list (observed): `codex_app_asar/.vite/build/main.js:31` (`const OG=["git"];`)
- Main-process registration: `codex_app_asar/.vite/build/main.js:552`
  - `for (const e of OG) { const t = new Zoe(e); ... ipcMain.handle(d5(e), ...) }`

Worker IPC channel names:
- Desktop Shell: `codex_app_asar/.vite/build/main.js:486`
  - `d5(id) -> "codex_desktop:worker:<id>:from-view"`
  - `f5(id) -> "codex_desktop:worker:<id>:for-view"`
- Preload bridge (renderer-facing API): `codex_app_asar/.vite/build/preload.js:1`
  - `sendWorkerMessageFromView(id, msg)` uses `ipcRenderer.invoke("codex_desktop:worker:<id>:from-view", msg)`
  - `subscribeToWorkerMessages(id, cb)` listens on `ipcRenderer.on("codex_desktop:worker:<id>:for-view", ...)`

Worker spawn and workerData contract (Desktop Shell -> worker thread):
- Worker manager spawns `worker.js` with `workerData`:
  - `{ workerId, sentryInitOptions, sentryRewriteFramesRoot, maxLogLevel }`
  (`codex_app_asar/.vite/build/main.js:515`)

Worker entrypoint contract (inside `worker.js`):
- Requires `parentPort` and reads `workerData`:
  - `const { workerId, sentryInitOptions, sentryRewriteFramesRoot, maxLogLevel } = workerData`
  - throws if `parentPort` is missing
  (`codex_app_asar/.vite/build/worker.js:303`, `codex_app_asar/.vite/build/worker.js:1`)

Worker message types (main <-> worker):
- Worker inbound (from main): `worker-request`, `worker-request-cancel`, `worker-sentry-user-update`
  (`codex_app_asar/.vite/build/worker.js:303`)
- Worker outbound (to main): `worker-response`, `worker-event`
  (`codex_app_asar/.vite/build/worker.js:301`)

Git worker signals (sample event):
- `git-repo-changed` events wrapped as `worker-event`
  (`codex_app_asar/.vite/build/worker.js:301`)

Cross-reference:
- `docs/19-git-worker-api.md` (detailed request/event shapes for the `git` worker)

Reproduction commands (selected):
```bash
# Worker id inventory and worker IPC channel builders
rg -n 'const OG=\\[\"git\"\\]|function d5\\(|function f5\\(' codex_app_asar/.vite/build/main.js

# Worker manager spawn (new Worker(..., workerData: ...))
rg -n 'ensureWorker\\(\\)|new Vv\\.Worker\\(|workerData:\\{workerId:' codex_app_asar/.vite/build/main.js

# Worker entrypoint: workerData destructure + parentPort message loop
rg -n 'worker-entry must be run|workerId:pc|parentPort|worker-request|worker-request-cancel|worker-sentry-user-update' \
  codex_app_asar/.vite/build/worker.js

# Renderer-facing API for worker messaging
rg -n 'sendWorkerMessageFromView|subscribeToWorkerMessages|codex_desktop:worker:' codex_app_asar/.vite/build/preload.js
```

## Bounded context and purpose

Bounded context: Worker Subsystem (Background Processing)

Purpose:
- Offload high-cost work (CPU- or IO-heavy operations, long-lived watchers) away from the Desktop
  Shell main-process event loop by executing it inside Node worker threads.
- Provide a per-worker published message contract that the Desktop Shell can route to/from:
  - renderer webContents (UI clients), and
  - worker threads (background executors).

DDD framing:
- The Worker Subsystem is a process boundary inside the Desktop Shell bounded context.
- The worker message contract (`worker-request` / `worker-response` / `worker-event`) functions as
  an internal Published Language for background capabilities.

## Published language: worker bus protocol (internal)

The worker bus protocol is a `type`-discriminated message contract carried over two hops:
1) Renderer <-> Desktop Shell (IPC channels `codex_desktop:worker:<id>:{from-view,for-view}`)
2) Desktop Shell <-> worker thread (`parentPort.postMessage` / `parentPort.on("message")`)

Observed message types:
- Commands (to worker):
  - `worker-request` (execute a request)
  - `worker-request-cancel` (cancel an in-flight request)
  - `worker-sentry-user-update` (propagate user identity into worker observability)
  (`codex_app_asar/.vite/build/worker.js:303`, `codex_app_asar/.vite/build/main.js:515`)
- Replies and events (from worker):
  - `worker-response` (correlated response with `response.id`)
  - `worker-event` (broadcast-style event)
  (`codex_app_asar/.vite/build/worker.js:301`)

## Worker roles (workerId) and current inventory

Role selection:
- The same `worker.js` bundle can host multiple roles. The active role is selected using
  `workerData.workerId` (Desktop Shell supplies it at spawn time; worker reads it at startup).
  (`codex_app_asar/.vite/build/main.js:515`, `codex_app_asar/.vite/build/worker.js:303`)

Observed worker ids in this build:
- `git`
  (`codex_app_asar/.vite/build/main.js:31`)

Requirements interpretation:
- The Desktop Shell must treat `workerId` as the routing key for:
  - which worker thread instance a request is posted to, and
  - which IPC channel pair a renderer window uses to send/receive messages.

## Routing and correlation policies (Desktop Shell responsibilities)

Per-worker IPC channel policy:
- Inbound renderer messages are received via `ipcMain.handle("codex_desktop:worker:<id>:from-view", ...)`.
  The Desktop Shell creates one handler per worker id.
  (`codex_app_asar/.vite/build/main.js:552`, `codex_app_asar/.vite/build/main.js:486`)
- Outbound messages are sent to renderer windows via `webContents.send("codex_desktop:worker:<id>:for-view", ...)`.
  (`codex_app_asar/.vite/build/main.js:515`)

Correlation policy (request/response):
- The Desktop Shell tracks pending requests by request id and remembers the originating
  `webContents`, then routes `worker-response` back to that origin.
  (`codex_app_asar/.vite/build/main.js:515`)

Broadcast policy (events):
- Non-response worker messages (e.g., `worker-event`) are broadcast to known webContents
  registered for that worker id.
  (`codex_app_asar/.vite/build/main.js:515`)

Lifecycle cleanup policy:
- When a renderer webContents is destroyed, the Desktop Shell cancels any pending worker requests
  that originated from it by posting `worker-request-cancel` to the worker.
  (`codex_app_asar/.vite/build/main.js:515`)

Identity propagation policy:
- If the Desktop Shell has a "latest auth user", it posts `worker-sentry-user-update` after the
  worker is created so worker logs/telemetry can be attributed.
  (`codex_app_asar/.vite/build/main.js:515`, `codex_app_asar/.vite/build/worker.js:303`)

## Invariants and constraints

Worker thread invariant:
- The worker entrypoint requires a worker-thread context; it throws if `parentPort` is missing.
  (`codex_app_asar/.vite/build/worker.js:303`)

Routing invariant (workerId matching):
- Both the Desktop Shell and worker entrypoint gate messages by `workerId`:
  - the Desktop Shell warns/drops messages when the payload workerId does not match the bus workerId
    (`codex_app_asar/.vite/build/main.js:515`)
  - the worker ignores messages whose `workerId` does not match its `workerData.workerId`
    (`codex_app_asar/.vite/build/worker.js:303`)

Bundle location invariant:
- The Desktop Shell resolves the worker script as `join(__dirname, "worker.js")` at runtime.
  (`codex_app_asar/.vite/build/main.js:515`)

## Git worker (observed capabilities at this layer)

At this layer we only assert what is directly visible from the worker bundle:
- The `git` worker emits repo change events via `worker-event`, including:
  - `{ type: "git-repo-changed", changeType: "head" | "remote-refs" | "synced-branch", ... }`
  (`codex_app_asar/.vite/build/worker.js:301`)

For the full command API and event shapes, treat `docs/19-git-worker-api.md` as the deeper
Published Language for this worker role.

## Open questions

- The Desktop Shell electron-message-handler includes `case "worker-request"` /
  `case "worker-request-cancel"` as no-ops in this build; confirm whether an older/newer build
  routes worker requests through the general `message-from-view` protocol instead of the dedicated
  `codex_desktop:worker:*` channels.
  (`codex_app_asar/.vite/build/main.js:533`)

