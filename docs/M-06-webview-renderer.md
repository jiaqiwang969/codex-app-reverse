# M-06 Webview / Renderer Bundle - DDD Requirements Mirror

This document mirrors `docs/06-webview-renderer.md` while re-walking the same discovery path against
the extracted renderer artifacts under `codex_app_asar/webview/`, then translating the findings
into DDD-style engineering language.

## Sources and traceability

Primary source notes:
- `docs/06-webview-renderer.md`

Primary artifacts (extracted asar):
- `codex_app_asar/webview/index.html`
- `codex_app_asar/webview/assets/index-C4i7VkvA.js`
- `codex_app_asar/webview/assets/index-BzHVyX0b.css`
- `codex_app_asar/webview/assets/` (many supporting modules/assets)

Reproduction commands:
```bash
nl -ba codex_app_asar/webview/index.html | sed -n "1,40p"
rg -n "https://ab\\.chatgpt\\.com/v1" codex_app_asar/webview/assets/index-C4i7VkvA.js | head
ls -1 codex_app_asar/webview/assets | wc -l
ls -1 codex_app_asar/webview/assets | head
```

## Bounded context and purpose

Bounded context: Renderer UI (Webview Client)

Purpose:
- Implement the user-facing desktop UI as a web application (HTML/CSS/JS) rendered inside an
  Electron BrowserWindow webContents.
- Consume a curated local platform API via the Renderer Bridge (preload/ACL) rather than accessing
  Electron/Node APIs directly.
- Apply client-side security policy (CSP) that constrains what the renderer can load/connect to.

DDD framing:
- Treat the renderer as a "client bounded context" whose domain is the presentation and UI flow.
  It integrates with the Desktop Shell and backend capabilities via published contracts (the
  preload bridge and IPC-derived message stream).

## Observed facts (validated)

### HTML entrypoint and boot assets

Source: `codex_app_asar/webview/index.html`
- Loads main JS bundle: `./assets/index-C4i7VkvA.js` (`codex_app_asar/webview/index.html:9`)
- Loads stylesheet: `./assets/index-BzHVyX0b.css` (`codex_app_asar/webview/index.html:10`)
- Root mount element: `<div id="root"></div>` (`codex_app_asar/webview/index.html:14`)

Requirements interpretation:
- The renderer is bootstrapped as a single-page web application with a single root mount point,
  typical of React-based UIs.

### Content Security Policy (CSP)

Source: `codex_app_asar/webview/index.html:11`

The shipped CSP includes:
- `default-src 'none'`
- `script-src 'self'`
- `connect-src 'self' https://ab.chatgpt.com`

Requirements interpretation:
- Direct renderer network egress is explicitly constrained. The only non-self remote origin
  allowlisted for `fetch`/XHR/WebSocket-style connections is `https://ab.chatgpt.com`.

### Feature flags / experimentation endpoint (Statsig)

The main renderer bundle contains an explicit API base:
- `https://ab.chatgpt.com/v1` (string present in `codex_app_asar/webview/assets/index-C4i7VkvA.js:2853`)

Requirements interpretation:
- The renderer is expected to call a remote feature-flagging/experimentation service directly,
  consistent with the CSP `connect-src` allowlist.

### Asset surface area

The renderer ships a large number of asset modules (syntax highlighting grammars/themes and feature
modules appear among them):
- Asset file count observed: 479 files under `codex_app_asar/webview/assets/`

Requirements interpretation:
- The renderer context is a substantial client application, and static analysis at the file level
  is likely to be "bundle-driven" (minified entrypoint + many split chunks).

## Responsibilities (engineering language)

This bounded context is responsible for:
- Presenting UI and managing user interaction flows.
- Translating UI intent into calls against published local ports (the preload bridge API) rather
  than directly invoking privileged OS capabilities.
- Consuming remote feature configuration (feature flags) under a constrained CSP.

Out of scope for this context:
- Privileged OS integration (owned by Desktop Shell).
- Process management and backend orchestration (owned by Desktop Shell).

## Ports and adapters (integration points)

Ports consumed by the renderer:
- Renderer Bridge port: `window.electronBridge` and the `window` MessageEvent stream (see
  `docs/M-05-preload-ipc.md` and `codex_app_asar/.vite/build/preload.js:1`).
- Remote feature-flagging port: `https://ab.chatgpt.com` (CSP allowlisted).

Adapters (concrete implementation artifacts):
- `index.html` as the renderer entrypoint and CSP policy carrier.
- `assets/index-*.js` as the primary compiled UI implementation.
- Split chunk modules under `assets/*.js` (feature modules, syntax/language support, etc.).

## Commands, events, and policies (client-level)

Events (browser-level):
- RendererBooted: `index.html` loads and executes the main renderer bundle.

Policies:
- CSP policy controls what the renderer may load and where it may connect.
- The renderer depends on the preload bridge for local privileged operations (by construction of
  `contextIsolation` and `nodeIntegration` settings; see `docs/M-05-preload-ipc.md`).

## Invariants and constraints

- `index.html` must reference a valid `assets/index-*.js` bundle and stylesheet for the UI to load.
- The CSP must include any remote origins required by renderer-initiated network calls; otherwise
  those calls will fail at runtime.

## Open questions

- Confirm how renderer feature flag decisions influence UI behavior and whether any other network
  origins are accessed indirectly via the Desktop Shell (vs direct renderer `connect-src`).

