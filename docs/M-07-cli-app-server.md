# M-07 Embedded codex-cli and app-server - DDD Requirements Mirror

This document mirrors `docs/07-cli-app-server.md` while re-walking the same discovery path against
the embedded `codex` binary shipped inside `Codex.app`, then translating the findings into DDD-style
engineering language.

## Sources and traceability

Primary source notes:
- `docs/07-cli-app-server.md`

Embedded CLI binary (from the mounted DMG volume in this workspace):
- `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/codex`

Convenience copy in this workspace:
- `codex/codex`

Reproduction commands:
```bash
# Confirm the binary exists and its architecture
file "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/codex"

# Confirm the convenience copy matches the embedded binary
shasum -a 256 "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/codex" codex/codex

# Version and CLI surface
"/Volumes/Codex Installer 1/Codex.app/Contents/Resources/codex" --version
"/Volumes/Codex Installer 1/Codex.app/Contents/Resources/codex" --help
"/Volumes/Codex Installer 1/Codex.app/Contents/Resources/codex" app-server --help

# Desktop Shell spawn uses analytics-default-enabled when running app-server
python - <<'PY'
from pathlib import Path
path = Path("codex_app_asar/.vite/build/main.js")
lines = path.read_text(encoding="utf-8", errors="replace").splitlines()
needle = 'args:["app-server","--analytics-default-enabled"]'
for i, line in enumerate(lines, 1):
  if needle in line:
    j = line.index(needle)
    print(f"{path}:{i}: ...{line[max(0, j-80):j+len(needle)+120]}...")
    break
PY
```

## Bounded context and purpose

Bounded context: Local Backend (codex-cli in app-server mode)

Purpose:
- Provide a local backend capability to the Desktop Shell by running the embedded `codex` CLI as a
  long-lived "app-server" process.
- Publish a stable, tool-generated contract (the app-server protocol) that first-party clients can
  target (Desktop app, VSCode integration, etc.).
- Centralize backend concerns (auth, tool execution, thread/turn lifecycle, streaming) behind a
  protocol boundary rather than embedding backend logic into the renderer.

DDD framing:
- Treat `app-server` as a separate bounded context with a Published Language (the protocol). The
  Desktop Shell is an upstream orchestrator that hosts the process and bridges the transport.

## Observed facts (validated)

### Embedded binary and workspace copy

The app bundle embeds a standalone `codex` executable at:
- `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/codex`

Observed:
- File type: arm64 Mach-O executable (`file ...`)
- The workspace copy `codex/codex` is byte-identical to the embedded binary (SHA256 matches).

### Version

Observed from `codex --version`:
- `codex-cli 0.94.0-alpha.10`

Open-source mapping note:
- The open-source repo in this workspace (`codex/`) contains a matching tag
  `rust-v0.94.0-alpha.10`, which can be used as an approximate source baseline for this embedded
  binary when doing clean-room architectural tracing.
  Repro: `git -C codex rev-list -n 1 rust-v0.94.0-alpha.10`

### CLI surface (relevant subcommands)

Observed from `codex --help` (non-exhaustive list; see source doc for rationale):
- `exec`, `review`
- `login`, `logout`
- `mcp`, `mcp-server` (experimental)
- `app-server` (experimental)
- `sandbox`, `apply`, `resume`, `fork`, `cloud`, `features`

Requirements interpretation:
- The embedded backend is multi-modal, but the Desktop app depends specifically on the `app-server`
  subcommand as its backend process contract.

### app-server subcommand and protocol generation

Observed from `codex app-server --help`:
- `generate-ts` (generate TypeScript bindings)
- `generate-json-schema` (generate JSON Schema)
- `--analytics-default-enabled`

Requirements interpretation:
- The protocol is treated as a first-class, tool-generated contract (Published Language) rather
  than an ad-hoc interface.
- The analytics flag encodes a policy difference between general usage (analytics off by default)
  and first-party clients (enable analytics by default, while still allowing opt-out via config).

### Desktop Shell coupling (spawn flags)

The Desktop Shell spawns the embedded CLI in app-server mode with:
- `["app-server","--analytics-default-enabled"]` (`codex_app_asar/.vite/build/main.js:530`)

Requirements interpretation:
- The Desktop Shell is explicitly opting into the "first-party" analytics policy described by the
  CLI help text.

## Responsibilities (engineering language)

This bounded context is responsible for:
- Hosting the "app-server protocol" implementation behind a local process boundary.
- Offering contract tooling (schema/types generation) that makes the protocol reproducible and
  verifiable by clients.
- Enforcing backend policies and defaults (including analytics default behavior) at the backend
  boundary rather than scattering them across UI layers.

Out of scope for this document (covered in later layers):
- The exact protocol shapes (methods/notifications) and transport details.
- How Desktop messages map to backend handlers (dispatch mapping).

## Ports and adapters (integration points)

Ports:
- App-Server Protocol (Published Language), with schema/types generation tooling.

Adapters:
- Process adapter: the Desktop Shell spawns `codex` with `app-server` arguments.
- Tooling adapters: `generate-json-schema` and `generate-ts` produce machine-consumable contracts.

## Commands, events, and policies (boundary-level)

Commands (shell -> backend):
- StartAppServerProcess: spawn `codex app-server ...`.

Policies:
- Analytics default policy: app-server is "analytics disabled by default" unless the host (Desktop
  Shell / first-party client) sets `--analytics-default-enabled`; users may still opt out via
  config (per `codex app-server --help`).

## Invariants and constraints

- The Desktop runtime requires a valid `codex` executable to be present and runnable to provide the
  local backend.
- The app-server protocol is expected to remain stable enough to justify schema and TS generation.

## Open questions

- None for this layer.
