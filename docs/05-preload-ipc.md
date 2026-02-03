# Preload Bridge + IPC Surface

Source: `codex_app_asar/.vite/build/preload.js`

Electron is configured with:
- `contextIsolation: true`
- `nodeIntegration: false`

So the renderer cannot access Node APIs directly. Instead, the preload script exposes a narrow API
to `window` via `contextBridge`.

## Exposed Globals
From `codex_app_asar/.vite/build/preload.js:1`:
- `window.codexWindowType = "electron"`
- `window.electronBridge = { ... }`

## `electronBridge` API (Renderer -> Main)
`codex_app_asar/.vite/build/preload.js:1` exposes:
- `sendMessageFromView(payload)` -> `ipcRenderer.invoke("codex_desktop:message-from-view", payload)`
- `getPathForFile(file)` -> `electron.webUtils.getPathForFile(file)` (returns a string path or null)
- `sendWorkerMessageFromView(workerId, payload)` -> invoke `codex_desktop:worker:${id}:from-view`
- `subscribeToWorkerMessages(workerId, cb)` -> listens on `codex_desktop:worker:${id}:for-view`
- `showContextMenu(payload)` -> invoke `codex_desktop:show-context-menu`
- `triggerSentryTestError()` -> invoke `codex_desktop:trigger-sentry-test`
- `getSentryInitOptions()` -> synchronous IPC `codex_desktop:get-sentry-init-options`
- `getBuildFlavor()` -> synchronous IPC `codex_desktop:get-build-flavor`

## Renderer Message Delivery (Main -> Renderer)
The preload subscribes to `"codex_desktop:message-for-view"` and re-emits messages as a standard
`window` `"message"` event:
- `ipcRenderer.on("codex_desktop:message-for-view", ...)`
  -> `window.dispatchEvent(new MessageEvent("message", { data }))`

This effectively creates a structured "message bus" that the webview UI can consume without
direct access to Electron internals.

