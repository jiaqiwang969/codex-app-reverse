# `codex://` Deep Links (OS -> Desktop Navigation)

Codex Desktop registers the `codex://` URL scheme and maps specific deep links to in-app routes.
This is an OS integration surface (Finder/browser -> Electron app) and is used for quick navigation
into settings, skills, and local threads.

## OS Registration (macOS Info.plist)

The app bundle declares `codex` as a URL scheme:

Anchor:
- `/Volumes/Codex Installer/Codex.app/Contents/Info.plist:77`

```xml
<key>CFBundleURLTypes</key>
...
<key>CFBundleURLSchemes</key>
<array>
  <string>codex</string>
</array>
```

Note: the mount point name can vary (`/Volumes/Codex Installer`, `/Volumes/Codex Installer 1`, etc).

## Main-Process Deep Link Parsing

### Parsing and allowed shapes

Anchor:
- `codex_app_asar/.vite/build/main.js:525` (`function gse(e){ ... }`)

`gse(url: string)` accepts only URLs that:
- start with `codex://`
- parse cleanly via `new URL(url)`
- have protocol `codex:`

Supported hosts and paths:
- `codex://settings` -> settings screen
- `codex://skills` -> skills screen
- `codex://automations` -> automations inbox with create mode
- `codex://threads/new` -> new thread
- `codex://threads/<uuid>` -> local conversation by UUID

The UUID check is explicit:
- `fse(id)` matches `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` (case-insensitive)

Anchor:
- `codex_app_asar/.vite/build/main.js:525` (`function fse(e){return/^[0-9a-f]{8}-.../i.test(e)}`)

### Mapping to UI routes

Anchor:
- `codex_app_asar/.vite/build/main.js:525` (`function hse(e){ switch(e.kind){ ... } }`)

Route mapping (`deepLink -> route`):
- `settings` -> `/settings`
- `skills` -> `/skills`
- `automations` -> `/inbox?automationMode=create`
- `threads/new` -> `/`
- `threads/<uuid>` -> `/local/<uuid>`

## Main-Process Delivery (Queue + Flush)

The deep link adapter is constructed with:
- `initialArgv: process.argv` (startup deep links)
- macOS `open-url` event listener (runtime deep links)

Anchor:
- `codex_app_asar/.vite/build/main.js:552` (`const YN=vse({ ... initialArgv:process.argv ... })`)

Behavior (from `vse()`):
- Maintains a pending deep-link queue.
- On macOS: `app.on("open-url", ...)` parses and `preventDefault()` when it consumes the URL.
- At startup: parses any deep links found in `process.argv`.
- `flushPendingDeepLinks()`:
  - ensures the primary window is visible,
  - takes the most recent deep link,
  - triggers navigation by sending a `navigate-to-route` message to the primary window.

Anchors:
- `codex_app_asar/.vite/build/main.js:525` (`function vse({ ... }) { ... flushPendingDeepLinks ... }`)
- `codex_app_asar/.vite/build/main.js:552` (`await YN.flushPendingDeepLinks()`)

Protocol registration is attempted only in packaged builds:
- `app.setAsDefaultProtocolClient("codex")`

Anchor:
- `codex_app_asar/.vite/build/main.js:525` (`registerProtocolClient(){ if(app.isPackaged) ... setAsDefaultProtocolClient(\"codex\") ... }`)

## Renderer-Side Generation (Copy App Link)

The UI can copy a deep link for a local conversation:
- `codex://threads/<conversationId>`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:1618` (`copyAppLink(rt){ ... \`codex://threads/${rt}\` ... }`)

## Quick Repro Commands

```bash
# Deep link parser and route mapping
rg -n 'function gse\\(|function hse\\(|setAsDefaultProtocolClient\\(\"codex\"\\)' codex_app_asar/.vite/build/main.js

# Bundle declares the URL scheme (mount point may vary)
nl -ba '/Volumes/Codex Installer/Codex.app/Contents/Info.plist' | sed -n '70,95p'
```

