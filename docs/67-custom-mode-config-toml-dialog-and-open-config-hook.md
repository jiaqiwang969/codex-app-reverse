# Custom Mode: `config.toml` Dialog + `open-config-toml` Hook

This note captures how the Desktop renderer explains **custom agent mode** (approval + sandbox
policies driven by `config.toml`), and the two “help” actions surfaced in the UI:

- an external docs link (`CODEX_CONFIG_BASIC_URL`)
- an `open-config-toml` action intended to open the local config file

## Renderer: `CustomModeInfoDialog`

The renderer includes a dialog component:
- `CustomModeInfoDialog`

Key copy:
- “Custom mode applies the approval and sandbox policies defined in your `config.toml` file.”
- “You can adjust those settings from the CLI or by editing the file directly.”
- “Any changes take effect the next time agent runs.”

Anchors:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2298` (`function CustomModeInfoDialog(...)`)

## External Docs Link

The dialog links to:
- `CODEX_CONFIG_BASIC_URL = "https://developers.openai.com/codex/config-basic"`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2298` (`CODEX_CONFIG_BASIC_URL`)

## `open-config-toml` Action (And Why It Fails In Electron)

The dialog’s `<link>config.toml</link>` is rendered as a button that dispatches:
- `messageBus.dispatchMessage("open-config-toml", {})`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2298` (`messageBus.dispatchMessage("open-config-toml" ...)`)

However, in this Electron DMG build, the main-process message handler groups `open-config-toml`
under “not implemented” editor actions and throws:
- `Error("\"open-config-toml\" is not implemented in Electron.")`

Anchor:
- `codex_app_asar/.vite/build/main.js:533` (`case "open-config-toml": ... throw new Error(...)`)

See also:
- `docs/65-vscode-editor-actions-not-implemented-in-electron.md`

## Related Docs (Config Keys + Persistence)

Custom mode ultimately depends on the effective `codex` config keys (layered by `codex app-server`)
such as `approval_policy` and `sandbox_mode`:
- `docs/66-agent-modes-permissions-and-turn-start-overrides.md`
- `docs/40-config-write-merge-and-versioning.md`
- `docs/37-config-read-and-requirements-bridge.md`

