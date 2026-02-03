# Host Configs + SSH Remote Mode (How Desktop Runs `codex app-server` Remotely)

Codex Desktop supports multiple “hosts” for running the backend:
- Local host (`id: "local"`)
- SSH hosts (`id: "ssh:<hostname>"`, `kind: "ssh"`)

The important coupling to `codex-cli` is that SSH hosts are implemented by running:

`ssh <host> '... bash -lc "codex app-server"'`

and then speaking the same JSON-RPC-over-JSONL protocol over the SSH stdio stream.

This document focuses on how SSH host configs are generated and stored in the desktop app.

See also:
- `docs/13-hosts-and-ssh.md` (high-level overview)
- `docs/15-codex-cli-bridge.md` (stdio JSONL JSON-RPC framing)
- `docs/32-codex-cli-executable-resolution.md` (how `hostConfig.codex_cli_command` overrides local CLI resolution)

## Local Host Constant

The desktop app uses a canonical local host id:
- `const Mt="local"` (and label `zF="Local"`)

Anchor:
- `codex_app_asar/.vite/build/main.js:427` (search for `const Mt="local"`)

## Persisted SSH Host List (Global State)

User-managed SSH hostnames are stored in the Electron “global state” key:
- `const XE="electron-ssh-hosts"`

This is a simple array of strings (hostnames). Helper functions trim/dedupe these values.

Anchor:
- `codex_app_asar/.vite/build/main.js:427` (`const XE="electron-ssh-hosts"`, `function WF(...)`)

## SSH Host Config Construction

### Host id and kind

The SSH host id prefix is:
- `const FK="ssh:"`

Each hostname `h` becomes:
- `id: "ssh:<h>"`
- `kind: "ssh"`
- `display_name: <h>`

Anchor:
- `codex_app_asar/.vite/build/main.js:427` (`const FK="ssh:"`, `function YF(e){...}`)

### Remote launch command: `codex_cli_command`

For SSH host `h`, the desktop app sets:

`codex_cli_command = ["ssh","-o","BatchMode=yes","-o","ConnectTimeout=10", h, <remoteCommandString>]`

Where `<remoteCommandString>` is a single shell snippet that:
- exports `RUST_LOG` (default `"warn"` if unset)
- exports `CODEX_INTERNAL_ORIGINATOR_OVERRIDE="Codex Desktop"`
- runs `bash -lc "codex app-server"`

Anchor:
- `codex_app_asar/.vite/build/main.js:427` (`function jK(){... 'bash -lc "codex app-server"' ... }`)
- `codex_app_asar/.vite/build/main.js:427` (`function YF(e){ ... codex_cli_command:[ "ssh", ... , e, t ] ... }`)

Implication:
- the remote machine must have `codex` installed and on PATH for `bash -lc "codex app-server"` to work
- the desktop app is not “copying” a binary to the remote host; it is orchestrating a remote launch

### Remote terminal command: `terminal_command`

SSH host config also stores:
- `terminal_command: ["ssh", <host>]`

This is used by other remote helpers that run one-off SSH commands (e.g. apply-patch temp dirs).

Anchor:
- `codex_app_asar/.vite/build/main.js:427` (`terminal_command:["ssh",e]`)

## Host Selection UI (Menu)

The desktop menu includes a “Hosts” submenu:
- always includes “Local”
- includes additional hosts when available (from global-state SSH hosts and/or a host provider)

Anchor:
- `codex_app_asar/.vite/build/main.js:427` (`function wK(...) { label:"Hosts", submenu: ... }`)

## Host Provider (Internal Builds)

The app has an optional “host provider” that can supply additional host configs at runtime.

Key points:
- gated by build flavor: `isHostProviderEnabled = Je.isInternal(buildFlavor)`
- runs an external command (`hostProviderCommand`) and merges returned hosts with user SSH hosts
- failures can disable further refresh attempts if it never succeeded

Anchor:
- `codex_app_asar/.vite/build/main.js:427` (`class GK { ... isHostProviderEnabled ... runHostProvider ... }`)

## Coupling To `codex-cli` / Open-Source `codex`

This host system is a first-class coupling point:
- Local mode: Electron spawns a local `codex` binary and runs `codex app-server`
- SSH mode: Electron spawns `ssh`, and the remote side runs `codex app-server`

Either way, the backend is `codex app-server` and the renderer/main-proc message flows remain
the same. This is a clean abstraction boundary in the desktop architecture.

