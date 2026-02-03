# `app://` Protocol (Packaged Renderer File Serving)

Codex Desktop uses a custom Electron protocol scheme, `app://`, as the **origin** for the packaged
renderer (the `webview/` folder). This gives the UI a stable "secure" origin for CSP (`'self'`)
without using `file://`.

## Why It Exists

`codex_app_asar/webview/index.html` includes a restrictive CSP:
- `default-src 'none'`
- `script-src 'self'`
- `connect-src 'self' https://ab.chatgpt.com`

Anchor:
- `codex_app_asar/webview/index.html:11`

That implies the app needs a consistent origin where `'self'` can load JS/CSS/assets. The main
process provides that origin via `app://-/*` (note the `-` host placeholder).

## Main-Process Implementation

The scheme is implemented in the Electron main bundle:

### Scheme + URL shape

Anchor:
- `codex_app_asar/.vite/build/main.js:525`

Observed constants:
- Scheme: `vp = "app"`
- Host placeholder: `Yj = "-"` (so the renderer origin is `app://-`)
- Entry HTML: `Zj = "index.html"`
- Special file bridge prefix: `Kj = "/@fs"`

The helper `sse(initialRoute)` builds the initial load URL:
- `app://-/index.html?initialRoute=<route>`

Anchor:
- `codex_app_asar/.vite/build/main.js:525` (`function sse(e){ const t=new URL(\`\${ase}/\${Zj}\`); ... }`)

### Path resolution rules (`cse(url, webviewRoot)`)

Anchor:
- `codex_app_asar/.vite/build/main.js:525` (`function cse(e,t){ ... }`)

Rules:
- Reject if the URL does not start with `app://`.
- Reject if `URL.host` is present and not equal to `-`.
- Reject traversal attempts:
  - `decodeURIComponent(pathname)` must succeed.
  - After normalizing `\\` to `/`, any `..` segment rejects the request.
- If the request path starts with `/@fs`, delegate to `pse()` (see below).
- Otherwise:
  - Normalize to a posix path.
  - Map `/` or empty to `<webviewRoot>/index.html`.
  - Reject `..` and any path that resolves outside `<webviewRoot>`.

### `/@fs` image-only escape hatch (`pse(pathname)`)

Anchor:
- `codex_app_asar/.vite/build/main.js:525` (`function pse(e){ ... ise.lookup(a) ... o.startsWith(\"image/\") ... }`)

Behavior:
- Accepts `app://-/@fs/<percent-encoded absolute path>`.
- Requires absolute paths (`/...` on Unix, or `C:\...` on Windows).
- Uses MIME detection (`mime-types`) and only allows `image/*`.
- Returns 404 for everything else.

This looks like a Vite-style `/@fs` bridge, but restricted to image previews (not arbitrary file IO).

### Protocol handler registration (`protocol.handle`)

Anchor:
- `codex_app_asar/.vite/build/main.js:525` (`function use(e){ F.protocol.handle(vp, async t => { ... }) }`)

The handler:
- Computes an on-disk path via `cse(request.url, webviewRoot)`.
- If allowed, serves it by `net.fetch(file://...)`.
- Otherwise returns `404 Not Found`.

## How The Handler Is Wired Into Window Creation

When the app becomes ready, it registers the handler for the packaged build:
- `use(Xj(wp))`

Anchor:
- `codex_app_asar/.vite/build/main.js:552` (`F.app.whenReady().then(async()=>{ ... use(Xj(wp)) ... })`)

The window loader uses the scheme:
- `BrowserWindow.loadURL(sse(initialRoute))`

Anchor:
- `codex_app_asar/.vite/build/main.js:552` (`await T.loadURL(sse(s))`)

`Xj(moduleDir)` resolves the renderer root directory:
- `join(moduleDir, "..", "..", "webview")`

Anchor:
- `codex_app_asar/.vite/build/main.js:525` (`function Xj(e){ return ae.join(e, \"..\", \"..\", \"webview\") }`)

## Quick Repro Commands

```bash
# Find the scheme implementation
rg -n 'const vp=\"app\"' codex_app_asar/.vite/build/main.js

# Confirm CSP expects a stable origin for 'self'
nl -ba codex_app_asar/webview/index.html | sed -n '1,20p'
```

