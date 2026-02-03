# Integrated Terminal Subsystem

The desktop app includes an integrated terminal implemented in the Electron main process using
`node-pty` (native addon).

## Implementation Signals
Main bundle references:
- Imports `node-pty` dynamically and spawns a PTY (see large `yue` class in
  `codex_app_asar/.vite/build/main.js` around `terminal-*` message strings).
- Uses `TERM=xterm-256color` (`xterm-256color` constant visible in main bundle).

## PTY Session Lifecycle (Observed Message Types)
The main process sends terminal-related messages to the renderer:
- `terminal-attached` (session ready; includes cwd + shell)
- `terminal-init-log` (initial buffered output when attaching)
- `terminal-data` (streaming PTY output)
- `terminal-exit` (PTY terminated; includes exit code/signal)
- `terminal-error` (session/ownership errors)

The renderer requests actions via IPC (message-from-view) that map to:
- create/attach session (by conversation/thread)
- write input
- resize
- close

## Why This Matters
This shows the Electron app is not just a chat UI; it bundles an IDE-like experience with:
- local shell integration (PTY)
- file-diff panel and patch apply flows (see app-server protocol + approvals)

