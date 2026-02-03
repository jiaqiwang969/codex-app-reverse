# M-05 Preload Bridge and IPC Surface - DDD Requirements Mirror

This document mirrors `docs/05-preload-ipc.md` while re-walking the same discovery path against the
extracted preload bundle and the Desktop Shell (main process) configuration that loads it, then
translating the findings into DDD-style engineering language.

## Sources and traceability

Primary source notes:
- `docs/05-preload-ipc.md`

Preload bundle (extracted asar):
- `codex_app_asar/.vite/build/preload.js`

Desktop Shell window configuration (preload + isolation flags):
- `codex_app_asar/.vite/build/main.js:552` (BrowserWindow `webPreferences`)

Reproduction commands:
```bash
# Inspect the preload bundle (single-line minified output)
nl -ba codex_app_asar/.vite/build/preload.js | sed -n "1,40p"

# Confirm the BrowserWindow security posture that makes preload the only privileged bridge
rg -n "contextIsolation:!0,nodeIntegration:!1" codex_app_asar/.vite/build/main.js
```

## Bounded context and purpose

Bounded context: Renderer Bridge (Preload Script / Anti-Corruption Layer)

Purpose:
- Enforce the privilege boundary between the untrusted renderer (webview UI) and the privileged
  Desktop Shell (Electron main process).
- Provide a narrow, stable port for the renderer to request privileged operations via IPC.
- Translate Desktop Shell outbound IPC into a browser-native message surface so the renderer can
  consume it without Electron internals.

DDD framing:
- Treat the preload as an Anti-Corruption Layer (ACL) between the "Renderer UI" client context and
  the Desktop Shell context. The ACL exposes a published interface (`window.electronBridge`) that
  is intentionally smaller than Electron's full API surface.

## Observed facts (validated)

### Security posture: context isolation and no Node integration

The Desktop Shell creates BrowserWindows with:
- `contextIsolation: true`
- `nodeIntegration: false`

Source: `codex_app_asar/.vite/build/main.js:552` (BrowserWindow `webPreferences`).

Requirements interpretation:
- The renderer cannot access Node/Electron APIs directly; the preload is the required mediation
  point for privileged capabilities.

### Exposed globals (published renderer-facing interface)

The preload exposes two globals into the renderer world:
- `codexWindowType` set to `"electron"`
- `electronBridge` object containing the renderer-to-shell API

Source: `codex_app_asar/.vite/build/preload.js:1` (`contextBridge.exposeInMainWorld(...)`).

### Renderer -> Desktop Shell operations (IPC commands/queries)

The preload implements `electronBridge` as a set of commands (async) and queries (sync/cached):

Commands (async, implemented via `ipcRenderer.invoke(...)`):
- `sendMessageFromView(payload)` -> `invoke("codex_desktop:message-from-view", payload)`
- `sendWorkerMessageFromView(workerId, payload)` -> `invoke("codex_desktop:worker:${id}:from-view", payload)`
- `showContextMenu(payload)` -> `invoke("codex_desktop:show-context-menu", payload)`
- `triggerSentryTestError()` -> `invoke("codex_desktop:trigger-sentry-test")`

Queries (sync/cached in preload at load time):
- `getSentryInitOptions()` -> cached result of `ipcRenderer.sendSync("codex_desktop:get-sentry-init-options")`
- `getBuildFlavor()` -> cached result of `ipcRenderer.sendSync("codex_desktop:get-build-flavor")`

Utility (renderer-side file adapter):
- `getPathForFile(file)` -> `electron.webUtils.getPathForFile(file)` returning `string | null`

Source: `codex_app_asar/.vite/build/preload.js:1`.

Requirements interpretation:
- `electronBridge` is a Port exposed to the renderer. Its adapter implementation is Electron IPC.
- The mix of `invoke` and `sendSync` encodes a policy: some data is treated as immutable during a
  window lifetime (build flavor, Sentry init options), while other requests are asynchronous.

### Worker message subscription (Desktop Shell -> Renderer)

The preload also exposes a subscription helper:
- `subscribeToWorkerMessages(workerId, cb)` attaches an `ipcRenderer.on("codex_desktop:worker:${id}:for-view")`
  listener and fans out each event payload to registered callbacks.
- It returns an unsubscribe function that removes the underlying IPC listener when the last
  callback for that workerId is removed.

Source: `codex_app_asar/.vite/build/preload.js:1`.

Requirements interpretation:
- This is a small in-memory event bus adapter that normalizes "one Electron listener" into "many
  renderer callbacks" with deterministic cleanup.

### Desktop Shell -> Renderer message delivery (browser-native event surface)

The preload listens on:
- `ipcRenderer.on("codex_desktop:message-for-view", ...)`

and re-emits each payload as:
- `window.dispatchEvent(new MessageEvent("message", { data }))`

Source: `codex_app_asar/.vite/build/preload.js:1`.

Requirements interpretation:
- This is an explicit translation from Electron IPC to the standard web `message` event surface,
  allowing the renderer UI to consume a message stream without importing `ipcRenderer`.

## Responsibilities (engineering language)

This bounded context is responsible for:
- Privilege separation: keep Node/Electron APIs out of the renderer and expose only a curated API.
- Contract publication: define a stable renderer-facing interface (`codexWindowType`,
  `electronBridge`).
- IPC adaptation: map renderer calls into the Desktop Shell's IPC channels (invoke/sendSync).
- Message translation: convert Desktop Shell outbound messages into browser-native events.
- Worker fanout: provide subscription management for per-worker message channels.

## Ports and adapters (integration points)

Ports (renderer-facing):
- `window.codexWindowType: "electron"`
- `window.electronBridge: { ... }`
- `window` `"message"` event stream carrying Desktop Shell messages in `event.data`

Ports (shell-facing):
- Electron IPC channels (`codex_desktop:*` and `codex_desktop:worker:*`).

Adapters (concrete implementations):
- Electron `contextBridge` to expose globals.
- Electron `ipcRenderer.invoke` / `ipcRenderer.sendSync` / `ipcRenderer.on` for transport.
- `electron.webUtils.getPathForFile` as the file-path adapter for `File` objects.

## Commands, events, and policies (boundary-level)

Commands (renderer -> shell):
- SendShellMessage (generic payload on `codex_desktop:message-from-view`)
- ShowContextMenu
- TriggerSentryTestError
- SendWorkerMessage

Events (shell -> renderer):
- ShellMessageDelivered (via browser `message` event)
- WorkerMessageDelivered (via `subscribeToWorkerMessages`)

Policies:
- Isolation policy: `contextIsolation=true` and `nodeIntegration=false` force all privileged access
  through this ACL.
- Sync query policy: `getBuildFlavor` and `getSentryInitOptions` are computed once at preload load
  time and treated as constants thereafter.

## Invariants and constraints

- The preload must be registered as the BrowserWindow preload script; otherwise the renderer cannot
  access `electronBridge` and cannot communicate with the Desktop Shell in the intended way.
- The published interface names (`codexWindowType`, `electronBridge`) are part of the renderer's
  contract and must remain stable for the UI to boot.
- The message-for-view channel must be bridged into `window` events to keep renderer code free of
  Electron internals (by design of this layer).

## Open questions

- None for this layer.

