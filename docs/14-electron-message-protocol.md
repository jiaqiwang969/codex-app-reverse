# Electron <-> Renderer Message Protocol (Not JSON-RPC)

Separately from the `codex app-server` JSON-RPC protocol, the desktop app defines an internal
message protocol between:
- Renderer (webview) -> preload -> main (`codex_desktop:message-from-view`)
- Main -> preload -> renderer (`codex_desktop:message-for-view` -> `window.postMessage` style)

The payloads are plain JS objects with a `type` discriminator.

## Renderer -> Main: Message Types (Observed)
Extracted by scanning the main bundle's `electron-message-handler` switch statement
(`codex_app_asar/.vite/build/main.js`, near the `electron-message-handler` logger name).

56 message types:
- Logs/telemetry: `log-message`, `set-telemetry-user`, `export-logs`
- App lifecycle: `ready`, `open-debug-window`, `install-app-update`, `codex-app-server-restart`
- Power/window: `power-save-blocker-set`, `electron-set-window-mode`, `electron-set-badge-count`,
  `electron-window-focus-request`
- Workspace management: `electron-add-new-workspace-root-option`,
  `electron-pick-workspace-root-option`, `electron-update-workspace-root-options`,
  `electron-rename-workspace-root-option`, `electron-set-active-workspace-root`,
  `electron-onboarding-skip-workspace`
- Inbox/archive: `inbox-items-create`, `inbox-item-set-read-state`, `archive-thread`,
  `unarchive-thread`, `thread-archived`, `thread-unarchived`
- Thread overlay: `open-thread-overlay`, `thread-overlay-set-always-on-top`,
  `thread-overlay-proxy-start-turn-request`, `thread-overlay-proxy-start-turn-response`,
  `thread-overlay-proxy-interrupt-request`, `thread-overlay-proxy-interrupt-response`
- Persisted UI state: `persisted-atom-sync-request`, `persisted-atom-update`,
  `persisted-atom-reset`
- Shared objects: `shared-object-subscribe`, `shared-object-unsubscribe`, `shared-object-set`
- Diff/preview: `show-diff`
- External: `open-in-browser`
- Fetch proxying: `fetch`, `cancel-fetch`, `fetch-stream`, `cancel-fetch-stream`
- Notifications: `desktop-notification-show`, `desktop-notification-hide`
- MCP bridge: `mcp-request`, `mcp-notification`, `mcp-response`
- SSH hosts: `electron-add-ssh-host`
- Terminal: `terminal-attach`, `terminal-write`, `terminal-resize`, `terminal-close`
- Thread streaming state: `thread-stream-state-changed`

## Notes
- This protocol is "desktop-internal" and distinct from the app-server JSON-RPC protocol.
- Some messages are pure UI actions (toggle panels, open overlays), while others proxy network
  (`fetch*`) and tool integrations (MCP, terminal).
- The shared-object mechanism also includes a main->renderer message `shared-object-updated`
  (see `docs/23-shared-objects-and-feature-overrides.md`).

## VSCode/Editor Actions (Not Implemented In This Electron Build)
The main-process handler explicitly throws for several VSCode/editor-oriented actions:
- `navigate-in-new-editor-tab`
- `open-vscode-command`
- `open-extension-settings`
- `open-keyboard-shortcuts`
- `open-config-toml`
- `show-settings`
- `install-wsl`

See: `docs/65-vscode-editor-actions-not-implemented-in-electron.md`.

## MCP Bridge Payload Shapes (Observed)
The desktop uses `mcp-*` as an internal envelope for app-server JSON-RPC messages:
- `mcp-request`: `{ type: "mcp-request", request: <JSON-RPC request> }`
- `mcp-notification`: `{ type: "mcp-notification", request: <JSON-RPC notification> }`
- `mcp-response`: `{ type: "mcp-response", response: <JSON-RPC response> }`

Source: `codex_app_asar/.vite/build/main.js:533`
