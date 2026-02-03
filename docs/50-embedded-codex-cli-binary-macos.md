# Embedded `codex` CLI Binary (macOS) - Dynamic Links & Capabilities

This note documents the **embedded `codex` CLI** shipped inside `Codex.dmg` from a macOS binary
surface perspective (Mach-O metadata, dynamic library links, code signing, and observable platform
capabilities). It then maps those observations to the open-source `codex/` sources in this
workspace.

Non-goals: decompilation, patching, bypassing licensing/auth, or bypassing integrity checks.

## Where the binary lives

- Embedded in app bundle (mounted DMG):
  - `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/codex`
- Workspace copy (byte-identical to embedded binary in this repo):
  - `codex/codex`

See also: `docs/07-cli-app-server.md`

## File type & architecture

- `codex/codex` is a Mach-O arm64 executable:
  - Repro: `file codex/codex`

## Code signing & entitlements (capability envelope)

The embedded CLI is signed with the same Developer ID as the app bundle (OpenAI), and it carries a
set of entitlements typical of Electron apps (not sandboxed, network enabled, JIT enabled, etc).

Repro:
```bash
codesign -dv --verbose=4 codex/codex
codesign -d --entitlements :- codex/codex
```

Observed entitlements (selected; full output is plist):
- `com.apple.security.app-sandbox = false`
- `com.apple.security.network.client = true`
- `com.apple.security.files.user-selected.read-write = true`
- `com.apple.security.device.audio-input = true`
- `com.apple.security.cs.allow-jit = true`
- `com.apple.security.cs.allow-unsigned-executable-memory = true`
- `com.apple.security.cs.disable-library-validation = true`
- `com.apple.security.cs.allow-dyld-environment-variables = true`

## Dynamic library links (otool)

`otool -L` shows the CLI links to several macOS frameworks consistent with:
- **Keychain** (Security.framework),
- **System proxy settings** (SystemConfiguration.framework),
- **Clipboard / image clipboard** (AppKit/CoreGraphics).

Repro:
```bash
otool -L codex/codex
```

Observed linked frameworks (subset):
- `/System/Library/Frameworks/AppKit.framework/...`
- `/System/Library/Frameworks/Security.framework/...`
- `/System/Library/Frameworks/SystemConfiguration.framework/...`
- `/System/Library/Frameworks/Foundation.framework/...`
- `/System/Library/Frameworks/CoreFoundation.framework/...`
- `/System/Library/Frameworks/CoreGraphics.framework/...`

## Confirmed imported symbols (nm)

To avoid guessing based only on `otool -L`, you can confirm which APIs are imported by the binary:

### System proxy APIs (SystemConfiguration)

The binary imports proxy-resolution symbols such as:
- `_SCDynamicStoreCopyProxies`
- `_kSCPropNetProxiesHTTPProxy`, `_kSCPropNetProxiesHTTPSProxy`, etc.

Repro:
```bash
nm -m codex/codex | rg 'SCDynamicStoreCopyProxies|kSCPropNetProxies' | head
```

Interpretation:
- Outbound HTTP clients in `codex` can discover and respect **macOS system proxy settings** (not
  only `HTTP_PROXY`/`HTTPS_PROXY` env vars).

### Keychain APIs (Security)

The binary imports Keychain functions such as:
- `_SecKeychainFindGenericPassword`
- `_SecKeychainAddGenericPassword`
- `_SecKeychainItemModifyAttributesAndData`
- `_SecKeychainItemDelete`

Repro:
```bash
nm -m codex/codex | rg 'SecKeychain(Find|Add|Item)' | head
```

Interpretation:
- The CLI can persist credentials securely using the **macOS Keychain**, consistent with the
  `keyring` dependency in the open-source repo.

### Clipboard APIs (AppKit)

The binary imports AppKit clipboard identifiers such as:
- `_NSPasteboardTypeTIFF`
- `_NSPasteboardURLReadingFileURLsOnlyKey`

Repro:
```bash
nm -m codex/codex | rg 'NSPasteboard' | head
```

Interpretation:
- The CLI/TUI can read from the **system clipboard** (including images), consistent with use of the
  `arboard` crate in the open-source repo.

## Mapping to open-source `codex/` sources

These binary-level capabilities correspond to concrete crates/files under `codex/codex-rs/`:

- Keychain storage:
  - `codex/codex-rs/keyring-store/Cargo.toml:1` (uses `keyring` with `apple-native` on macOS)

- Clipboard integration (TUI):
  - `codex/codex-rs/tui/src/clipboard_paste.rs:54` (uses `arboard::Clipboard`)

Additional notes:
- Proxy configuration also exists at the config/env layer in open-source code (e.g., proxy env var
  parsing in the `codex-network-proxy` binary). The imported SystemConfiguration symbols above are
  specifically about **reading macOS system proxy settings**.

