# Hosts + SSH Remote Mode

The desktop app supports operating against multiple "hosts":
- Local host (`kind: "local"`)
- SSH hosts (`kind: "ssh"`) that run `codex app-server` remotely and stream JSONL over stdio

## Evidence (Main Bundle)
The Electron main bundle contains an explicit SSH host config constructor:
- Host id prefix: `ssh:`
- Host kind: `"ssh"`
- Remote launch command: `ssh ... <host> '... bash -lc \"codex app-server\"'`

This logic is visible in `codex_app_asar/.vite/build/main.js:427` (search for `FK="ssh:"` / `kind:"ssh"`).

See also: `docs/33-host-configs-and-ssh-remote-mode.md` (full construction + storage details).

## Remote Launch Details (Observed)
When constructing an SSH host config, the code:
- Builds a remote command that sets env vars (notably `RUST_LOG` and
  `CODEX_INTERNAL_ORIGINATOR_OVERRIDE="Codex Desktop"`)
- Runs `bash -lc "codex app-server"` on the remote host
- Uses SSH options like `BatchMode=yes` and `ConnectTimeout=10`

This strongly suggests the desktop app can:
1) spawn a remote app-server over SSH,
2) speak the same JSON-RPC-over-JSONL protocol over the SSH stdio stream.

## Why This Matters
This is an architectural split:
- UI stays local (Electron)
- Agent backend can be local *or remote* (via SSH), without changing the UI protocol
