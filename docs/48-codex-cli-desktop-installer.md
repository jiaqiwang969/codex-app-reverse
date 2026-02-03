# Codex CLI <-> Codex Desktop DMG Installer (macOS)

This repo contains *both*:
- a `Codex.dmg` desktop installer (Electron app), and
- a `codex` CLI (embedded inside the app bundle, plus open-source sources under `codex/`).

This note records the *bidirectional* relationship between the two artifacts:
1) **Desktop embeds CLI**: `Codex.app` ships an embedded `codex` binary and spawns it in
   `app-server` mode as its local backend.
2) **CLI can install/launch Desktop (in newer source)**: the open-source CLI includes a macOS-only
   `codex app` subcommand that downloads `Codex.dmg`, mounts it, installs `Codex.app`, and opens a
   workspace in the desktop app.

Non-goals: licensing/auth bypass, patching, or binary tampering.

## Desktop -> CLI (embedded backend)

Embedded CLI location (inside DMG-mounted app bundle):
- `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/codex`

Desktop spawn behavior (main process):
- resolves bundled vs custom CLI path (`CODEX_CLI_PATH` / `CUSTOM_CLI_PATH`) then spawns:
  `codex app-server --analytics-default-enabled`
  - Anchor: `codex_app_asar/.vite/build/main.js:530`
- see also:
  - `docs/07-cli-app-server.md`
  - `docs/32-codex-cli-executable-resolution.md`

## CLI -> Desktop (open-source `codex app` installer flow)

### Source of truth (open-source code in this workspace)

The macOS-only `App` subcommand is defined in:
- `codex/codex-rs/cli/src/app_cmd.rs:4` (default DMG URL)
- `codex/codex-rs/cli/src/app_cmd.rs:6` (CLI flags: `PATH` + `--download-url`)
- `codex/codex-rs/cli/src/desktop_app/mac.rs:7` (open-or-install control flow)

Default download URL:
- `https://persistent.oaistatic.com/codex-app-prod/Codex.dmg`
  - Anchor: `codex/codex-rs/cli/src/app_cmd.rs:4`

### Installer sequence (as implemented)

When `codex app [PATH]` runs on macOS, the code does:

1) If `Codex.app` already exists, open it with the requested workspace:
   - candidates:
     - `/Applications/Codex.app` (`codex/codex-rs/cli/src/desktop_app/mac.rs:38`)
     - `~/Applications/Codex.app` (`codex/codex-rs/cli/src/desktop_app/mac.rs:39`)
   - launch command:
     - `open -a <Codex.app> <workspace>` (`codex/codex-rs/cli/src/desktop_app/mac.rs:50`)

2) Otherwise, download + mount the DMG, copy the `.app` bundle, then open it:
   - download:
     - `curl -fL --retry 3 --retry-delay 1 -o <tmp>/Codex.dmg <url>`
       (`codex/codex-rs/cli/src/desktop_app/mac.rs:144`)
   - mount:
     - `hdiutil attach -nobrowse -readonly <tmp>/Codex.dmg`
       (`codex/codex-rs/cli/src/desktop_app/mac.rs:164`)
   - locate `.app` inside mounted volume:
     - prefers `<mount>/Codex.app`, else first `*.app` directory
       (`codex/codex-rs/cli/src/desktop_app/mac.rs:201`)
   - install copy (tries multiple application roots):
     - candidates:
       - `/Applications` (`codex/codex-rs/cli/src/desktop_app/mac.rs:137`)
       - `~/Applications` (`codex/codex-rs/cli/src/desktop_app/mac.rs:240`)
     - copy tool: `ditto <src_app> <dest_app>` (`codex/codex-rs/cli/src/desktop_app/mac.rs:227`)
   - detach:
     - `hdiutil detach <mount>` (`codex/codex-rs/cli/src/desktop_app/mac.rs:188`)

### Version note (important)

The embedded `codex` binary shipped inside this `Codex.dmg` reports:
- `codex-cli 0.94.0-alpha.10` (`docs/07-cli-app-server.md`)

That embedded binary does *not* expose a `codex app` subcommand (it is absent from `codex --help` in
this workspace).

The open-source `codex/` repo in this workspace includes a matching release tag:
- `rust-v0.94.0-alpha.10` (commit `08e9c5cfcb986cf95874b7e5552a808960cc854e`)

In that tag, the `app` subcommand does not exist (the file
`codex-rs/cli/src/app_cmd.rs` is absent), which is consistent with the embedded binary’s help
output. The `codex app` installer flow documented above reflects the *current* `codex/` sources and
represents a newer CLI feature than `0.94.0-alpha.10`.

Reproduction (from repo root):
```bash
./codex/codex --version
git -C codex tag | rg '^rust-v0\\.94\\.0-alpha\\.10$'
git -C codex rev-list -n 1 rust-v0.94.0-alpha.10
git -C codex ls-tree -r --name-only rust-v0.94.0-alpha.10 | rg 'codex-rs/cli/src/app_cmd\\.rs' || true
```
