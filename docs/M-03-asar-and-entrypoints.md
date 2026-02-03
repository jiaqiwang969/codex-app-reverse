# M-03 app.asar Contents and Entrypoints - DDD Requirements Mirror

This document mirrors `docs/03-asar-and-entrypoints.md` while re-walking the same discovery path
against the app bundle artifacts (`Codex.app/Contents/Resources/app.asar` and its unpacked payload),
then translating the findings into DDD-style engineering language.

## Sources and traceability

Primary source notes:
- `docs/03-asar-and-entrypoints.md`

Primary artifacts (mounted DMG volume in this workspace):
- `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar`
- `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/`

Extracted copy used for static inspection:
- `codex_app_asar/`

Reproduction commands:
```bash
# Confirm asar + unpacked payload are shipped in the bundle
ls -la "/Volumes/Codex Installer 1/Codex.app/Contents/Resources" | head
ls -la "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked"
ls -la "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/node_modules"

# Inspect extracted asar contents (static analysis)
nl -ba codex_app_asar/package.json | sed -n "1,120p"
ls -la codex_app_asar/.vite/build
nl -ba codex_app_asar/webview/index.html | sed -n "1,80p"
ls -1 codex_app_asar/webview/assets | rg "^index-" || true

# Spot-check native addons are arm64 Mach-O bundles
file "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/node_modules/better-sqlite3/build/Release/better_sqlite3.node"
file "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/node_modules/node-pty/build/Release/pty.node"
```

## Bounded context and purpose

Bounded context: Electron Application Payload (asar + entrypoint manifest)

Purpose:
- Package the desktop runtime code and assets (main/preload/renderer/worker bundles) into an
  Electron-native distribution unit (`app.asar`).
- Provide a deterministic boot contract for the Electron launcher via `package.json` (the `main`
  entrypoint).
- Keep native binaries outside the asar (`app.asar.unpacked/`) to satisfy Electron/Node native
  loading constraints.

In DDD terms, this context is the "published implementation" of the Desktop Shell runtime. It is
an infrastructure packaging boundary that wires together multiple runtime roles (main process,
preload bridge, renderer UI, worker) using stable entrypoints and filesystem placement.

See:
- `docs/M-00-context-map.md` (context map, incremental)
- `docs/M-00-ubiquitous-language.md` (canonical terms)

## Observed facts (validated)

### Entrypoint manifest (`package.json`)

Source: `codex_app_asar/package.json`
- App name: `openai-codex-electron` (`codex_app_asar/package.json:2`)
- Version: `260202.0859` (`codex_app_asar/package.json:4`)
- Electron main entry: `.vite/build/main.js` (`codex_app_asar/package.json:6`)
- Sparkle feed URL: `https://persistent.oaistatic.com/codex-app-prod/appcast.xml`
  (`codex_app_asar/package.json:81`)

Requirements interpretation:
- The `main` field is a hard boot contract: the Electron launcher must load this module to start
  the desktop runtime.

### Primary runtime bundles (main/preload/worker)

Source: `codex_app_asar/.vite/build/`
- `main.js` - main process bundle
- `preload.js` - preload bridge bundle
- `worker.js` - background/worker bundle

Requirements interpretation:
- The runtime is explicitly split into role-specific bundles, which implies explicit boundaries:
  main process owns privileged OS integration; preload mediates renderer access; worker isolates
  heavy/background tasks from the main event loop.

### Renderer entrypoint (webview)

Source: `codex_app_asar/webview/index.html`
- Loads renderer bundle `./assets/index-C4i7VkvA.js` (`codex_app_asar/webview/index.html:9`)
- Loads renderer stylesheet `./assets/index-BzHVyX0b.css` (`codex_app_asar/webview/index.html:10`)
- Declares a restrictive CSP; allows network connections to `https://ab.chatgpt.com`
  (`codex_app_asar/webview/index.html:11`)

Requirements interpretation:
- The renderer is bootstrapped as a separate "client application" (webview) with an explicit
  security policy (CSP). Network egress for the renderer is constrained by that policy.

### Unpacked payload (native modules)

Source: `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/`
Observed unpacked modules include:
- `better-sqlite3` (native `.node` binding)
- `node-pty` (PTY native binding)
- `native/sparkle.node` (native binding)

Spot-check: both `better_sqlite3.node` and `pty.node` are arm64 Mach-O bundles (via `file(1)`).

Additional observation (Sparkle addon duplication):
- Two Sparkle addon binaries are shipped:
  - `Contents/Resources/native/sparkle.node`
  - `Contents/Resources/app.asar.unpacked/native/sparkle.node`
- The Electron main process loads Sparkle by attempting candidates in this order:
  - `${process.resourcesPath}/native/sparkle.node` (packaged -> `Contents/Resources/native/sparkle.node`)
  - `${process.resourcesPath}/../native/sparkle.node` (does not exist in this bundle)
  - `../native/sparkle-addon/build/Release/sparkle.node` (dev/alternate build path)
  Anchor: `codex_app_asar/.vite/build/main.js:527`
- The unpacked copy is byte-identical to the asar-extracted file:
  - `shasum -a 256 codex_app_asar/native/sparkle.node`
  - `shasum -a 256 Contents/Resources/app.asar.unpacked/native/sparkle.node`
- The two on-disk copies differ in raw SHA256, but `codesign -dv` reports the same `CDHash`,
  consistent with "same code, different CMS signature blob" (e.g., signing timestamp).

Requirements interpretation:
- Native binaries are distributed outside the asar to satisfy dynamic loader constraints and to
  support Electron Forge's "auto-unpack natives" packaging model (also reflected in the presence
  of `@electron-forge/plugin-auto-unpack-natives` in `package.json`).

## Responsibilities (engineering language)

This bounded context is responsible for:
- Declaring the runtime boot chain (launcher -> `package.json:main` -> main/preload/renderer/worker
  bundles).
- Providing a clear separation of execution roles (main/preload/renderer/worker) as a foundation
  for privilege separation and orchestration.
- Packaging native addons in a loader-compatible location (`app.asar.unpacked/`) and ensuring they
  match the target architecture.

## Ports and adapters (integration points)

Ports (consumed by this context):
- Electron runtime loader for `app.asar` and the `main` entrypoint contract.
- Node native addon loader for `.node` binaries (requires real filesystem paths).
- Webview/renderer runtime that executes `webview/index.html` and its assets.

Adapters (concrete placements/implementations):
- `codex_app_asar/.vite/build/main.js` as the main-process adapter to OS/Electron APIs.
- `codex_app_asar/.vite/build/preload.js` as the IPC/security adapter between renderer and main.
- `codex_app_asar/webview/assets/index-*.js` as the renderer application implementation.
- `app.asar.unpacked/node_modules/*/*.node` as native adapters to sqlite/pty/etc.

## Commands, events, and policies (boot-time)

Commands (system-driven):
- LaunchDesktopApp: macOS executes the Electron launcher, which then loads `package.json:main`.

Events (runtime observable, high level):
- MainProcessStarted
- RendererLoaded
- PreloadInitialized
- WorkerStarted (when invoked by main)

Policies:
- The asar + unpacked layout is a packaging policy enabling reproducible boot and native loading.
- The renderer's CSP is a security policy that constrains script/style/network surfaces.

## Invariants and constraints

- `app.asar` must be present under `Contents/Resources/`.
- `package.json` must define a resolvable `main` entrypoint.
- Native addons required by the runtime must be placed under `app.asar.unpacked/` and be loadable
  on the target architecture (arm64 here).

## Open questions

- None for this layer.
