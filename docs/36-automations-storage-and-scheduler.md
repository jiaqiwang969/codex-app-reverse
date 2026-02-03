# Automations: Storage + Scheduler

Codex Desktop implements "Automations" as scheduled prompts that run against one or more
configured working directories (`cwds`). The implementation is owned by the Electron main
process and uses both:

- on-disk TOML files under `CODEX_HOME`
- a local sqlite DB (via `better-sqlite3`) for indexing and run state

## Persistence Model

### On-disk: `$CODEX_HOME/automations/<id>/automation.toml`

Automations are stored as one directory per automation id:
- root dir: `join(CODEX_HOME, "automations")`
- per-automation dir: `join(root, <id>)`
- file: `join(<id-dir>, "automation.toml")`

Implementation helpers:
- `codex_app_asar/.vite/build/main.js:286` (`const XW="automations"`, `VE="automation.toml"`)
- `codex_app_asar/.vite/build/main.js:286` (`function GE()`, `function tF(id)`, `function nF(id)`)

`automation.toml` schema (validated via a Zod schema after TOML parse):
- `version` (optional; when present must equal `1`)
- `id: string` (must match `<id>` directory name)
- `name: string`
- `prompt: string`
- `status: "ACTIVE" | "PAUSED" | "DELETED"`
- `rrule?: string` (defaults to a daily-ish rule when missing)
- `cwds: string[]`
- `created_at: number` (ms since epoch)
- `updated_at: number` (ms since epoch)

Serialization/parsing:
- `codex_app_asar/.vite/build/main.js:286` (`function r8(automation) { ... }`) (TOML formatter)
- `codex_app_asar/.vite/build/main.js:286` (`function n8(tomlText) { ... }`) (TOML -> object)
- `codex_app_asar/.vite/build/main.js:286` (`function Kl(id) { ... }`) (load + validate file)

ID generation and safety checks:
- IDs must not contain `/` or `\\` (and cannot be `.` / `..`): `codex_app_asar/.vite/build/main.js:286` (`function lc(...)`)
- IDs are derived from `name` (slug + suffix/uuid if needed): `codex_app_asar/.vite/build/main.js:286` (`function e8(...)`)

### SQLite: `automations` + `automation_runs`

The sqlite DB lives under `CODEX_HOME/sqlite/` (see `docs/08-storage-config.md`) and includes
tables:
- `automations` (metadata index + computed `next_run_at` / `last_run_at`)
- `automation_runs` (per-thread run state: pending review / accepted / archived, etc.)

Schema migrations (table definitions + column adds):
- `codex_app_asar/.vite/build/main.js:40` (`CREATE TABLE IF NOT EXISTS automations (...)`)
- `codex_app_asar/.vite/build/main.js:40` (`CREATE TABLE IF NOT EXISTS automation_runs (...)`)

Run-state helpers (examples):
- `codex_app_asar/.vite/build/main.js:40` (`function AH() { SELECT ... FROM automation_runs WHERE status='IN_PROGRESS' ... }`)
- `codex_app_asar/.vite/build/main.js:40` (`function PE(threadId, reason) { ... status='ARCHIVED' ... }`)

### One-time bootstrapping: sqlite -> TOML

On startup, the app attempts to ensure every sqlite automation has a corresponding
`automation.toml` on disk. This runs once per process:
- `codex_app_asar/.vite/build/main.js:288` (`function a8() { ... SELECT ... FROM automations ... HE(...) }`)

The guard `qr()` triggers `a8()` (Electron-only):
- `codex_app_asar/.vite/build/main.js:286` (`function qr(){ return eF() ? (a8(), true) : false }`)

## VSCode RPC Surface (Renderer <-> Main)

The renderer manages automations via `vscode://codex/*` endpoints (see full list in
`docs/25-vscode-protocol-rpc-bridge.md`), notably:
- `list-automations` -> `o8()`
- `automation-create` / `automation-update` / `automation-delete` -> `c8()` / `u8()` / `l8()`
- `pending-automation-runs` -> `AH()`
- `automation-run-now` -> `QK(...)`
- `automation-run-archive` / `automation-run-delete` -> updates `automation_runs` and notifies UI

Anchor (handlers map):
- `codex_app_asar/.vite/build/main.js:531` (`"list-automations": ...`, `"automation-create": ...`, etc.)

## Scheduler Tick + Run Pipeline

### Next-run calculation (`rrule`)

Default schedule when `rrule` is missing/blank:
- `FREQ=HOURLY;INTERVAL=24;BYMINUTE=0`

Anchor:
- `codex_app_asar/.vite/build/main.js:31` (`qg="FREQ=HOURLY;INTERVAL=24;BYMINUTE=0"`, `function Ii(rrule)`)

`pc({ rrule, now })` returns the next timestamp (ms):
- uses an rrule parser
- special-cases DAILY/WEEKLY rules to preserve a stable time-of-day when possible

Anchor:
- `codex_app_asar/.vite/build/main.js:288` (`function pc({rrule, now}) { ... }`)

`Ua(automation, now)` merges disk state with sqlite state and recomputes:
- `nextRunAt` (when `ACTIVE`)
- `lastRunAt`
- persists changes back into sqlite via `Zl(...)` when needed

Anchor:
- `codex_app_asar/.vite/build/main.js:288` (`function Ua(...) { ... Zl(...) ... }`)

### Periodic scheduler (`setInterval`)

Main process runs a scheduler loop:
- tick interval: `30s` (`HK = 30000`)
- max automations per tick: `3` (`WK = 3`)
- due list: `d8(now, maxPerTick)` filters `ACTIVE` automations with `nextRunAt <= now`
- per automation: update `nextRunAt`/`lastRunAt` (`iF`) then run (`KF`)

Scheduler implementation:
- `codex_app_asar/.vite/build/main.js:478` (`function JK({ tickMs=HK, maxPerTick=WK, ... }) { ... setInterval(...) ... }`)

Scheduler start site (only started for the **local** host context during app init):
- `codex_app_asar/.vite/build/main.js:552` (`Wi.add(JK({ appServerConnection: Ule.appServerConnection, ... hostConfig: Tl }))`)

### Run execution (`KF` / `QK`)

There are two entrypoints:
- scheduled run: `JK` calls `KF({ automation, appServerConnection, gitManager, hostConfig })`
- manual run: `automation-run-now` calls `QK({ automationId, ... })` which loads the automation then calls `KF`

Execution details (high level):
- `KF` skips runs with no configured folders
- `KF` fetches backend requirements via `appServerConnection.getConfigRequirements()`
- `KF` runs folders sequentially (promise-reduce helper `XK`) to avoid fan-out

Anchors:
- `codex_app_asar/.vite/build/main.js:478` (`async function QK(...) { ... KF(...) }`)
- `codex_app_asar/.vite/build/main.js:478` (`async function KF(...) { ... getConfigRequirements ... XK(...) ... }`)

Sandbox coupling:
- `KK(...)` builds a set of paths to treat as writable roots for automation runs, including
  the worktree cwd and `CODEX_HOME/automations/<id>` (for storing run artifacts).

Anchor:
- `codex_app_asar/.vite/build/main.js:478` (`async function KK({ ... automationId }) { const a=[worktreeCwd, join(CODEX_HOME,"automations",id), ...] }`)

## Practical Notes

- Storage is local (Node `fs` + local sqlite); scheduled automations are driven by the desktop app
  main process, not by `codex app-server`.
- Manual `automation-run-now` flows through the host-scoped `appServerConnection`, so the same
  automation definition can be executed against different hosts depending on where it is triggered.
