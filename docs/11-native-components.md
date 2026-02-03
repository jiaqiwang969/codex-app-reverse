# Native Components (Frameworks + .node Addons)

Codex.app is primarily an Electron app, but it ships native components for updates, sqlite, PTY,
and macOS UI effects.

## macOS Frameworks (Bundled)
Located under `/Volumes/Codex Installer 1/Codex.app/Contents/Frameworks/`:
- `Electron Framework.framework`
- `Sparkle.framework` (auto-updates on macOS)
- `Squirrel.framework` (bundled, but the desktop JS uses `electron-squirrel-startup` only when `process.platform === "win32"`; macOS update path uses Sparkle)
- helper apps: `Codex Helper*.app`

## Native Node Addons (`.node`)
Native addons are stored outside the asar in:
- `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/`

Observed `.node` binaries:
- Sparkle binding:
  - `.../Resources/native/sparkle.node` (primary load candidate; `codex_app_asar/.vite/build/main.js:527`)
  - `.../app.asar.unpacked/native/sparkle.node` (auto-unpacked copy of `app.asar/native/sparkle.node`)
- SQLite binding:
  - `.../app.asar.unpacked/node_modules/better-sqlite3/build/Release/better_sqlite3.node`
- PTY binding:
  - `.../app.asar.unpacked/node_modules/node-pty/bin/darwin-arm64-143/node-pty.node`
  - `.../app.asar.unpacked/node_modules/node-pty/build/Release/pty.node`
- "Liquid Glass" effect:
  - `.../app.asar.unpacked/node_modules/electron-liquid-glass/prebuilds/darwin-arm64/node.napi.armv8.node`
  - (also includes a darwin-x64 build)

## Why This Matters
- Updates (Sparkle) are not purely JS: the UI talks to a native binding.
- Local persistence uses `better-sqlite3` (native), so DB access is in-process within the Electron
  main/worker runtime (not inside the `codex` CLI).
- The app provides an integrated terminal experience and spawns a PTY (`node-pty`), consistent with
  an IDE-like UI.
