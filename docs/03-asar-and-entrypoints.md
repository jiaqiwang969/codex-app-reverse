# app.asar Contents + Entrypoints

The Electron app logic is packaged as an asar archive:
- `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar`

This repo keeps an extracted copy for analysis:
- `codex_app_asar/` (extracted via `npx @electron/asar extract ...`)

## Package Metadata
Source: `codex_app_asar/package.json`
- App name: `openai-codex-electron` (`codex_app_asar/package.json:2`)
- Version: `260202.0859` (`codex_app_asar/package.json:4`)
- Electron main entry: `.vite/build/main.js` (`codex_app_asar/package.json:6`)
- Sparkle feed URL: `https://persistent.oaistatic.com/codex-app-prod/appcast.xml` (`codex_app_asar/package.json:81`)

## Primary JS Bundles
Source: `codex_app_asar/.vite/build/`
- `main.js` - Electron main process bundle (window lifecycle, app-server spawn, file IO helpers, etc)
- `preload.js` - preload bridge exposing a restricted API to the renderer
- `worker.js` - Node worker bundle (heavy/background tasks; also contains shared libs)

## Renderer Assets
Source: `codex_app_asar/webview/`
- `index.html` - entry HTML with CSP and the main renderer JS bundle reference
- `assets/index-*.js` - primary renderer bundle (React + app UI + markdown rendering, etc)
- many `assets/*.js` - syntax highlighting grammars/themes, feature modules, etc

## Unpacked Payload (Native Modules)
Not all binaries live in the asar. Native modules are stored under:
- `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/`

Observed unpacked modules include (non-exhaustive):
- `better-sqlite3` (native `.node` binding)
- `node-pty` (PTY native binding)
- `native/sparkle.node` (Sparkle binding)

