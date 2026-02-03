# M-11 Native Components (Frameworks + .node Addons) - DDD Requirements Mirror

This document mirrors `docs/11-native-components.md` by re-walking the app bundle payload and
describing the native components as DDD "infrastructure adapters" that enable platform-specific
capabilities (updates, sqlite persistence, PTY-backed terminal sessions, macOS visual effects).

## Sources and traceability

Primary source notes:
- `docs/11-native-components.md`

Bundled macOS frameworks (mounted DMG volume in this workspace):
- `/Volumes/Codex Installer 1/Codex.app/Contents/Frameworks/`

Native addons shipped outside asar (mounted DMG volume in this workspace):
- `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/`

Native addon usage (Desktop Shell bundle):
- SQLite binding load guard: `codex_app_asar/.vite/build/main.js:37` (`require("better-sqlite3")`)
- PTY spawn: `codex_app_asar/.vite/build/main.js:533` (`import("node-pty")`)
- "Liquid glass" integration: `codex_app_asar/.vite/build/main.js:486`
  (`import("electron-liquid-glass")`)

Native addon location and fallback behavior (third-party module code shipped in asar):
- `codex_app_asar/node_modules/electron-liquid-glass/js/index.ts:34` (tries to load addon; errors
  disable feature; macOS-only checks)

Reproduction commands (selected):
```bash
# Framework inventory (app bundle)
ls -la "/Volumes/Codex Installer 1/Codex.app/Contents/Frameworks"

# Enumerate native Node addons shipped outside asar
find "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked" \
  -name "*.node" -type f | sort

# Confirm architectures (arm64 vs x86_64)
file \
  "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/native/sparkle.node" \
  "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/node_modules/better-sqlite3/build/Release/better_sqlite3.node" \
  "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/node_modules/node-pty/bin/darwin-arm64-143/node-pty.node" \
  "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/node_modules/electron-liquid-glass/prebuilds/darwin-arm64/node.napi.armv8.node" \
  "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/node_modules/electron-liquid-glass/prebuilds/darwin-x64/node.napi.node"

# Evidence that better-sqlite3 is loaded only in the Electron app
rg -n 'require\\(\"better-sqlite3\"\\)' codex_app_asar/.vite/build/main.js

# Evidence that PTY and liquid-glass are dynamic-imported by the Desktop Shell
rg -n 'import\\(\"node-pty\"\\)' codex_app_asar/.vite/build/main.js
rg -n 'import\\(\"electron-liquid-glass\"\\)' codex_app_asar/.vite/build/main.js
```

## Bounded context and purpose

Bounded context: Native Runtime Integrations (Support)

Purpose:
- Provide the platform-specific capabilities the Desktop Shell depends on, where JavaScript-only
  implementations are insufficient or impractical:
  - macOS auto-update integration (Sparkle),
  - local sqlite access from Electron runtime (better-sqlite3),
  - PTY-backed integrated terminal sessions (node-pty),
  - macOS UI effects (electron-liquid-glass).

DDD framing:
- This is a support/infrastructure context, not a business domain context. It is best modeled as
  "ports" (capabilities the app needs) and "adapters" (native frameworks and addons that satisfy
  those ports).

## Observed native inventory (validated)

### macOS frameworks and helper apps (bundled)

Located under:
- `/Volumes/Codex Installer 1/Codex.app/Contents/Frameworks/`

Observed frameworks:
- `Electron Framework.framework`
- `Sparkle.framework`
- `Squirrel.framework`
- `Mantle.framework`
- `ReactiveObjC.framework`

Observed Electron helper apps:
- `Codex Helper.app`
- `Codex Helper (GPU).app`
- `Codex Helper (Plugin).app`
- `Codex Helper (Renderer).app`

### Native Node addons (.node) shipped outside asar

Located under:
- `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar.unpacked/`

Observed addon binaries:
- Sparkle binding:
  - `.../native/sparkle.node`
- SQLite binding:
  - `.../node_modules/better-sqlite3/build/Release/better_sqlite3.node`
- PTY bindings:
  - `.../node_modules/node-pty/bin/darwin-arm64-143/node-pty.node`
  - `.../node_modules/node-pty/build/Release/pty.node`
- macOS UI effect:
  - `.../node_modules/electron-liquid-glass/prebuilds/darwin-arm64/node.napi.armv8.node`
  - `.../node_modules/electron-liquid-glass/prebuilds/darwin-x64/node.napi.node`

Additional Sparkle binary location (outside `app.asar.unpacked`):
- `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/native/sparkle.node`

### Runtime usage notes (Sparkle vs Squirrel)

Sparkle update integration (macOS):
- The main process loads Sparkle via a native Node addon, trying
  `${process.resourcesPath}/native/sparkle.node` first (packaged ->
  `Contents/Resources/native/sparkle.node`).
  Anchor: `codex_app_asar/.vite/build/main.js:527`
- The `app.asar.unpacked/native/sparkle.node` copy matches the extracted asar copy
  (`codex_app_asar/native/sparkle.node`) and appears to be produced by auto-unpack-natives; the two
  on-disk copies can differ in raw SHA256 due to signature blob differences while still reporting
  the same `CDHash` under `codesign -dv`.

Squirrel update integration (Windows-only code path):
- The desktop bundle includes `electron-squirrel-startup`, but its behavior is gated to
  `process.platform === "win32"` and handles `--squirrel-*` startup flags by spawning `Update.exe`.
  On macOS this returns `false` and the app continues normal startup.
  Anchor: `codex_app_asar/.vite/build/main.js:9` (`electron-squirrel-startup`)

## Ports and adapters (integration architecture)

Ports (capabilities the Desktop Shell requires):
- AutoUpdatePort (macOS): check/download/apply updates.
- LocalSqlitePort: open and query a sqlite DB from the Electron runtime.
- PtyPort: spawn, resize, and stream PTY output for an integrated terminal.
- WindowEffectsPort (macOS): apply glass/vibrancy-like effects around native windows.

Adapters (native implementations shipped in the bundle):
- Sparkle adapter:
  - Framework: `Sparkle.framework` (plus dependencies such as `Mantle.framework`,
    `ReactiveObjC.framework`).
  - Native addon: `sparkle.node` (at least one copy under `Resources/`).
  - Cross-reference: update wiring is documented in `docs/M-09-updates-telemetry.md`.
- SQLite adapter:
  - Native addon: `better_sqlite3.node`
  - Load policy: Desktop Shell throws if the module is missing (Electron-only bundling guard)
    `codex_app_asar/.vite/build/main.js:37`.
  - Cross-reference: storage layout is documented in `docs/M-08-storage-config.md`.
- Terminal adapter:
  - Native addon(s): node-pty `.node` binaries under `app.asar.unpacked/node_modules/node-pty/`
  - Usage evidence: Desktop Shell dynamically imports `node-pty` and spawns PTYs
    `codex_app_asar/.vite/build/main.js:533`.
  - Cross-reference: terminal subsystem details are covered in `docs/12-terminal-subsystem.md`
    (mirror pending as `M-12`).
- Liquid glass adapter (optional capability):
  - Native addon: `electron-liquid-glass` prebuilds for both arm64 and x86_64.
  - Usage evidence: Desktop Shell dynamically imports `electron-liquid-glass`
    `codex_app_asar/.vite/build/main.js:486`.
  - Degradation policy: module code is macOS-gated and disables the feature on addon load failure
    `codex_app_asar/node_modules/electron-liquid-glass/js/index.ts:34`.

## Invariants and constraints

Packaging invariants:
- Native Node addons are not loaded from inside `app.asar`; they are shipped in
  `Resources/app.asar.unpacked/**` (and in at least one case also `Resources/native/**`).
- The bundle ships architecture-specific binaries:
  - Most addons are arm64 bundles.
  - `electron-liquid-glass` ships both arm64 and x86_64 binaries.

Runtime constraints (observed in code):
- SQLite support is treated as an Electron-app-only capability (guarded require)
  `codex_app_asar/.vite/build/main.js:37`.
- PTY and visual-effects integrations are loaded at runtime via dynamic import, enabling optional
  loading patterns and potentially reducing startup cost:
  - `codex_app_asar/.vite/build/main.js:533` (node-pty)
  - `codex_app_asar/.vite/build/main.js:486` (electron-liquid-glass)

## Open questions

- None for this layer.
