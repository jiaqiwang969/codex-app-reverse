# Webview / Renderer Bundle

Renderer root: `codex_app_asar/webview/`

## HTML Entrypoint + CSP
Source: `codex_app_asar/webview/index.html`
- Loads main JS bundle: `./assets/index-C4i7VkvA.js` (`codex_app_asar/webview/index.html:9`)
- Loads stylesheet: `./assets/index-BzHVyX0b.css` (`codex_app_asar/webview/index.html:10`)

The shipped CSP (Content Security Policy) includes:
- `default-src 'none'`
- `script-src 'self'`
- `connect-src 'self' https://ab.chatgpt.com`
(`codex_app_asar/webview/index.html:11`)

The explicit `connect-src` allowlist suggests the renderer is expected to talk to at least one
remote origin directly (feature flagging / experimentation).

## Feature Flags (Statsig)
The main renderer bundle contains an explicit Statsig API base:
- `https://ab.chatgpt.com/v1`
  (string appears in `codex_app_asar/webview/assets/index-C4i7VkvA.js:2853`)

## Notes
- Most UI logic is bundled into `assets/index-*.js` (minified/compiled).
- Additional `assets/*.js` files appear to include syntax highlighting grammars/themes and
  feature modules (many are language-specific).

