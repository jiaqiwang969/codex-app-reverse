# M-00 Ubiquitous Language (Incremental)

Canonical definitions used across `docs/M-*.md`. This glossary is grown incrementally while
processing the mirror set.

## Distribution and Installation

Term: Distribution Artifact
- Definition: A packaged deliverable intended for end-users to obtain and install the product.
- In this repo: `Codex.dmg`.
- See: `docs/M-01-dmg.md`, source `docs/01-dmg.md`.

Term: Disk Image (DMG)
- Definition: A macOS disk image file that can be attached as a virtual volume.
- Notes: may be compressed; may be read-only; may carry a Finder window layout for drag-install UX.

Term: Mounted Volume
- Definition: The filesystem view created after attaching a disk image; typically under `/Volumes`.
- Observed in this workspace: `/Volumes/Codex Installer 1`.

Term: Drag-Install Pattern
- Definition: Distribution UX where the user copies an `.app` bundle from a mounted DMG into
  `/Applications`, often guided by an `Applications` symlink on the DMG volume.
- Artifact: `Applications -> /Applications` symlink in the DMG root.

## Desktop Application Deployment Unit

Term: Application Bundle (`.app`)
- Definition: A macOS directory bundle containing an application executable plus resources and
  metadata under `Contents/`.
- In this repo: `Codex.app` as delivered by the DMG.

Term: Bundle Metadata (`Info.plist`)
- Definition: The application manifest used by Launch Services and other macOS subsystems.
- Examples: `CFBundleIdentifier`, `CFBundleVersion`, URL scheme registration.

Term: Launcher Executable
- Definition: The main Mach-O executable in `Contents/MacOS/` that macOS launches when the user
  opens the app bundle.
- In this repo: `Codex.app/Contents/MacOS/Codex`.

Term: URL Scheme (Deep Link)
- Definition: A Launch Services registration that routes `scheme://...` URLs to an installed app.
- In this repo: `codex://` registered via `CFBundleURLTypes` in `Info.plist`.

Term: Code Signing / Notarization
- Definition: macOS trust signals (signature + Apple notarization ticket) that Gatekeeper uses to
  validate the app origin and integrity.
- Observability: `codesign -dv --verbose=4 'Codex.app'` and entitlements inspection.

Term: Hardened Runtime
- Definition: A code-signing flag (`runtime`) enabling hardened runtime enforcement.
- Observability: `codesign -dv --verbose=4` output includes `flags=... (runtime)`.

Term: Entitlements
- Definition: A set of capability grants embedded in the signed app that controls access to OS
  features (network, files, JIT, etc.).
- Observability: `codesign -d --entitlements :- 'Codex.app'`.

Term: Asar Archive (`app.asar`)
- Definition: An Electron packaging format that bundles application JS/HTML/CSS into a single file
  under `Contents/Resources/`.
- In this repo: `Codex.app/Contents/Resources/app.asar`.

Term: Asar Unpacked Payload (`app.asar.unpacked`)
- Definition: A companion directory containing files that are not stored inside the asar archive
  (commonly native Node addons and binaries).
- In this repo: `Codex.app/Contents/Resources/app.asar.unpacked/`.

Term: Native Node Addon (`.node`)
- Definition: A native binary module loaded by Node/Electron at runtime to access OS or C/C++
  functionality.
- In this repo: shipped primarily under `Contents/Resources/app.asar.unpacked/**/*.node` (and
  sometimes under `Contents/Resources/native/*.node`).
- See: `docs/M-11-native-components.md`.

Term: better-sqlite3 (SQLite binding)
- Definition: A Node native addon + JS wrapper used to access sqlite in-process from the Electron
  runtime.
- In this repo:
  - Native binary: `app.asar.unpacked/node_modules/better-sqlite3/build/Release/better_sqlite3.node`
  - Usage evidence: `require("better-sqlite3")` guarded in `codex_app_asar/.vite/build/main.js:37`.

Term: node-pty (PTY binding)
- Definition: A Node native addon used to create and interact with pseudoterminals for an
  integrated terminal UI.
- In this repo:
  - Native binaries: `app.asar.unpacked/node_modules/node-pty/**.node`
  - Usage evidence: `import("node-pty")` in `codex_app_asar/.vite/build/main.js:533`.

Term: PTY (Pseudoterminal)
- Definition: An OS primitive used by terminal emulators to provide an interactive shell/session
  abstraction with streamable input/output.

Term: Integrated Terminal (Desktop)
- Definition: An IDE-like terminal UI embedded in the desktop app that streams input/output to a
  PTY session hosted in the Desktop Shell.
- In this repo: implemented by a TerminalManager in `codex_app_asar/.vite/build/main.js:533` and
  driven by renderer message types documented in `docs/M-12-terminal-subsystem.md`.

Term: Terminal Session
- Definition: A long-lived PTY-backed shell session managed by the Desktop Shell and referenced by
  `sessionId`; may be associated with a `conversationId` for reattachment.
- In this repo: tracked in `sessions` and `sessionsByConversation` maps in
  `codex_app_asar/.vite/build/main.js:533`.

Term: Terminal Commands (Renderer -> Desktop Shell)
- Definition: Renderer-emitted messages that request terminal actions.
- In this repo (observed message types):
  - `terminal-create`, `terminal-attach`, `terminal-write`, `terminal-resize`, `terminal-close`
  (`codex_app_asar/.vite/build/main.js:533`).

Term: Terminal Events (Desktop Shell -> Renderer)
- Definition: Desktop Shell-emitted messages that represent terminal lifecycle and stream output.
- In this repo (observed message types):
  - `terminal-attached`, `terminal-init-log`, `terminal-data`, `terminal-exit`, `terminal-error`
  (`codex_app_asar/.vite/build/main.js:533`).

Term: Session Ownership (Terminal)
- Definition: A policy that binds a terminal session to a single owning window; commands from other
  windows are rejected.
- In this repo: enforced by TerminalManager with "Session owned by another window" errors
  (`codex_app_asar/.vite/build/main.js:533`).

Term: xterm-256color
- Definition: A `TERM` value used to configure terminal capabilities for PTY sessions on Unix-like
  platforms.
- In this repo: set via `TERM=xterm-256color` in the terminal environment builder
  (`codex_app_asar/.vite/build/main.js:534`).

Term: terminal_command (Host override)
- Definition: A host-configured override for which terminal command to spawn (instead of the
  platform-default shell).
- In this repo: passed into TerminalManager construction from `host.terminal_command`
  (`codex_app_asar/.vite/build/main.js:534`).

Term: Host (Execution Host)
- Definition: A configured execution environment the Desktop Shell can target for backend and
  terminal operations.
- In this repo: modeled as an object with `{id, display_name, kind, ...}` in the Desktop Shell
  bundle, and selected via the Hosts menu.
- Evidence: local host `kind:"local"` and SSH host `kind:"ssh"` (`codex_app_asar/.vite/build/main.js:35`,
  `codex_app_asar/.vite/build/main.js:427`).

Term: HostId
- Definition: A stable identifier for a host, used for routing, persistence scoping, and window
  association.
- In this repo: SSH hosts are namespaced with the `ssh:` prefix (`codex_app_asar/.vite/build/main.js:427`).

Term: HostKind
- Definition: A discriminator indicating how a host is implemented.
- In this repo (observed):
  - `local`
  - `ssh`

Term: HostConfig
- Definition: The configuration object the Desktop Shell uses to decide how to spawn the backend
  transport and (optionally) an interactive terminal for a host.
- In this repo (observed fields):
  - `id`, `display_name`, `kind`
  - `codex_cli_command` (optional; used to spawn the backend transport process)
  - `terminal_command` (optional; used by the integrated terminal)
  - `default_workspaces`
  (`codex_app_asar/.vite/build/main.js:427`, `codex_app_asar/.vite/build/main.js:530`).

Term: SSH Host (`kind:"ssh"`)
- Definition: A host whose backend is started on a remote machine and connected via an SSH stdio
  stream.
- In this repo: constructed by `YF(hostname)` with:
  - `id: "ssh:<hostname>"`
  - `codex_cli_command: ["ssh", "-o", "BatchMode=yes", "-o", "ConnectTimeout=10", hostname, <remoteCommand>]`
  - `terminal_command: ["ssh", hostname]`
  (`codex_app_asar/.vite/build/main.js:427`).

Term: codex_cli_command
- Definition: A command vector (`[executable, ...args]`) used by the Desktop Shell to spawn the
  app-server transport process for a host.
- In this repo: consumed by `resolveCliCommand()` (`codex_app_asar/.vite/build/main.js:530`).

Term: CODEX_INTERNAL_ORIGINATOR_OVERRIDE
- Definition: An environment variable used to label the originator of a codex process invocation.
- In this repo:
  - Local spawn: injected into the environment for the spawned codex process
    (`codex_app_asar/.vite/build/main.js:35`).
  - SSH spawn: included in the remote command builder (`codex_app_asar/.vite/build/main.js:427`).

Term: RUST_LOG
- Definition: A Rust logging configuration environment variable.
- In this repo: included in the SSH remote command builder for `codex app-server`
  (`codex_app_asar/.vite/build/main.js:427`).

Term: electron-liquid-glass (macOS window effect binding)
- Definition: A Node native addon used to apply macOS-specific window visual effects; treated as
  an optional capability.
- In this repo:
  - Native binaries: `app.asar.unpacked/node_modules/electron-liquid-glass/prebuilds/**.node`
  - Usage evidence: `import("electron-liquid-glass")` in `codex_app_asar/.vite/build/main.js:486`.

Term: Electron Helper App
- Definition: A helper process bundle shipped by Electron for renderer/GPU/plugin roles.
- In this repo: `Codex Helper*.app` under `Codex.app/Contents/Frameworks/`.

Term: Entrypoint Manifest (`package.json`)
- Definition: A manifest consumed by Electron/Node tooling that declares the application entrypoint
  (e.g., the `main` module) and build-time metadata.
- In this repo: `codex_app_asar/package.json` (extracted from `app.asar` for static inspection).

Term: Main Process Bundle
- Definition: The JavaScript bundle loaded as the Electron main process entrypoint.
- In this repo: `codex_app_asar/.vite/build/main.js` (as referenced by `package.json:main`).

Term: Preload Script / Preload Bundle
- Definition: The JavaScript bundle injected into renderer contexts to expose a controlled API
  surface (typically via IPC) to the webview/renderer.
- In this repo: `codex_app_asar/.vite/build/preload.js`.

Term: Renderer Bundle
- Definition: The JavaScript bundle loaded by the webview HTML entrypoint to bootstrap the UI.
- In this repo: `codex_app_asar/webview/assets/index-*.js` referenced from `webview/index.html`.

Term: Worker Bundle
- Definition: A Node-side bundle used for background work outside the main process event loop.
- In this repo: `codex_app_asar/.vite/build/worker.js`.

Term: Content Security Policy (CSP)
- Definition: A policy controlling which sources the renderer can load resources from (scripts,
  styles, network, etc.).
- In this repo: declared via `<meta http-equiv="Content-Security-Policy" ...>` in
  `codex_app_asar/webview/index.html`.

Term: Asar Integrity (ElectronAsarIntegrity)
- Definition: A hash manifest declared in `Info.plist` that pins the expected `Resources/app.asar`
  hash (defense-in-depth against tampering).
- Observability: `Codex.app/Contents/Info.plist` contains `ElectronAsarIntegrity` with `SHA256`.

Term: Embedded CLI (`codex`)
- Definition: A non-GUI executable shipped inside the app bundle to provide local services (e.g.,
  an app-server process) for the desktop app to spawn.
- In this repo: `Codex.app/Contents/Resources/codex`.

Term: Sparkle Public Key (SUPublicEDKey)
- Definition: The public key used to verify signed update feeds/binaries when using the Sparkle
  update framework.
- In this repo: `SUPublicEDKey` in `Info.plist`.

## Desktop Shell (Main Process)

Term: Desktop Shell (Electron Main Process)
- Definition: The privileged Electron process that boots the desktop runtime, owns window lifecycle,
  mediates OS capabilities, and orchestrates backend processes and IPC.
- In this repo: implemented by `codex_app_asar/.vite/build/main.js` (declared by
  `codex_app_asar/package.json:6`).

Term: CODEX_HOME
- Definition: The root directory for host-local Codex state (config, logs, databases, skills,
  instructions, etc.).
- In this repo: resolved in the desktop main-process bundle as
  `process.env.CODEX_HOME ?? <homedir>/.codex` (`codex_app_asar/.vite/build/main.js:35`).

Term: Global State File
- Definition: A desktop-owned JSON file storing host-scoped state under CODEX_HOME.
- In this repo: `.codex-global-state.json` under CODEX_HOME (`codex_app_asar/.vite/build/main.js:552`).

Term: ElectronAppServerConnection (`kse`)
- Definition: The Desktop Shell application service that supervises the backend transport process,
  enforces initialize-first lifecycle, classifies JSONL messages, and routes them between renderer
  windows and `codex app-server`.
- In this repo: `class kse` with logger label `ElectronAppServerConnection`
  (`codex_app_asar/.vite/build/main.js:527`).

Term: pendingRequests (renderer request correlation)
- Definition: A Desktop Shell correlation map that associates an in-flight renderer request id with
  its originating webContents and request metadata so the response can be routed back.
- In this repo: `pendingRequests=new Map` and populated by `handleClientRequest(...)`
  (`codex_app_asar/.vite/build/main.js:527`).

Term: internalResponseHandlers (desktop internal request correlation)
- Definition: A Desktop Shell correlation map for requests initiated by the Desktop Shell itself
  (as opposed to the renderer), with a fixed timeout and resolve/reject callbacks.
- In this repo: `internalResponseHandlers=new Map` and used by `sendInternalRequest(...)`
  (`codex_app_asar/.vite/build/main.js:527`).

Term: statsig_default_enable_features
- Definition: A shared object key used by the Desktop Shell as an input to inject default feature
  flags into `thread/start` parameters.
- In this repo: read via `sharedObjectRepository.get("statsig_default_enable_features")`
  in `startThread(...)` (`codex_app_asar/.vite/build/main.js:527`).

Term: features.* (config prefix)
- Definition: A config namespace prefix used when injecting feature flags into app-server request
  params.
- In this repo: `Nw="features."` and helper `cG/uG` that prefixes keys unless already prefixed
  (`codex_app_asar/.vite/build/main.js:31`).

Term: Ephemeral Thread
- Definition: A thread whose notifications are temporarily suppressed in the UI by the Desktop
  Shell (policy implemented client-side).
- In this repo: `pendingEphemeralThreadStarts`, `ephemeralThreadTimeouts`, and suppression logic in
  `handleIncomingLine` around `thread/started` (`codex_app_asar/.vite/build/main.js:527`,
  `codex_app_asar/.vite/build/main.js:528`).

Term: automation_runs (desktop projection)
- Definition: A desktop-owned sqlite table used as a read model for automation/inbox UX, updated in
  response to selected backend protocol outcomes.
- In this repo: migration creates `automation_runs` and helper update functions (`DH`, `PE`, `$U`,
  `RH`) operate on it (`codex_app_asar/.vite/build/main.js:51`, `codex_app_asar/.vite/build/main.js:69`).

## Worker Subsystem (Node Worker Threads)

Term: workerId
- Definition: A string identifying the role executed by the shared worker bundle.
- In this repo: supplied via `workerData.workerId` when the Desktop Shell spawns `worker.js`, and
  read by the worker entrypoint at startup.
  (`codex_app_asar/.vite/build/main.js:515`, `codex_app_asar/.vite/build/worker.js:303`)

Term: Worker IPC Channels (codex_desktop:worker:<id>:from-view / :for-view)
- Definition: A per-worker IPC channel pair used by the renderer to send worker-bus messages to
  the Desktop Shell and receive responses/events back.
- In this repo:
  - Desktop Shell channel builders `d5(id)` / `f5(id)` (`codex_app_asar/.vite/build/main.js:486`)
  - Preload bridge helpers `w(id)` / `_(id)` (`codex_app_asar/.vite/build/preload.js:1`)

Term: worker-request / worker-request-cancel
- Definition: Worker-bus command message types for executing and canceling background requests.
- In this repo:
  - Routed from renderer to Desktop Shell worker bus (`codex_app_asar/.vite/build/main.js:515`)
  - Handled by the worker entrypoint over `parentPort.on("message", ...)`
    (`codex_app_asar/.vite/build/worker.js:303`)

Term: worker-response / worker-event
- Definition: Worker-bus message types emitted by a worker thread:
  - `worker-response` is correlated to a request id and routed back to the requesting window.
  - `worker-event` is broadcast-style and delivered to subscribed windows.
- In this repo:
  - Emitted in the worker bundle (`codex_app_asar/.vite/build/worker.js:301`)
  - Routed by the Desktop Shell (`codex_app_asar/.vite/build/main.js:515`)

Term: worker-sentry-user-update
- Definition: A worker-bus message used to propagate the current auth user identity into the
  worker thread for observability attribution.
- In this repo:
  - Sent by the Desktop Shell after worker creation when user info is available
    (`codex_app_asar/.vite/build/main.js:515`)
  - Handled by the worker entrypoint (`codex_app_asar/.vite/build/worker.js:303`)

## Git Integration (git worker)

Term: git worker (workerId "git")
- Definition: The worker role that implements Git-related repository introspection/mutation APIs.
- In this repo: the worker role router only constructs a git handler for `workerId: "git"`
  (`codex_app_asar/.vite/build/worker.js:301`).

Term: Git worker method (method union)
- Definition: A string discriminator selecting which Git operation to perform in the worker.
- In this repo: dispatched via `switch(t.method){case ...}` in the git handler
  (`codex_app_asar/.vite/build/worker.js:301`).

Term: Git worker result envelope (ok/error)
- Definition: A tagged union used as `response.result` for git worker replies:
  - `ok`: `{ type: "ok", value: ... }`
  - `error`: `{ type: "error", error: { message } }`
- In this repo: helper constructors `Oe` and `xa` (`codex_app_asar/.vite/build/worker.js:56`).

Term: git-repo-changed
- Definition: A worker event type indicating a repository change, parameterized by `changeType`.
- In this repo: emitted by `class l8` as `worker-event` with `changeType` values `head`,
  `remote-refs`, `synced-branch` (`codex_app_asar/.vite/build/worker.js:301`).

Term: create-worktree-stream
- Definition: A worker event type used as a log/progress stream during `create-worktree`.
- In this repo: emitted as `worker-event` with fields `streamId`, `stream`, `data`
  (`codex_app_asar/.vite/build/worker.js:301`).

Term: stable-metadata (git worker method)
- Definition: A git worker method that resolves stable repo identity (root + commonDir) and
  initializes watchers for repo change events.
- In this repo: `handleResolveStableMetadata` returns `{ commonDir, root }` and calls
  `ensureWatching(...)` (`codex_app_asar/.vite/build/worker.js:301`).

## Local State and Configuration (CODEX_HOME)

Term: Host-Scoped Global State File
- Definition: The on-disk global state file used by the Desktop Shell for a specific host context.
- Policy: for non-local hosts, the Desktop Shell inserts an 8-character hash into the filename
  before the extension to avoid collisions within a single CODEX_HOME.
- In this repo: hash insertion logic is implemented by `OK` / `NK` / `kK` / `MK` and used by `qF`
  (`codex_app_asar/.vite/build/main.js:427`).

Term: HostId Hash Suffix (8 chars)
- Definition: The suffix used to derive per-host filenames under CODEX_HOME.
- In this repo: `NK(hostId)` computes `sha256(hostId)` -> base64 -> base64url -> last 8 chars
  (`codex_app_asar/.vite/build/main.js:427`).

Term: SQLite Store
- Definition: A local sqlite database used by the Desktop Shell for structured operational state.
- In this repo: `${CODEX_HOME}/sqlite/{codex.db|codex-dev.db}` derived by `_H()` and created on
  demand (`codex_app_asar/.vite/build/main.js:37`).

Term: Automations Directory
- Definition: The CODEX_HOME subdirectory used to store per-automation on-disk configuration.
- In this repo: `${CODEX_HOME}/automations/` (`codex_app_asar/.vite/build/main.js:286`).

Term: Automation TOML
- Definition: The on-disk TOML file containing an automation definition.
- In this repo: `${CODEX_HOME}/automations/<id>/automation.toml` derived by `GE()`/`tF()`/`nF()`
  (`codex_app_asar/.vite/build/main.js:286`).

Term: Desktop IPC Channels (`codex_desktop:*`)
- Definition: The published channel names used for renderer <-> main process messaging.
- In this repo:
  - `codex_desktop:message-from-view` (inbound) (`codex_app_asar/.vite/build/main.js:486`)
  - `codex_desktop:message-for-view` (outbound) (`codex_app_asar/.vite/build/main.js:486`)

Term: Trusted IPC Sender
- Definition: A policy check used by the Desktop Shell to ensure only trusted renderer frames
  can invoke privileged IPC handlers.
- In this repo: `Hi=e=>zt.isTrustedIpcSender(e.sender,e.senderFrame??null)` (`codex_app_asar/.vite/build/main.js:552`).

## Desktop Internal Messaging (Electron Message Protocol)

Term: Electron Message Protocol (Desktop Internal)
- Definition: A `type`-discriminated message protocol used between the renderer UI and the Desktop
  Shell for privileged operations and UI state/event delivery.
- In this repo: implemented by the Desktop Shell message handler `switch(r){case ...}` and carried
  over `codex_desktop:message-from-view` / `codex_desktop:message-for-view`.
- See: `docs/M-14-electron-message-protocol.md`.

Term: Message Type (type discriminator)
- Definition: A string field `type` that determines how a message payload is interpreted and
  routed.
- In this repo: `const { type: r } = n; switch(r){ ... }` in `codex_app_asar/.vite/build/main.js:533`.

Term: electron-message-handler
- Definition: The Desktop Shell component responsible for routing renderer-originated `type`-based
  messages to subsystems (terminal, hosts, notifications, overlays, etc.).
- In this repo: logger name `Et(\"electron-message-handler\")` and handler class `Sue`
  (`codex_app_asar/.vite/build/main.js:533`).

Term: message-from-view / message-for-view
- Definition: The pair of IPC channels carrying desktop-internal messages:
  - inbound renderer -> main (`message-from-view`)
  - outbound main -> renderer (`message-for-view`)
- In this repo:
  - `codex_desktop:message-from-view` and `codex_desktop:message-for-view` constants
    (`codex_app_asar/.vite/build/main.js:486`).

Term: MessageEvent Bridge
- Definition: A translation from Desktop Shell outbound IPC into browser-native `MessageEvent`
  delivery so renderer code can consume messages without Electron IPC APIs.
- In this repo: preload dispatches `new MessageEvent(\"message\", { data })`
  (`codex_app_asar/.vite/build/preload.js:1`).

Term: mcp-request / mcp-notification / mcp-response (Internal Envelopes)
- Definition: Desktop-internal message types used to forward app-server JSON-RPC-like messages
  between the Desktop Shell and renderer windows.
- In this repo, payload shapes are direction-dependent:
  - Desktop Shell -> renderer windows (backend traffic forwarded to UI):
    - `mcp-request`: `{type:\"mcp-request\", request: <JSON-RPC request>}`
    - `mcp-notification`: `{type:\"mcp-notification\", method: string, params: any}`
    - `mcp-response`: `{type:\"mcp-response\", message: <JSON-RPC response|error>}`
    (`codex_app_asar/.vite/build/main.js:528`).
  - Renderer window -> Desktop Shell (client traffic forwarded to backend):
    - `mcp-request`: `{type:\"mcp-request\", request: <JSON-RPC request>}`
    - `mcp-notification`: `{type:\"mcp-notification\", request: <JSON-RPC notification>}`
    - `mcp-response`: `{type:\"mcp-response\", response: <JSON-RPC response>}`
    (`codex_app_asar/.vite/build/main.js:533`).

## Renderer Bridge (Preload / ACL)

Term: Preload Script
- Definition: A JavaScript bundle injected into a renderer context before any web code runs, used
  to expose a controlled API surface to the renderer when `contextIsolation` is enabled.
- In this repo: `codex_app_asar/.vite/build/preload.js` (configured as BrowserWindow `preload` in
  `codex_app_asar/.vite/build/main.js:552`).

Term: contextIsolation
- Definition: An Electron webPreferences flag that isolates the preload world from the renderer
  world; the renderer cannot directly reach Node/Electron globals unless explicitly bridged.
- In this repo: `contextIsolation: true` in BrowserWindow webPreferences (`codex_app_asar/.vite/build/main.js:552`).

Term: nodeIntegration
- Definition: An Electron webPreferences flag that controls whether the renderer has direct access
  to Node.js APIs.
- In this repo: `nodeIntegration: false` in BrowserWindow webPreferences (`codex_app_asar/.vite/build/main.js:552`).

Term: contextBridge
- Definition: The Electron API used by the preload script to expose selected values into the
  renderer world.
- In this repo: used by `preload.js` to expose `codexWindowType` and `electronBridge`
  (`codex_app_asar/.vite/build/preload.js:1`).

Term: codexWindowType
- Definition: A renderer global indicating the runtime window type (used by UI code to branch by
  environment).
- In this repo: exposed as `"electron"` (`codex_app_asar/.vite/build/preload.js:1`).

Term: electronBridge
- Definition: The published renderer-facing API surface exposed by preload to request privileged
  operations from the Desktop Shell.
- In this repo: exposed as `window.electronBridge = { ... }` via `contextBridge`
  (`codex_app_asar/.vite/build/preload.js:1`).

Term: Invoke IPC (async)
- Definition: Electron IPC request/response used for async operations (`ipcRenderer.invoke` /
  `ipcMain.handle`).
- In this repo: used by preload for `codex_desktop:message-from-view`, context menu, worker
  messages, etc. (`codex_app_asar/.vite/build/preload.js:1`).

Term: Sync IPC (sendSync)
- Definition: Electron synchronous IPC used to fetch values during preload initialization.
- In this repo: used to fetch Sentry init options and build flavor once at load time
  (`codex_app_asar/.vite/build/preload.js:1`).

Term: Message-for-view bridge
- Definition: A translation from Desktop Shell outbound IPC into a browser-native `MessageEvent`
  stream so the renderer can consume messages without Electron internals.
- In this repo: `ipcRenderer.on("codex_desktop:message-for-view", ...)` -> `window.dispatchEvent(new MessageEvent("message", {data}))`
  (`codex_app_asar/.vite/build/preload.js:1`).

## Renderer UI (Webview)

Term: Webview / Renderer UI
- Definition: The client-side UI bundle loaded into an Electron renderer webContents (HTML/CSS/JS).
- In this repo: `codex_app_asar/webview/` with `index.html` and `assets/*`.

Term: Renderer Entrypoint (`webview/index.html`)
- Definition: The HTML file that boots the renderer web application and carries the CSP policy.
- In this repo: `codex_app_asar/webview/index.html`.

Term: Renderer Root Element (`#root`)
- Definition: The DOM element used as the mounting point for the UI application.
- In this repo: `<div id="root"></div>` in `codex_app_asar/webview/index.html:14`.

Term: connect-src allowlist
- Definition: The CSP directive controlling which origins the renderer may connect to (fetch/XHR,
  websockets, etc.).
- In this repo: `connect-src 'self' https://ab.chatgpt.com` (`codex_app_asar/webview/index.html:11`).

Term: Feature Flagging Endpoint (ab.chatgpt.com / Statsig)
- Definition: A remote endpoint used by the renderer to fetch feature/experiment configuration.
- In this repo: `https://ab.chatgpt.com/v1` string present in the main renderer bundle
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2853`).

## Local Backend (codex-cli / app-server)

Term: codex-cli (Embedded CLI)
- Definition: A standalone command-line executable shipped inside the app bundle to provide local
  backend capabilities to the Desktop app.
- In this repo: `Codex.app/Contents/Resources/codex` (also mirrored as `codex/codex`).

Term: app-server (CLI subcommand)
- Definition: A codex-cli mode intended to run as a long-lived backend process for first-party
  clients and related tooling.
- In this repo: `codex app-server` subcommand (see `codex --help` / `codex app-server --help`).

Term: Published Language (Protocol Contract)
- Definition: A protocol treated as a stable integration contract between bounded contexts,
  typically documented and versioned separately from internal implementation details.
- In this repo: the "app-server protocol" is designed to be generated as JSON Schema and
  TypeScript bindings (see `codex app-server generate-json-schema` and `generate-ts`).

Term: JSONL (Newline-delimited JSON)
- Definition: A streaming transport encoding where each message is a standalone JSON object
  delimited by a newline.
- In this repo: `codex app-server` protocol uses bidirectional JSONL over stdio.
- Source: `codex/codex-rs/app-server/README.md:22`.

Term: JSON-RPC (Header Omitted)
- Definition: JSON-RPC 2.0 request/response/notification semantics where the usual
  `"jsonrpc":"2.0"` field is intentionally omitted from on-the-wire messages.
- In this repo: stated in `codex/codex-rs/app-server/README.md:22` and reflected in the generated
  envelope schema which does not require a `"jsonrpc"` property.
- See: `docs/_generated/app-server-schema/JSONRPCRequest.json`.

Term: JSON-RPC Envelope (Request/Response/Notification/Error)
- Definition: The shared message shapes used on the wire: request (`id`,`method`,`params?`),
  notification (`method`,`params?`), response (`id`,`result`), and error (`id`,`error`).
- In this repo: `docs/_generated/app-server-schema/JSONRPCRequest.json`,
  `docs/_generated/app-server-schema/JSONRPCResponse.json`,
  `docs/_generated/app-server-schema/JSONRPCNotification.json`,
  `docs/_generated/app-server-schema/JSONRPCError.json`.

Term: initialize (Handshake Request)
- Definition: The required first request a client must send to establish a session and provide
  client metadata (`clientInfo`) before invoking other methods.
- In this repo: method variant in `docs/_generated/app-server-schema/ClientRequest.json` and
  lifecycle requirement in `codex/codex-rs/app-server/README.md:45`.

Term: initialized (Handshake Notification)
- Definition: The client-emitted notification acknowledging completion of initialization after
  `initialize`.
- In this repo: `docs/_generated/app-server-schema/ClientNotification.json` and described in
  `codex/codex-rs/app-server/README.md:45`.

Term: clientInfo
- Definition: Client-provided metadata (`name`, `title`, `version`) sent during `initialize` to
  identify the integrating client.
- Notes: `clientInfo.name` is used for client identification in compliance logs.
- Source: `codex/codex-rs/app-server/README.md:55` and `codex/codex-rs/app-server/README.md:57`.

Term: Thread / Turn / Item
- Definition: The three core primitives in the app-server published language representing a
  conversation (Thread), one user->agent cycle (Turn), and streaming/persisted sub-units within a
  turn (Item).
- Source: `codex/codex-rs/app-server/README.md:37`.

Term: ClientRequest / ServerNotification / ServerRequest
- Definition: The three method unions that define the client->server request surface, server->client
  notification surface, and server->client request surface.
- In this repo: `docs/_generated/app-server-schema/ClientRequest.json`,
  `docs/_generated/app-server-schema/ServerNotification.json`,
  `docs/_generated/app-server-schema/ServerRequest.json`.

Term: Approval Request (Human-in-the-loop)
- Definition: A server-initiated request that requires an explicit user decision (approve/deny)
  before executing or finalizing a side effect (e.g., command execution, file changes, patch apply).
- In this repo: modeled as server->client requests in `docs/_generated/app-server-schema/ServerRequest.json`
  with dedicated params/response schemas (e.g., `CommandExecutionRequestApprovalParams.json`).

Term: Approval Decision (decision union)
- Definition: The method-specific response payload a client returns as JSON-RPC `result` for an
  approval request. Different approval methods use different decision unions.
- In this repo:
  - `CommandExecutionRequestApprovalResponse.json` (`accept`, `acceptForSession`, `decline`, `cancel`,
    and execpolicy amendment object)
  - `FileChangeRequestApprovalResponse.json` (`accept`, `acceptForSession`, `decline`, `cancel`)
  - `ExecCommandApprovalResponse.json` / `ApplyPatchApprovalResponse.json` (legacy `ReviewDecision`)

Term: analytics-default-enabled
- Definition: A first-party hosting flag that changes the default analytics behavior for app-server
  while preserving user opt-out via config.
- In this repo: `codex app-server --help` documents `--analytics-default-enabled`, and the Desktop
  Shell spawns the backend with this flag (`codex_app_asar/.vite/build/main.js:530`).

## Updates and Observability

Term: Sparkle (Auto-Update Framework)
- Definition: A macOS auto-update framework used by desktop applications to check/download/install
  updates from an appcast feed.
- In this repo: shipped as `Codex.app/Contents/Frameworks/Sparkle.framework` and integrated via a
  native addon.

Term: Sparkle Feed URL (Appcast)
- Definition: The configured appcast feed URL used by Sparkle to discover updates.
- In this repo: stored as `codexSparkleFeedUrl` in `codex_app_asar/package.json:81` and resolved at
  runtime by the Desktop Shell via `KE("codexSparkleFeedUrl")` (`codex_app_asar/.vite/build/main.js:527`).

Term: sparkle.node (Native Addon)
- Definition: A native Node addon used by the Desktop Shell to bridge into Sparkle functionality.
- In this repo: shipped at `Codex.app/Contents/Resources/native/sparkle.node` and also present under
  `Resources/app.asar.unpacked/native/sparkle.node` (see `docs/M-03-asar-and-entrypoints.md`).

Term: Sentry DSN
- Definition: The Sentry project DSN used to send error reports.
- In this repo: embedded in the Desktop Shell bundle (`codex_app_asar/.vite/build/main.js:31`).

Term: Sentry Renderer ID Header
- Definition: A header key used to correlate renderer-originated events with a renderer identity.
- In this repo: `sentry-electron-renderer-id` constant in the Desktop Shell bundle
  (`codex_app_asar/.vite/build/main.js:512`).

Term: Telemetry Intake
- Definition: A first-party HTTPS endpoint used by the Desktop Shell to send telemetry/log batches.
- In this repo: `https://chat.openai.com/ces/v1/telemetry/intake` (`codex_app_asar/.vite/build/main.js:363`).

Term: ddforward (Datadog-compatible forwarding)
- Definition: A query parameter used to forward telemetry payloads to a Datadog logs path such as
  `/api/v2/logs` with Datadog query parameters (ddsource, dd-api-key, etc.).
- In this repo: constructed in the Desktop Shell bundle (`codex_app_asar/.vite/build/main.js:364`).
