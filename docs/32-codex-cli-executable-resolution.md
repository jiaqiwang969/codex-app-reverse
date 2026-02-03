# Codex CLI Executable Resolution (Bundled vs Custom)

Codex Desktop (Electron main process) can spawn either:
- the **bundled** `codex` CLI shipped inside the app resources, or
- a **custom** `codex` CLI provided by the user (environment variable or host config override).

This is the most direct coupling point between the desktop app and the `codex-cli` binary.

## Resolution Rules (Main Process)

The app-server connection resolves the CLI command in two steps:

1) If the active host config provides an explicit command override, use it:
- `hostConfig.codex_cli_command: string[]` -> `[executable, ...args]`

2) Otherwise, resolve a local CLI executable and run:
- `codex app-server --analytics-default-enabled`

Anchor:
- `codex_app_asar/.vite/build/main.js:530` (`resolveCliCommand(){ ... hostConfig.codex_cli_command ... else resolveLocalCliExecutable() ... }`)

## Custom CLI Overrides

### Environment variables

If either of the following is set:
- `CODEX_CLI_PATH`
- `CUSTOM_CLI_PATH`

the resolver attempts to use it first.

Rules:
- if the env var points to a directory, it appends `codex` (or `codex.exe` on Windows)
- otherwise it treats it as a file path
- it must exist and be a file

Anchors:
- `codex_app_asar/.vite/build/main.js:530` (`resolveLocalCliExecutable(){ const n = process.env.CODEX_CLI_PATH ?? process.env.CUSTOM_CLI_PATH ... }`)
- `codex_app_asar/.vite/build/main.js:527` (`hasCustomCliExecutable(){ const t = process.env.CODEX_CLI_PATH ?? process.env.CUSTOM_CLI_PATH ... }`)
- `codex_app_asar/.vite/build/main.js:527` (`function Dh(path){ ... if (isDir) join(path, "codex") ... }`)

### Host config override

If `hostConfig.codex_cli_command` is present, it wins over env vars and bundled candidates.

Anchor:
- `codex_app_asar/.vite/build/main.js:530` (`resolveCliCommand(){ const t=this.options.hostConfig.codex_cli_command; ... }`)

## Bundled Candidates (Packaged App)

When no explicit override is supplied, the app searches common bundled locations under
`process.resourcesPath`:
- `${process.resourcesPath}/codex`
- `${process.resourcesPath}/app.asar.unpacked/codex`

It also includes a dev-repo candidate when `options.repoRoot` is set:
- `${repoRoot}/extension/bin/codex`

Anchor:
- `codex_app_asar/.vite/build/main.js:530` (`process.resourcesPath && candidates.push(join(process.resourcesPath, codex)) ...`)

## Spawn Details (`codex app-server`)

Once resolved, the desktop spawns the CLI with:
- args: `["app-server", "--analytics-default-enabled"]`
- env:
  - `RUST_LOG` defaulting to `"warn"` if unset
  - `CODEX_INTERNAL_ORIGINATOR_OVERRIDE="Codex Desktop"`
  - `PATH` appended with the CLI’s containing directory (so helper executables can be found)

Anchor:
- `codex_app_asar/.vite/build/main.js:527` (`startLocalTransport(){ ... spawn(executablePath, args, { env }) ... }`)

If resolution fails entirely, the app emits a fatal error:
- `"Unable to locate the Codex CLI binary. Set CODEX_CLI_PATH or ensure the Electron resources include bin/codex."`

Anchor:
- `codex_app_asar/.vite/build/main.js:527` (`startLocalTransport(){ const t=this.resolveCliCommand(); if(!t) ... }`)

