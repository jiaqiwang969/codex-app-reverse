# M-02 App Bundle (Codex.app) - DDD Requirements Mirror

This document mirrors `docs/02-app-bundle.md` while re-walking the same discovery path against the
mounted `Codex.dmg` contents, then translating the results into DDD-style engineering language.

## Sources and traceability

Primary source notes:
- `docs/02-app-bundle.md`

Key artifact (mounted DMG volume in this workspace):
- `/Volumes/Codex Installer 1/Codex.app`

Reproduction commands:
```bash
# Bundle metadata
nl -ba "/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist" | sed -n "1,120p"
plutil -extract ElectronAsarIntegrity xml1 -o - "/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist"

# Trust signals
codesign -dv --verbose=4 "/Volumes/Codex Installer 1/Codex.app"
codesign -d --entitlements :- "/Volumes/Codex Installer 1/Codex.app"
codesign --verify --deep --strict --verbose=2 "/Volumes/Codex Installer 1/Codex.app"

# Deployment unit layout
ls -la "/Volumes/Codex Installer 1/Codex.app/Contents"
ls -la "/Volumes/Codex Installer 1/Codex.app/Contents/Resources" | head
file "/Volumes/Codex Installer 1/Codex.app/Contents/MacOS/Codex" \
     "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/codex"

# Full-file digest (not what ElectronAsarIntegrity uses)
shasum -a 256 "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar"

# ElectronAsarIntegrity is a SHA256 of the asar header JSON (not the whole file).
python - <<'PY'
import hashlib, struct
path = "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar"
with open(path, "rb") as f:
  a, b, c, header_len = struct.unpack("<IIII", f.read(16))
  header = f.read(header_len)  # header JSON starts at offset 16
print("ints", a, b, c, header_len)
print("sha256(header)", hashlib.sha256(header).hexdigest())
PY
```

## Bounded context and purpose

Bounded context: Desktop Application Deployment Unit (macOS .app bundle)

Purpose:
- Define the macOS-native deployment container executed by the OS (an `.app` bundle).
- Declare OS-facing metadata (identity, versioning, URL schemes) and security posture (signing,
  notarization, entitlements).
- Package the runtime payload (Electron launcher, `app.asar`, embedded `codex` CLI, native
  frameworks/addons) that later layers will execute.

In DDD terms, this context provides the *deployment boundary* and *platform contract* for the
runtime system. It is primarily "infrastructure" and "delivery" oriented rather than business
domain modeling.

See:
- `docs/M-00-context-map.md` (context map, incremental)
- `docs/M-00-ubiquitous-language.md` (canonical terms)

## Observed facts (validated)

### Bundle identity and versioning (Info.plist)

Source: `/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist`
- `CFBundleIdentifier`: `com.openai.codex` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:12`)
- `CFBundleShortVersionString`: `260202.0859` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:20`)
- `CFBundleVersion` (build): `517` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:22`)
- URL scheme: `codex://` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:84`)
- Minimum supported macOS: `LSMinimumSystemVersion = 12.0` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:51`)
- App Transport Security: `NSAppTransportSecurity.NSAllowsArbitraryLoads = true`
  (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:55`)
- Privacy prompts (platform permission ports):
  - `NSMicrophoneUsageDescription` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:64`)
  - `NSCameraUsageDescription` (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:58`)

DDD interpretation:
- These fields form a stable "identity + version" contract between the deployment unit and the
  macOS platform (Launch Services, updates, deep links).
  Additional platform contracts:
  - Minimum OS version gates installation/execution compatibility.
  - ATS configuration and privacy prompt strings shape the allowable network surface and
    user-consent boundaries for microphone/camera features.

### Trust signals (codesign + notarization)

Source: `codesign -dv --verbose=4 "/Volumes/Codex Installer 1/Codex.app"`
- Authority: `Developer ID Application: OpenAI, L.L.C. (2DC432GLL2)`
- Hardened runtime: enabled (`flags=... (runtime)`)
- Notarization ticket: stapled

Source: `codesign --verify --deep --strict --verbose=2 "/Volumes/Codex Installer 1/Codex.app"`
- The bundle verifies as "valid on disk" and satisfies its designated requirement.

DDD interpretation:
- Code signing and notarization are *platform-level policies* that gate execution (a trust
  boundary). They constrain how the rest of the system can be modified/distributed.

### Entitlements (capability envelope)

Source: `codesign -d --entitlements :- "/Volumes/Codex Installer 1/Codex.app"`
Selected entitlements observed:
- App sandbox disabled: `com.apple.security.app-sandbox = false`
- Network client enabled: `com.apple.security.network.client = true`
- Audio input enabled: `com.apple.security.device.audio-input = true`
- User-selected file read/write enabled: `com.apple.security.files.user-selected.read-write = true`
- Electron/Node typical capabilities: allow JIT, allow unsigned executable memory, disable library
  validation, allow DYLD environment variables

DDD interpretation:
- Entitlements define the deployment unit's *capability boundary* and, indirectly, which adapters
  are feasible at runtime (network calls, filesystem operations, native addon loading).

### Electron payload placement (bundle layout)

Key bundle paths under `/Volumes/Codex Installer 1/Codex.app/Contents/`:
- `MacOS/Codex` - Electron launcher executable (arm64)
- `Resources/app.asar` - packaged JS/HTML/CSS (main + preload + renderer assets)
- `Resources/app.asar.unpacked/` - unpacked native Node modules/binaries
- `Resources/codex` - embedded `codex` CLI binary (arm64)
- `Resources/native/sparkle.node` - Sparkle native binding
- `Frameworks/` - Electron Framework + helper apps + Sparkle/Squirrel frameworks

Source: filesystem listing + `file(1)` on the two executables.

DDD interpretation:
- This layout is the concrete "delivery packaging" that later bounded contexts depend on:
  the Desktop Shell must load `app.asar`, and the app-server adapter must execute `Resources/codex`.

### Asar integrity manifest (Info.plist)

Source: `ElectronAsarIntegrity` in `Info.plist`:
- Algorithm: `SHA256`
- Declared hash (for `Resources/app.asar`): `efb7be14d67d4ef0d9a39627b08f26c087eeae30e5e62ffdea1f813059fdcf62`
  (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:40`)

Observed in this workspace:
- The full-file SHA256 (`shasum -a 256 Resources/app.asar`) is:
  `86ce42b0a7fc64ffeec308070791b00e1c54b64900963bd00ac0a674a12a95d5` (expected to differ).
- The asar header JSON digest (starts at offset 16; length is the 4th u32 in the asar prelude) is:
  `efb7be14d67d4ef0d9a39627b08f26c087eeae30e5e62ffdea1f813059fdcf62` (matches `ElectronAsarIntegrity`).

## Responsibilities (engineering language)

This bounded context is responsible for:
- Providing a macOS-executable deployment unit with stable identity and versioning.
- Enforcing (and making observable) platform trust requirements (signature, hardened runtime,
  notarization).
- Declaring runtime capability constraints via entitlements.
- Packaging the runtime payload (Electron launcher + resources + embedded CLI + frameworks).

## Ports and adapters (integration points)

Primary ports to the macOS platform:
- Launch Services: consumes `Info.plist` (identity, versioning, URL schemes).
- Gatekeeper / Code Signing: verifies signature and notarization status.
- Filesystem: app bundle installed/copied to `/Applications`.
- Deep-linking: `codex://` URL scheme as an OS-to-app invocation port.
- Update framework: Sparkle/Squirrel frameworks and Sparkle public key configuration.

Adapters (typical tooling used for verification/reproduction):
- `codesign` for signature/entitlements verification.
- `plutil` for structured plist extraction.
- `file` for executable architecture inspection.

## Policies, commands, and events (deployment-time)

Policies:
- "Signed and notarized" is a hard platform policy for distribution (execution gating).
- Entitlements constrain allowed interactions at runtime (capability envelope).
- Asar integrity manifest (if enforced by runtime) is an additional defense-in-depth policy for
  JS payload integrity.

Deployment-time commands/events (OS/user observable):
- AppBundleInstalled: the `.app` bundle is copied into `/Applications`.
- AppLaunched: macOS executes `Contents/MacOS/Codex` subject to trust policies.
- DeepLinkInvoked: OS routes `codex://...` URLs to this bundle.

## Invariants and constraints

- The bundle identifier and version fields define the stable identity/version contract.
- Signature + notarization should validate (`codesign --verify --deep --strict`).
- The bundle must contain the expected payload structure under `Contents/` (launcher, resources,
  frameworks, embedded CLI).

## Open questions

- None for this layer.
