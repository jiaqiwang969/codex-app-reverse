# Worker Subsystem (`.vite/build/worker.js`)

The desktop app offloads some tasks to Node **worker threads**.

## What Ships
Worker bundle:
- `codex_app_asar/.vite/build/worker.js`

This is the single JS bundle used by workers; the specific "worker role" is selected by a
`workerId` passed via `workerData`.

## Worker IDs (Observed)
The Electron main process enumerates worker IDs in an array:
- `OG = ["git"]` (observed by inspecting the main bundle)

This indicates at least one dedicated worker: `git`.

## Transport: Main <-> Worker
Inside the worker entrypoint:
- `workerData` includes: `workerId`, `sentryInitOptions`, `sentryRewriteFramesRoot`, `maxLogLevel`
- `parentPort` is required; otherwise the worker throws

The worker receives messages:
- `worker-request` (execute a request)
- `worker-request-cancel` (cancel an in-flight request)
- `worker-sentry-user-update` (propagate auth user info into Sentry/Datadog)

Source: `codex_app_asar/.vite/build/worker.js` (search for `DT.on("message"`).

The worker emits messages back to main:
- `worker-response`
- `worker-event`

Source: extracted via string scan of `codex_app_asar/.vite/build/worker.js` (types `worker-response`,
`worker-event` appear in the bundle).

## Renderer Integration (Via Preload + Main IPC)
Renderer can communicate with a named worker through the preload bridge:
- send: `codex_desktop:worker:<id>:from-view` (invoke)
- receive: `codex_desktop:worker:<id>:for-view` (event stream)

Source: `codex_app_asar/.vite/build/preload.js:1`

The main process registers IPC handlers for each worker id and forwards messages accordingly.

## What The `git` Worker Does (High Level)
The worker bundle contains substantial git-related logic (diffs, synced branch status, watchers)
and emits repo change events like:
- `type: "git-repo-changed"` with `changeType` such as `head` or `remote-refs`

These are wrapped as `worker-event` messages back to the main process.

Source: `codex_app_asar/.vite/build/worker.js` (search for `git-repo-changed`).

For the full method list and event shapes, see:
- `docs/19-git-worker-api.md`
