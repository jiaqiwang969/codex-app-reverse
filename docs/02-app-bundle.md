# App Bundle (Codex.app)

This DMG ships a standard drag-install macOS `.app` bundle at:
- `/Volumes/Codex Installer 1/Codex.app`

## Bundle Metadata
Source: `/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist`
- `CFBundleIdentifier`: `com.openai.codex` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:12`)
- `CFBundleShortVersionString`: `260202.0859` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:20`)
- `CFBundleVersion` (build): `517` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:22`)
- URL scheme: `codex://` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:84`)
- Minimum macOS: `LSMinimumSystemVersion = 12.0` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:51`)
- ATS: `NSAppTransportSecurity.NSAllowsArbitraryLoads = true` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:55`)
- Privacy prompts:
  - `NSMicrophoneUsageDescription` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:64`)
  - `NSCameraUsageDescription` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:58`)
- Sparkle public key: `SUPublicEDKey` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:76`)
- Asar integrity hash: `ElectronAsarIntegrity` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:33`)
  - Note: this is a SHA256 of the asar header JSON (starts at offset 16; length stored in the asar prelude), not a raw SHA256 of the whole `app.asar` file.

## Code Signing / Notarization
Source: `codesign -dv --verbose=4 '/Volumes/Codex Installer 1/Codex.app'`
- Authority: `Developer ID Application: OpenAI, L.L.C. (2DC432GLL2)`
- Hardened runtime enabled
- Notarization ticket: stapled

Entitlements (selected): `/Volumes/Codex Installer 1/Codex.app` (via `codesign -d --entitlements :- ...`)
- App sandbox: disabled (`com.apple.security.app-sandbox = false`)
- Network client: enabled
- Audio input: enabled
- User-selected file read/write: enabled
- JIT / unsigned executable memory / disable library validation: enabled (typical for Electron)

## Key Bundle Paths
`/Volumes/Codex Installer 1/Codex.app/Contents/`
- `MacOS/Codex` - Electron "launcher" executable
- `Resources/app.asar` - packaged JS/HTML/CSS (Electron main + renderer + assets)
- `Resources/app.asar.unpacked/` - native Node modules and binaries not stored inside asar
- `Resources/codex` - embedded `codex-cli` binary (arm64 Mach-O)
- `Resources/native/sparkle.node` - Sparkle native binding
- `Frameworks/` - Electron Framework + helper apps + Sparkle/Squirrel frameworks
