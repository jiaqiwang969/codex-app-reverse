# M-12 Integrated Terminal Subsystem - DDD Requirements Mirror

This document mirrors `docs/12-terminal-subsystem.md` by re-walking the Electron main process
implementation and translating the integrated terminal into DDD "session management" language:
commands, events, policies, and adapters around PTY-backed terminal sessions.

## Sources and traceability

Primary source notes:
- `docs/12-terminal-subsystem.md`

Native dependency (PTY):
- Addon binaries shipped under `Resources/app.asar.unpacked/node_modules/node-pty/**.node`
  (see `docs/M-11-native-components.md`).

Desktop Shell implementation (TerminalManager + message routing):
- `codex_app_asar/.vite/build/main.js:533` (renderer message types; handler routes to terminal manager)
- `codex_app_asar/.vite/build/main.js:533` (TerminalManager core: spawn, attach, write/resize/close; event emission)
- `codex_app_asar/.vite/build/main.js:534` (TerminalManager policies: session rekey, cleanup, shell/env resolution)

Renderer expectations (terminal message types exist in the UI bundle):
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:180`
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2853`

Reproduction commands (selected):
```bash
# Confirm node-pty is loaded dynamically by the Desktop Shell
rg -n 'import\\(\"node-pty\"\\)' codex_app_asar/.vite/build/main.js

# Enumerate renderer -> main terminal command message types
rg -n -o 'terminal-(create|attach|write|resize|close)' codex_app_asar/.vite/build/main.js | sort -u

# Enumerate main -> renderer terminal event message types
rg -n -o 'terminal-(attached|init-log|data|exit|error)' codex_app_asar/.vite/build/main.js | sort -u

# Confirm the renderer bundle also contains these message type strings
rg -n -o 'terminal-(create|attach|write|resize|close|attached|init-log|data|exit|error)' \
  codex_app_asar/webview/assets/index-C4i7VkvA.js | head

# Show the exact mapping from renderer message -> TerminalManager method
python - <<'PY'
from pathlib import Path
s = Path('codex_app_asar/.vite/build/main.js').read_text('utf-8', errors='replace')
i = s.find('case\"terminal-create\"')
print(s[i:i+400])
PY
```

## Bounded context and purpose

Bounded context: Integrated Terminal (PTY Session Management)

Purpose:
- Provide an IDE-like integrated terminal experience inside the desktop app by hosting PTY sessions
  in the privileged Desktop Shell and streaming I/O to/from the renderer UI.

DDD framing:
- Model this as a support context that owns "TerminalSession" lifecycle and exposes a published
  message protocol to the renderer (commands + events). It is primarily an application service
  with infrastructure adapters (PTY and OS shell).

## Published message protocol (renderer <-> Desktop Shell)

### Renderer -> Desktop Shell commands (observed)

The Desktop Shell message handler routes these renderer message types to the terminal manager:
- `terminal-create`
- `terminal-attach`
- `terminal-write`
- `terminal-resize`
- `terminal-close`

Mapping evidence:
- `terminal-create` + `terminal-attach` -> `terminalManager.createOrAttach(...)`
- `terminal-write` -> `terminalManager.write(..., sessionId, data)`
- `terminal-resize` -> `terminalManager.resize(..., sessionId, cols, rows)`
- `terminal-close` -> `terminalManager.close(..., sessionId)`

Source: `codex_app_asar/.vite/build/main.js:533`.

### Desktop Shell -> Renderer events (observed)

The Desktop Shell emits terminal lifecycle and stream events to the renderer:
- `terminal-attached` (session ready; includes `cwd` and `shell`)
- `terminal-init-log` (initial buffered output when attaching)
- `terminal-data` (streaming PTY output)
- `terminal-exit` (PTY terminated; includes exit code and signal)
- `terminal-error` (session/ownership errors)

Source: `codex_app_asar/.vite/build/main.js:533`.

## Responsibilities (DDD-oriented)

Terminal session aggregate (conceptual):
- TerminalSession
  - Identity: `sessionId`
  - Attributes: `cwd`, `shell`, `conversationId?`, `ownerWindowId`, `attached` flag, buffered output
  - Invariants: ownership and lifecycle policies (below)

Application-service responsibilities (Desktop Shell):
- Create, attach, and reattach sessions (including conversation association).
- Validate command ownership before allowing writes/resizes/closes.
- Stream PTY output to the owning renderer and buffer recent output for later attach.
- Translate OS/PTY exit into a renderer event (`terminal-exit`).

Infrastructure responsibilities:
- Spawn PTYs via `node-pty` and choose the underlying shell executable.
- Build a terminal environment consistent with a modern terminal emulator (TERM settings).

## Ports and adapters (integration architecture)

Ports (capabilities needed):
- PtyPort: spawn PTY; write input; resize; receive output; receive exit.
- ShellPort: determine which shell executable to launch.
- WindowMessagingPort: deliver terminal events to a specific renderer webContents.
- WorkspaceCwdPort: determine default working directory when none is provided.

Adapters (observed):
- `node-pty` dynamic import and `spawn(...)` in TerminalManager (`codex_app_asar/.vite/build/main.js:533`).
- Shell resolution policy:
  - Windows: `COMSPEC || "cmd.exe"`
  - Non-Windows: `SHELL || "/bin/bash"`
  (`codex_app_asar/.vite/build/main.js:534`)
- WindowManager adapter for event delivery:
  - `sendMessageToWebContents(owner, {type: ...})` (`codex_app_asar/.vite/build/main.js:533`)
- Global state adapter for default cwd:
  - `resolveRequestedCwd()` consults stored workspace roots and falls back to `process.cwd()`
    (`codex_app_asar/.vite/build/main.js:533`)

## Policies, invariants, and constraints (observed)

Ownership policy:
- A session has an owning window id; write/resize/close operations are rejected with
  `terminal-error` if issued by a different window ("Session owned by another window").

Source: `codex_app_asar/.vite/build/main.js:533`.

Attach/reattach policy:
- `terminal-create` and `terminal-attach` are unified as `createOrAttach(...)`.
- Sessions can be looked up by explicit `sessionId` or by `conversationId` association.
  (`getExistingSessionId(...)` in `codex_app_asar/.vite/build/main.js:534`)
- When a window is destroyed, sessions are either detached (kept) or destroyed depending on
  whether they are associated with a conversation or flagged `preserveOnOwnerDestroy`.
  (`cleanupForOrigin(...)` in `codex_app_asar/.vite/build/main.js:534`)

Output buffering policy:
- PTY output is buffered and trimmed to the last 16,000 bytes and replayed on attach via
  `terminal-init-log` (with some escape sequence filtering).

Source: `codex_app_asar/.vite/build/main.js:533`.

Terminal environment policy:
- On non-Windows, `TERM` is forced to `xterm-256color`, and `TERMINFO` / `TERMINFO_DIRS` are removed.
  (`buildTerminalEnv()` in `codex_app_asar/.vite/build/main.js:534`)

Working directory policy:
- The PTY is spawned in a "local cwd" that must exist; if the requested cwd differs, the manager
  seeds the shell by writing a `cd <requested>` command to the PTY.

Source: `codex_app_asar/.vite/build/main.js:533`.

## Open questions

- The renderer bundle includes `terminal-open` but the Desktop Shell message handler does not
  appear to consume a `terminal-open` message type. Confirm whether `terminal-open` is a
  renderer-only route/UX concept or is handled elsewhere.

