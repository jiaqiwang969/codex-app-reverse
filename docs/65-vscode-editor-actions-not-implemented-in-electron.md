# VSCode/Editor Actions: Present In UI, Unimplemented In Electron

This note captures a small but important architecture clue: the renderer UI bundle includes
several VSCode/editor-oriented actions, but the Electron desktop main-process message handler
explicitly does **not** implement them.

This suggests the UI codebase is shared (or partially shared) with a VSCode/extension host, where
these actions would be meaningful.

## Main Process: Explicit "Not Implemented In Electron" Cases

In the Electron main process message handler (`Sue.handleMessage`), the following renderer->main
`type` values fall through to a hard error:

`throw new Error(\`"${type}" is not implemented in Electron.\`)`

Message types in that group:
- `navigate-in-new-editor-tab`
- `open-vscode-command`
- `open-extension-settings`
- `open-keyboard-shortcuts`
- `open-config-toml`
- `show-settings`
- `install-wsl`

Anchor:
- `codex_app_asar/.vite/build/main.js:533` (the `switch(type)` inside `Sue.handleMessage`)

## Renderer Bundle: Which Of These Are Actually Referenced

Static references found in the renderer bundle:
- `open-vscode-command`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:224`
- `navigate-in-new-editor-tab`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:1618`
- `open-config-toml`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2298` (also occurs at `:2528` and `:2853`)
- `open-extension-settings`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2528`
- `open-keyboard-shortcuts`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2528`
- `show-settings`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2528`

Static reference *not* found in this renderer bundle:
- `install-wsl` (main recognizes it, renderer does not reference it)

## Why This Matters For `codex-cli` Coupling

`open-config-toml` is a direct hint about the `codex-cli` configuration surface:
- In a VSCode/extension environment, this likely opens the user’s `config.toml` (under `CODEX_HOME`)
  to change settings that affect `codex` / `codex app-server`.
- In this Electron DMG build, the action is not implemented at the desktop-shell layer, which
  implies configuration is expected to flow through the structured config RPC surfaces instead.

Related docs:
- `docs/08-storage-config.md` (where `CODEX_HOME` and config files live)
- `docs/40-config-write-merge-and-versioning.md` (`config/value/write` and persistence via `codex app-server`)
- `docs/14-electron-message-protocol.md` (desktop-internal message protocol)

