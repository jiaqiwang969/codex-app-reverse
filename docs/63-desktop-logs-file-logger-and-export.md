# Desktop Logs: File Logger + Export (`export-logs`)

Codex Desktop (Electron main process) implements a **file-based logger** and an **export logs**
feature. This matters for architecture because it is the primary local observability surface for:
- the Desktop shell itself (windowing, IPC, git worker, terminal subsystem), and
- the embedded `codex` backend process supervisor (`ElectronAppServerConnection`).

This note documents:
1) where logs are written on disk,
2) how logs are rotated and retained,
3) how the UI triggers log export, and
4) how log lines are formatted.

Non-goal: bypassing security controls. This is just about local logging behavior.

## Log Root Directory (Per Platform)

The main process computes a platform-specific log root:

- macOS: `~/Library/Logs/com.openai.codex`
- Windows: `%LOCALAPPDATA%\\Codex\\Logs` (fallback: `~/AppData/Local/Codex/Logs`)
- Linux: `${XDG_STATE_HOME:-~/.local/state}/codex/logs`
- fallback: `~/.codex/logs`

Anchor:
- `codex_app_asar/.vite/build/main.js:525` (`function Jj(){...}`)

## On-Disk Layout

Logs are stored under the log root in UTC date folders:
- `<root>/<YYYY>/<MM>/<DD>/`

Anchor:
- `codex_app_asar/.vite/build/main.js:525` (`function lO(rootDir, nowUtc){... join(year,month,day) ... }`)

## Log File Naming (Session/Process/Instance)

The file logger names files with a prefix that encodes:
- `appSessionId` (desktop session)
- `processId` (OS pid)
- `threadId` (JS thread id; defaults to `0`)
- `instanceId` (monotonic counter in-process)
- `HHMMSS` (UTC timestamp for the day boundary / rotation seed)
- `segmentIndex` (0..maxSegments-1)

Observed pattern:
```
codex-desktop-<appSessionId>-<processId>-t<threadId>-i<instanceId>-<HHMMSS>-<segmentIndex>.log
```

Anchors:
- `codex_app_asar/.vite/build/main.js:525` (`function pO(appSessionId, processId, threadId, instanceId, now){...}`)
- `codex_app_asar/.vite/build/main.js:525` (`const k = seg => join(dayDir, \`\${prefix}-\${seg}.log\`)`)

## Rotation, Backpressure, and Retention

Defaults (constants in the main bundle):
- `maxSegmentBytes = 10 * 1024 * 1024` (10 MiB)
- `maxSegments = 5` (circular)
- `pendingLineLimit = 10000` (drops lines when queue grows too large)
- `highWaterMarkBytes = 1 * 1024 * 1024` (stream backpressure threshold)
- `retentionDays = 15` (prunes old `<YYYY>/<MM>/<DD>` folders)

Behavior summary:
- Every `logLine(...)` appends a single line with trailing newline.
- If the current segment would exceed `maxSegmentBytes`, it rotates to the next segment index.
- If the write stream is backpressured and the in-memory queue grows beyond `pendingLineLimit`,
  it increments a dropped-lines counter and later writes a synthetic line:
  `[file-logger] dropped N lines due to backpressure`.
- On init and at day-boundary, it prunes folders older than `retentionDays`.

Anchor:
- `codex_app_asar/.vite/build/main.js:525` (`function Tse({ appSessionId, nonFatalReporter, ... }){...}`)

## Log Line Format

The logger writes lines prefixed with an ISO timestamp:
```
<ISO8601_UTC> <level> <formatted message>
```

`<formatted message>` is produced by `util.formatWithOptions(...)`, so structured objects passed as
logger args become inspected text.

The codebase also uses bracketed logger names, e.g.:
```
[ElectronAppServerConnection] Spawning Codex CLI ...
```

The log exporter later parses the bracket prefix to populate `logger.name` for telemetry envelopes.

Anchors:
- `codex_app_asar/.vite/build/main.js:35` (`function Gq(line){...}` parses `[name] <message>`)
- `codex_app_asar/.vite/build/main.js:525` (`function Ase(...) { ... fileLogger.logLine(\`\${iso} \${level} \${msg}\`) ... }`)

## UI Trigger: `export-logs` Message -> Save Dialog

Renderer triggers a desktop-internal message:
- `type: "export-logs"`
- `scope: "today" | "last7days" | "session"`

Electron main message handler dispatches:
- `hue({ parentWindow, appSessionId, scope })`

Anchor:
- `codex_app_asar/.vite/build/main.js:533` (case `"export-logs"` in `class Sue.handleMessage(...)`)

## Export Implementation

High-level:
1) Determine log root via `Jj()`.
2) Enumerate files for the requested scope:
   - `"today"`: only today’s `<YYYY>/<MM>/<DD>` folder
   - `"last7days"`: last 7 day folders
   - `"session"`: last 7 days, but only files whose **basename** starts with
     `codex-desktop-<appSessionId>-`
3) Read all selected log files as UTF-8.
4) Split into lines, drop empty lines.
5) Sort lines by timestamp prefix if present (uses the substring before first space + `Date.parse`),
   otherwise fall back to stable read order.
6) Show a Save dialog and write a single merged `.txt` file.

Suggested output filename:
- `codex-logs-today.txt`
- `codex-logs-last7days.txt`
- `codex-logs-session-<appSessionIdPrefix>.txt`

Anchor:
- `codex_app_asar/.vite/build/main.js:533` (`async function hue(e){...}`)

## Reproduction Commands

```bash
# Log root + file logger + rotation constants
rg -n 'function Jj\\(|function Tse\\(|maxSegmentBytes|maxSegments|retentionDays|codex-desktop-' \\
  codex_app_asar/.vite/build/main.js

# Export logs pipeline + UI message hook
rg -n 'type:\\\"export-logs\\\"|case\\\"export-logs\\\"|async function hue\\(' \\
  codex_app_asar/.vite/build/main.js

# Bracket logger prefix parsing
rg -n 'function Gq\\(' codex_app_asar/.vite/build/main.js
```

