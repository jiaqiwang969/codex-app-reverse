# Embedded `codex` (codex-cli) + `app-server`

The app bundle embeds a standalone `codex` binary:
- `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/codex`

File type: arm64 Mach-O executable.

For convenience in this workspace, a copy is present at:
- `codex/codex`

## Version
Observed:
- `codex-cli 0.94.0-alpha.10` (from running `.../codex --version`)

Source mapping (open-source repo in this workspace):
- The `codex/` repo contains a matching tag: `rust-v0.94.0-alpha.10` (useful for reading the exact
  open-source sources that likely correspond to this embedded binary).
  Repro: `git -C codex rev-list -n 1 rust-v0.94.0-alpha.10`

## CLI Surface (Relevant Subcommands)
From `.../codex --help`, the CLI includes (non-exhaustive):
- `exec`, `review` (non-interactive modes)
- `login`, `logout`
- `mcp`, `mcp-server` (experimental)
- `app-server` (experimental)
- `sandbox`, `apply`, `resume`, `fork`, `cloud`, `features`

## `app-server` Subcommand
`app-server` is explicitly designed to expose a stable protocol that can be generated as:
- JSON Schema: `codex app-server generate-json-schema --out <DIR>`
- TypeScript: `codex app-server generate-ts --out_dir <DIR>`

From `codex app-server --help`, desktop/first-party clients can enable analytics by default via:
- `--analytics-default-enabled`

This flag is used by the Electron main process when spawning the embedded CLI
(`codex_app_asar/.vite/build/main.js:530`).

## Why This Matters For Architecture
The Electron app is effectively a GUI shell around:
1) an Electron main+renderer frontend, and
2) a local `codex app-server` backend process that implements the app-server protocol.

The next step in this analysis is to generate the app-server JSON Schema and document the main
request/notification types (thread/turn lifecycle, streaming deltas, tool calls, etc).

For the open-source implementation details of the JSONL runtime and how `method` strings are
dispatched, see:
- `docs/21-codex-app-server-runtime-dispatch.md`
