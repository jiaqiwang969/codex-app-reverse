# M-13 Hosts + SSH Remote Mode - DDD Requirements Mirror

This document mirrors `docs/13-hosts-and-ssh.md` by re-walking the Desktop Shell host-config
construction and showing how the same app-server Published Language can be hosted locally or
over an SSH transport, without changing the renderer-facing protocol.

## Sources and traceability

Primary source notes:
- `docs/13-hosts-and-ssh.md`
- Cross-reference: `docs/33-host-configs-and-ssh-remote-mode.md` (deeper host config + storage details)

Host config construction (Desktop Shell bundle):
- SSH host id prefix + config constructor: `codex_app_asar/.vite/build/main.js:427` (`FK="ssh:"`, `kind:"ssh"`, `codex_cli_command: ["ssh", ...]`)
- Remote launch command builder: `codex_app_asar/.vite/build/main.js:427` (`bash -lc "codex app-server"`, `RUST_LOG`, `CODEX_INTERNAL_ORIGINATOR_OVERRIDE="Codex Desktop"`)
- Local host kind present in runtime host map: `codex_app_asar/.vite/build/main.js:35` (`kind:"local"`)

Host config consumption (backend process spawn decision):
- `codex_app_asar/.vite/build/main.js:530` (`resolveCliCommand()` uses `this.options.hostConfig.codex_cli_command` when present)

Terminal integration with host config:
- `codex_app_asar/.vite/build/main.js:534` (TerminalManager constructed with `host.terminal_command??null`)

Protocol transport facts (app-server Published Language):
- `codex/codex-rs/app-server/README.md:22` (JSONL over stdio; JSON-RPC semantics with omitted `"jsonrpc":"2.0"`)

Reproduction commands (selected):
```bash
# Locate the SSH host config constructor and the remote command builder
rg -n 'FK=\"ssh:\"|kind:\"ssh\"|codex_cli_command|bash -lc \"codex app-server\"|BatchMode=yes|ConnectTimeout=10' \
  codex_app_asar/.vite/build/main.js

# Confirm the backend spawner honors hostConfig.codex_cli_command overrides
rg -n 'resolveCliCommand\\(\\)|hostConfig\\.codex_cli_command' codex_app_asar/.vite/build/main.js

# Confirm TerminalManager receives host.terminal_command (used to spawn shell sessions)
rg -n 'terminal_command\\?\\?null' codex_app_asar/.vite/build/main.js
```

## Bounded context and purpose

Bounded context: Host Management and Remote Execution (SSH)

Purpose:
- Allow the Desktop Shell to operate against multiple execution environments ("hosts"):
  - a local host, and
  - SSH hosts that run a backend remotely.
- Preserve a stable client contract: the renderer still talks to the Desktop Shell, and the
  Desktop Shell talks to a codex app-server over a stdio stream.

DDD framing:
- Treat "Host" as an entity describing an execution environment, and "HostConfig" as the published
  configuration contract used by the Desktop Shell to choose transport and terminal adapters.

## Observed host types and configuration (validated)

### Local host

Evidence:
- A host config with `kind:"local"` is created and used as the default local host.

Source: `codex_app_asar/.vite/build/main.js:35`.

Requirements interpretation:
- The desktop app must support a default local execution environment without requiring SSH setup.

### SSH host

Evidence (constructor):
- SSH host ids are prefixed with `ssh:` (`FK="ssh:"`).
- SSH host configs are declared with `kind:"ssh"`.
- SSH host configs provide two command vectors:
  - `codex_cli_command`: used to start the backend transport via `ssh ...`
  - `terminal_command`: used to start interactive shells via `ssh <host>`

Source: `codex_app_asar/.vite/build/main.js:427` (functions `jK()` and `YF()`).

Remote launch details (builder):
- The remote command string includes environment assignments and then runs:
  - `bash -lc "codex app-server"`
- The remote environment includes:
  - `RUST_LOG=<value>`
  - `CODEX_INTERNAL_ORIGINATOR_OVERRIDE="Codex Desktop"`
- SSH options include:
  - `-o BatchMode=yes`
  - `-o ConnectTimeout=10`

Source: `codex_app_asar/.vite/build/main.js:427` (functions `jK()` and `YF()`).

Requirements interpretation:
- The desktop app must be able to run the backend on a remote host by spawning an `ssh` child
  process and treating its stdio as the backend transport stream.

## Orchestration: how the Desktop Shell uses host configs

Backend transport selection policy:
- If `hostConfig.codex_cli_command` is present, the Desktop Shell uses it as the command to spawn
  the app-server transport process.
- Otherwise, the Desktop Shell spawns the embedded local `codex` binary in `app-server` mode.

Source: `codex_app_asar/.vite/build/main.js:530` (`resolveCliCommand()`).

DDD interpretation:
- `codex_cli_command` is an adapter specification: it tells the Desktop Shell which executable and
  arguments to spawn to obtain a bidirectional stdio stream that speaks the app-server Published
  Language.
- For SSH hosts, the adapter is `ssh` (transport) + `bash -lc "codex app-server"` (remote backend).

Terminal integration policy:
- The integrated terminal subsystem is parameterized by `host.terminal_command` when present.

Source: `codex_app_asar/.vite/build/main.js:534`.

Requirements interpretation:
- For an SSH host, the integrated terminal can be hosted remotely by launching `ssh <host>` as the
  terminal command (as provided by `terminal_command` in the SSH host config).

## Ports and adapters (integration architecture)

Ports (capabilities required by the Desktop Shell):
- BackendTransportPort: obtain a stdio stream that speaks the app-server protocol.
- RemoteExecutionPort (SSH): optionally provide backend transport via an SSH session.
- InteractiveShellPort: provide an interactive shell for the integrated terminal.
- HostCatalogPort: list and select available hosts.

Adapters (observed):
- Local backend adapter: spawn embedded `codex app-server` (see `docs/M-07-cli-app-server.md` and `docs/M-10-app-server-protocol.md`).
- SSH backend adapter:
  - spawn `ssh` with `codex_cli_command` (host config `kind:"ssh"`)
  - remote command runs `bash -lc "codex app-server"`
  (`codex_app_asar/.vite/build/main.js:427` and `:530`)
- SSH terminal adapter:
  - use `terminal_command: ["ssh", host]` for interactive shells
  (`codex_app_asar/.vite/build/main.js:427` and `:534`)

## Invariants and constraints

Invariants (validated):
- SSH host ids are namespaced with `ssh:` (host id prefix).
- SSH backend launch uses a non-interactive, timeout-bounded SSH invocation
  (`BatchMode=yes`, `ConnectTimeout=10`).
- Remote backend launch is expressed as `bash -lc "codex app-server"` with environment overrides.

Constraints (inferred from the observed command):
- The remote host must have `codex` available on PATH (or otherwise resolvable by `bash -lc`) for
  `codex app-server` to start successfully.
- The app-server transport requirements apply equally to local and remote hosts because the
  backend protocol is JSONL over stdio (`codex/codex-rs/app-server/README.md:22`).

## Open questions

- The host list is derived from a global-state key (`XE` in the bundle) and may also be augmented
  by a "host provider" subsystem (internal builds). The persistence format and provider contract
  are detailed in `docs/33-host-configs-and-ssh-remote-mode.md` (mirror pending as `M-33`).

