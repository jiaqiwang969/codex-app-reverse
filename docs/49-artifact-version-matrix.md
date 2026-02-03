# Artifact Version Matrix (DMG / App / asar / CLI)

This document records the key version identifiers and integrity-relevant hashes for the artifacts
in this workspace, to keep the reverse-architecture notes reproducible.

## Workspace artifacts

- `Codex.dmg`
  - SHA256 (full file): `665656a6da3d2c537a42d2c75413e899772bba76ada5628f8d427e96f7a9b7b8`
  - Repro: `shasum -a 256 Codex.dmg`

- `Codex.app` (from the mounted DMG)
  - Bundle id: `com.openai.codex`
  - Version (`CFBundleShortVersionString`): `260202.0859`
  - Build (`CFBundleVersion`): `517`
  - Repro: `plutil -extract CFBundleIdentifier raw -o - Info.plist` (see full command below)

- `app.asar` (Electron payload)
  - Path: `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar`
  - Full-file SHA256: `86ce42b0a7fc64ffeec308070791b00e1c54b64900963bd00ac0a674a12a95d5`
  - Asar header SHA256 (this is what `ElectronAsarIntegrity` stores):  
    `efb7be14d67d4ef0d9a39627b08f26c087eeae30e5e62ffdea1f813059fdcf62`

- Embedded `codex` (codex-cli)
  - Path (inside app bundle): `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/codex`
  - Convenience copy: `codex/codex`
  - `--version`: `codex-cli 0.94.0-alpha.10`
  - SHA256 (workspace copy): `a229a83c212db64114e0fceb008357d699323aad46f675e7e654d0711428ef3e`
  - Open-source tag in `codex/`: `rust-v0.94.0-alpha.10` (commit `08e9c5cfcb986cf95874b7e5552a808960cc854e`)

- Electron runtime (framework)
  - `Electron Framework.framework` bundle version: `40.0.0`
  - Repro: `plutil -p .../Electron Framework.framework/Resources/Info.plist`

## Reproduction commands

Run from repo root:

```bash
# DMG hash
shasum -a 256 Codex.dmg

# Mount DMG (mount point name varies)
hdiutil attach -nobrowse -readonly Codex.dmg

# App bundle identity
plutil -extract CFBundleIdentifier raw -o - "/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist"
plutil -extract CFBundleShortVersionString raw -o - "/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist"
plutil -extract CFBundleVersion raw -o - "/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist"

# app.asar digests
shasum -a 256 "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar"
python - <<'PY'
import hashlib, struct
path="/Volumes/Codex Installer 1/Codex.app/Contents/Resources/app.asar"
with open(path,"rb") as f:
  _,_,_,header_len = struct.unpack("<IIII", f.read(16))
  header = f.read(header_len)
print(hashlib.sha256(header).hexdigest())
PY

# embedded CLI (workspace copy)
./codex/codex --version
shasum -a 256 codex/codex

# open-source tag mapping
git -C codex tag | rg '^rust-v0\\.94\\.0-alpha\\.10$'
git -C codex rev-list -n 1 rust-v0.94.0-alpha.10

# electron framework version
plutil -extract CFBundleVersion raw -o - \\
  \"/Volumes/Codex Installer 1/Codex.app/Contents/Frameworks/Electron Framework.framework/Resources/Info.plist\"

# Detach when done
hdiutil detach \"/Volumes/Codex Installer 1\"
```

