# Multi-Host Contexts: One Desktop “Context” per Host (Local / SSH)

Codex Desktop is architected around a per-host “context” object that owns:
- the `appServerConnection` (the `codex app-server` backend for that host)
- host-specific global state (preferences, workspace roots, ssh hosts list, etc)
- per-host window routing (messages only go to windows for the same host id)

This is how the app supports local + SSH backends without changing the renderer protocol.

See also:
- `docs/33-host-configs-and-ssh-remote-mode.md` (how SSH host configs are built)
- `docs/32-codex-cli-executable-resolution.md` (how `hostConfig` determines which `codex` command is spawned)

## Window Manager Tracks `hostId`

The Electron main process maintains a window manager that tracks which host a window belongs to:
- `windowHostIds: Map<browserWindowId, hostId>`
- `webContentsHostIds: Map<webContentsId, hostId>`
- `contextsByHostId: Map<hostId, context>`

It can broadcast to:
- all windows
- all windows for a specific `hostId`

Anchor:
- `codex_app_asar/.vite/build/main.js:552` (`class vle{ ... windowHostIds ... contextsByHostId ... sendMessageToAllWindows(hostId, msg) ... }`)

## One Global State Store per Host

Main constructs a base global state path:
- `${CODEX_HOME}/.codex-global-state.json`

Then it creates a `qF` store per host id:
- `new qF(basePath, { hostId })`

`qF` uses the base file for `"local"` and a host-hashed filename for non-local host ids.

Anchor:
- `codex_app_asar/.vite/build/main.js:552` (search for `Ile=".codex-global-state.json"` and `const fS=e=>{ ... new qF(vB,{hostId:e}) ... }`)

## Host Config Registry

Main maintains an in-memory host registry (`Dp`) that maps hostId -> host config:
- local host config (`id:"local", kind:"local"`) is always present
- SSH hosts are added by user action (and/or a host provider), producing `id:"ssh:<host>", kind:"ssh"`

Anchor:
- `codex_app_asar/.vite/build/main.js:552` (`Tl={id:Mt,display_name:zF,kind:"local"}; Dp.set(Tl.id,Tl); ...`)

## Context Factory: One Context per Host

Main uses a lazy context factory `bB(host)` that:
- creates (or reuses) a per-host context object (stored in `jv: Map<hostId, context>`)
- loads the host’s global state store (`fS(host.id)`)
- registers the context into the window manager (`registerContext(hostId, context)`)

Anchor:
- `codex_app_asar/.vite/build/main.js:552` (`bB=e=>{ ... const n=fS(e.id); ... jv.set(e.id,r); zt.registerContext(e.id,r) ... }`)

## Host Selection Opens a Window for That Host

When a host is selected, main ensures there is a primary window for that host id:
- if the host window exists: show/focus it
- else: create a new window with `{ hostId: host.id }` and title derived from `host.display_name`

Anchor:
- `codex_app_asar/.vite/build/main.js:552` (`bc=async hostId => { ... createWindow({title, hostId, ...}) ... }`)

## Why This Couples to `codex-cli`

Each per-host context owns an `appServerConnection` that spawns `codex app-server` according to
that host’s config:
- local host -> spawn a local `codex` binary
- SSH host -> spawn `ssh ... bash -lc "codex app-server"`

So “multi-host” is implemented as “multiple independent app-server backends”, with renderer
traffic routed to the correct backend via the host-aware window manager.

