# Electron Launcher + Helper Apps (macOS)

This note documents the macOS executables inside `Codex.app` that implement the Electron process
model:
- the **launcher** executable (`Contents/MacOS/Codex`) and
- the **helper app** executables (`Contents/Frameworks/Codex Helper*.app/...`).

Goal: keep binary-level facts (arch, signing, entitlements, dynamic links) reproducible, and tie
them back to the JS entrypoints inside `app.asar` and the `codex app-server` backend spawn.

Non-goals: decompilation, patching, or bypassing codesign/integrity.

## Launcher executable

Path:
- `/Volumes/Codex Installer 1/Codex.app/Contents/MacOS/Codex`

Observed:
- Mach-O arm64 executable
  - Repro: `file ".../Contents/MacOS/Codex"`
- Signed + notarized (Developer ID: OpenAI)
  - Repro: `codesign -dv --verbose=4 ".../Contents/MacOS/Codex"`
- Entitlements (selected; typical Electron capability envelope):
  - `com.apple.security.app-sandbox = false`
  - `com.apple.security.network.client = true`
  - `com.apple.security.files.user-selected.read-write = true`
  - `com.apple.security.device.audio-input = true`
  - `com.apple.security.cs.allow-jit = true`
  - `com.apple.security.cs.allow-unsigned-executable-memory = true`
  - `com.apple.security.cs.disable-library-validation = true`
  - `com.apple.security.cs.allow-dyld-environment-variables = true`
  - Repro: `codesign -d --entitlements :- ".../Contents/MacOS/Codex"`

Dynamic link:
- links to Electron via:
  - `@rpath/Electron Framework.framework/Electron Framework`
  - Repro: `otool -L ".../Contents/MacOS/Codex"`

## Electron helper apps

Paths (examples under `Contents/Frameworks/`):
- `Codex Helper.app`
- `Codex Helper (Renderer).app`
- `Codex Helper (GPU).app`
- `Codex Helper (Plugin).app`

Observed:
- each helper executable is Mach-O arm64
- each helper app is signed by OpenAI (Developer ID), identifier `com.openai.codex.helper`
- entitlements match the launcher’s capability envelope (same key set as above)

Repro (inventory + codesign):
```bash
for app in "/Volumes/Codex Installer 1/Codex.app/Contents/Frameworks"/Codex\\ Helper*.app; do
  echo "== $app"
  base="$(basename "$app" .app)"
  exe="$app/Contents/MacOS/$base"
  file "$exe"
  codesign -dv --verbose=2 "$app" 2>&1 | egrep "Identifier=|TeamIdentifier=|Authority=|Runtime Version|Timestamp|Notarization" || true
done
```

## Tie-back to JS entrypoints and `codex` backend

At runtime, the launcher hosts the Electron main process which loads:
- JS entrypoint: `codex_app_asar/.vite/build/main.js` (from `app.asar`)
  - see `docs/03-asar-and-entrypoints.md`

The Electron main process then spawns the embedded `codex` CLI as a backend:
- `codex app-server --analytics-default-enabled`
  - see `docs/15-codex-cli-bridge.md` and `docs/32-codex-cli-executable-resolution.md`

## Reproduction commands (mount required)

```bash
hdiutil attach -nobrowse -readonly Codex.dmg

file "/Volumes/Codex Installer 1/Codex.app/Contents/MacOS/Codex"
codesign -dv --verbose=4 "/Volumes/Codex Installer 1/Codex.app/Contents/MacOS/Codex"
codesign -d --entitlements :- "/Volumes/Codex Installer 1/Codex.app/Contents/MacOS/Codex"
otool -L "/Volumes/Codex Installer 1/Codex.app/Contents/MacOS/Codex"

hdiutil detach "/Volumes/Codex Installer 1"
```

