# M-00 Context Map (Incremental)

This file is a living context map for the `M-*` mirror set. It starts minimal and is extended as
we "re-walk" `docs/01-*.md`, `docs/02-*.md`, ... and validate artifacts in the workspace.

## Current Bounded Contexts (So Far)

- Distribution & Installation (macOS DMG)
  - Concern: how the product is packaged and delivered to a macOS user.
  - Primary artifacts: `Codex.dmg`, mounted volume layout, drag-install UX.

- Desktop Application Deployment Unit (Codex.app bundle)
  - Concern: the signed/notarized macOS application container that is executed by the OS.
  - Primary artifacts: `Codex.app/Contents/*` (Info.plist, executable, Resources, Frameworks).

- Electron Application Payload (asar + entrypoint manifest)
  - Concern: the packaged runtime code and assets consumed by Electron at startup.
  - Primary artifacts: `Contents/Resources/app.asar`, `Contents/Resources/app.asar.unpacked/`,
    extracted mirror `codex_app_asar/` for inspection.

- Native Runtime Integrations (Frameworks + .node addons)
  - Concern: platform-specific capabilities delivered via native macOS frameworks and Node addons
    (auto-update, sqlite persistence, PTY terminal, macOS UI effects).
  - Primary artifacts:
    - `Contents/Frameworks/*` (Sparkle, Electron Framework, helper apps, etc.)
    - `Contents/Resources/app.asar.unpacked/**/*.node`
    - `Contents/Resources/native/*.node` (additional native binaries, if present)

- Desktop Shell (Electron main process)
  - Concern: runtime orchestration/composition (window lifecycle, IPC routing, policy enforcement,
    spawning backend processes).
  - Primary artifacts: `codex_app_asar/.vite/build/main.js` (declared by `codex_app_asar/package.json:6`).

- Integrated Terminal (PTY Session Management)
  - Concern: hosting PTY-backed shell sessions in the Desktop Shell and streaming I/O to/from the
    renderer UI (IDE-like terminal).
  - Primary artifacts:
    - TerminalManager + message routing in `codex_app_asar/.vite/build/main.js:533`
    - PTY native addon under `Contents/Resources/app.asar.unpacked/node_modules/node-pty/**.node`

- Host Management and Remote Execution (SSH)
  - Concern: selecting an execution "host" (local or SSH) and using host configuration to decide
    how to spawn the backend transport and (optionally) an interactive terminal on that host.
  - Primary artifacts:
    - SSH host config constructor (`FK="ssh:"`, `kind:"ssh"`, `codex_cli_command`, `terminal_command`)
      in `codex_app_asar/.vite/build/main.js:427`
    - Backend spawn decision uses `hostConfig.codex_cli_command` when present
      (`codex_app_asar/.vite/build/main.js:530`)

- Local State and Configuration (CODEX_HOME)
  - Concern: host-local persistence root and derived storage layout (global state JSON, sqlite DB,
    automation TOML).
  - Primary artifacts: CODEX_HOME + storage path derivation in `codex_app_asar/.vite/build/main.js`
    (notably `:35`, `:37`, `:286`, `:427`, `:552`).

- Updates and Observability
  - Concern: cross-cutting update and telemetry integrations (Sparkle auto-update, Sentry error
    reporting, log/telemetry intake, feature flags).
  - Primary artifacts: Sparkle framework/addon in the app bundle and telemetry wiring in
    `codex_app_asar/.vite/build/main.js`, plus renderer CSP allowlists.

- Renderer Bridge (Preload / ACL)
  - Concern: the privilege boundary and translation layer between renderer UI and the Desktop Shell.
  - Primary artifacts: `codex_app_asar/.vite/build/preload.js` and the BrowserWindow webPreferences
    that load it (`codex_app_asar/.vite/build/main.js:552`).

- Desktop Internal Messaging (Electron Message Protocol)
  - Concern: the `type`-discriminated message protocol used between renderer and Desktop Shell for
    privileged operations, UI state sync, and nested protocol forwarding (e.g., `mcp-*` envelopes).
  - Primary artifacts:
    - `codex_app_asar/.vite/build/main.js:533` (message handler `switch(r){case ...}`)
    - `codex_app_asar/.vite/build/preload.js:1` (message-for-view -> `MessageEvent` translation)
    - `codex_app_asar/.vite/build/main.js:486` (IPC channel constants)

- Worker Subsystem (Node worker threads)
  - Concern: background processing outside the Desktop Shell event loop, routed by `workerId` and
    surfaced to the renderer over per-worker IPC channels.
  - Primary artifacts:
    - `codex_app_asar/.vite/build/worker.js` (worker entrypoint + worker roles)
    - Worker manager + per-worker bus in `codex_app_asar/.vite/build/main.js:515`
    - Worker IPC channels (`codex_desktop:worker:<id>:{from-view,for-view}`) in
      `codex_app_asar/.vite/build/main.js:486` and `codex_app_asar/.vite/build/preload.js:1`

- Git Integration (git worker role)
  - Concern: Git repository introspection/mutation and worktree lifecycle implemented as a worker
    role (`workerId: "git"`) with a request/response API and a small event stream.
  - Primary artifacts:
    - Method dispatch and policies in `codex_app_asar/.vite/build/worker.js:301`
    - Result envelope helpers `Oe` / `xa` in `codex_app_asar/.vite/build/worker.js:56`
    - Worker entrypoint loop in `codex_app_asar/.vite/build/worker.js:303`

- Renderer UI (Webview Client)
  - Concern: the user-facing UI implemented as a web application (HTML/CSS/JS) running in an
    Electron renderer webContents.
  - Primary artifacts: `codex_app_asar/webview/index.html` and `codex_app_asar/webview/assets/*`.

- Local Backend (codex-cli in app-server mode)
  - Concern: a local backend process hosted by the Desktop Shell that implements a stable protocol
    ("app-server") for first-party clients.
  - Primary artifacts: `Codex.app/Contents/Resources/codex` (mirrored as `codex/codex`) and the
    app-server contract tooling (`codex app-server generate-json-schema|generate-ts`).

- Approvals and Server-Initiated Requests (Human-in-the-loop)
  - Concern: server->client requests that require a user/UI decision or client-side work before
    the backend can proceed (approvals, tool elicitation/calls, token refresh).
  - Primary artifacts:
    - Published Language union: `docs/_generated/app-server-schema/ServerRequest.json`
    - Semantics: `codex/codex-rs/app-server/README.md:513`
    - Desktop Shell forwarding: `codex_app_asar/.vite/build/main.js:528` and `:533`

As additional layers are processed, this map will expand to include runtime contexts (Electron
Desktop Shell, App-Server, Host/SSH, Storage, Approvals, Workers, Updates/Telemetry, etc.).

## Relationships (Minimal, Confirmed)

- The Distribution & Installation context delivers the Desktop Application Deployment Unit as a
  concrete macOS `.app` bundle.
- The primary user-facing install workflow is the macOS "drag-install" pattern (app bundle copied
  into `/Applications`).
- The Desktop Application Deployment Unit is subject to macOS trust policies (code signing,
  hardened runtime, notarization) and declares OS-facing integration contracts (Info.plist, URL
  schemes, entitlements).
- The Desktop Application Deployment Unit packages the Electron Application Payload under
  `Contents/Resources/`, and the Electron launcher uses that payload to boot the runtime.
- The Electron Application Payload contains the Desktop Shell implementation (main process bundle),
  which becomes the privileged orchestrator once the app is launched.
- The Desktop Application Deployment Unit also packages native runtime dependencies under
  `Contents/Frameworks/` and `Contents/Resources/app.asar.unpacked/`; the Desktop Shell loads these
  native integrations to provide updates, sqlite, PTY terminals, and certain macOS UI effects.
- The Desktop Shell uses CODEX_HOME as a persistence boundary, storing global state JSON (host
  scoped), sqlite state, and automation TOML under that root.
- The Desktop Shell integrates with update and telemetry providers (Sparkle, Sentry, telemetry
  intake) and exposes limited hooks to the renderer (e.g., Sentry init options via preload).
- The Desktop Shell injects the Renderer Bridge (preload) into renderer contexts and relies on it
  as an anti-corruption layer to expose a narrow renderer-facing API while keeping Electron/Node
  APIs out of the renderer.
- The Renderer UI and Desktop Shell communicate over an internal Electron message protocol carried
  by `codex_desktop:message-from-view` and `codex_desktop:message-for-view`; payloads are plain
  objects with `type` discriminator and include nested forwarding envelopes such as `mcp-*`.
- The Desktop Shell hosts a Worker Subsystem using Node worker threads. The renderer uses a
  dedicated per-worker IPC channel family (`codex_desktop:worker:<id>:{from-view,for-view}`) to
  send worker requests and subscribe to worker events; responses are correlated back to the
  originating window.
- The Worker Subsystem currently exposes a `git` worker role with a stable method union (31 methods
  in this build) and emits repo change and worktree progress events (`git-repo-changed`,
  `create-worktree-stream`).
- The Renderer UI consumes the Renderer Bridge API for local privileged operations and is further
  constrained by a CSP that allowlists direct connections to `https://ab.chatgpt.com` (feature
  flags/experimentation).
- The Desktop Shell hosts an Integrated Terminal subsystem: the renderer issues `terminal-*`
  commands, and the Desktop Shell spawns/manages PTY sessions (node-pty) and streams output back as
  `terminal-*` events.
- The Desktop Shell supports multiple execution hosts. A HostConfig determines how the Desktop
  Shell spawns the backend transport:
  - local: spawn embedded `codex app-server`,
  - ssh: spawn `ssh ... 'bash -lc \"codex app-server\"'` and treat ssh stdio as the transport stream.
  SSH HostConfigs also provide a `terminal_command` (e.g., `["ssh", host]`) for integrated terminal
  sessions.
- The Desktop Shell hosts a Local Backend process by spawning the embedded `codex` executable in
  `app-server` mode (including first-party analytics-default policy via
  `--analytics-default-enabled`).
- The Local Backend exposes a Published Language ("app-server protocol") over stdio JSONL; the
  contract surface is machine-checkable via generated JSON Schema / TypeScript bindings
  (`docs/_generated/app-server-schema/**`, `docs/_generated/app-server-ts/**`).
- The Local Backend may initiate server->client requests (e.g., approvals) over the same protocol.
  The Desktop Shell forwards these as `mcp-request` to renderer windows and forwards the chosen
  response back to the backend.
- The Desktop Shell's backend connection layer is not a pure transport adapter: it also maintains
  desktop-owned projections (e.g., `automation_runs` in sqlite), caches auth tokens, and applies
  UI policies (ephemeral thread suppression) based on observed app-server messages.


## Diagram (High Level)

```mermaid
flowchart LR
  User((User))

  subgraph Dist["Distribution & Installation (macOS DMG)"]
    DMG["Codex.dmg (read-only UDZO)"]
    Vol["Mounted volume (/Volumes/...)"]
    AppsLink["Applications -> /Applications (symlink)"]
  end

  subgraph Deploy["Desktop Application Deployment Unit (Codex.app)"]
    App["Codex.app (signed + notarized)"]
    Asar["Resources/app.asar"]
    Unpacked["Resources/app.asar.unpacked/"]
  end

  OS["macOS Platform\n(Launch Services, Gatekeeper)"]

  subgraph Payload["Electron Application Payload (asar + entrypoints)"]
    PkgJson["package.json (main entry)"]
    Bundles[".vite/build/{main,preload,worker}.js"]
    Webview["webview/index.html + assets"]
    NativeAddons["native .node addons (unpacked)"]
  end

  subgraph Shell["Desktop Shell (Electron main process)"]
    Main["Main process bundle (main.js)"]
    IPC["IPC channels codex_desktop:*"]
    Trust["Trusted IPC sender gate"]
  end

  subgraph Storage["Local State and Configuration (CODEX_HOME)"]
    Home["CODEX_HOME (~/.codex)"]
    GS[".codex-global-state*.json"]
    DB["sqlite/{codex.db|codex-dev.db}"]
    Auto["automations/<id>/automation.toml"]
  end

  subgraph Obs["Updates and Observability"]
    Appcast["Sparkle appcast feed"]
    Sentry["Sentry (error reporting)"]
    Intake["Telemetry intake (ddforward -> /api/v2/logs)"]
  end

  subgraph Bridge["Renderer Bridge (Preload / ACL)"]
    Preload["preload.js (contextBridge)"]
    BridgeAPI["window.electronBridge (published API)"]
    MsgBridge["message-for-view -> window MessageEvent"]
  end

  subgraph UI["Renderer UI (Webview Client)"]
    HTML["webview/index.html (CSP)"]
    Bundle["assets/index-*.js + CSS"]
  end

  Flags["Feature Flags / Experiments\n(ab.chatgpt.com)"]

  subgraph Backend["Local Backend (codex-cli app-server)"]
    CLI["Resources/codex (codex-cli)"]
    Protocol["app-server protocol (contract tooling)"]
  end

  User -->|mount/open| DMG
  DMG --> Vol
  Vol --> App
  Vol --> AppsLink
  User -->|drag copy| App
  App -->|installed into| AppsDir["/Applications"]
  OS -->|validates/launches| App

  App --> Asar --> Payload
  App --> Unpacked --> Payload

  Payload --> Main
  Main --> IPC
  Main --> Trust
  Main --> Home
  Home --> GS
  Home --> DB
  Home --> Auto

  Main -->|auto-update| Appcast
  Main -->|error reports| Sentry
  Main -->|logs/telemetry| Intake

  Main -->|injects| Preload
  Preload --> BridgeAPI
  Preload --> MsgBridge
  Webview -->|calls| BridgeAPI
  MsgBridge -->|delivers| Webview

  HTML --> Bundle
  Bundle -->|connect-src allowlist| Flags

  Main -->|spawns| CLI
  CLI --> Protocol
```
