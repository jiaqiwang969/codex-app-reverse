# `config/value/write` + `config/batchWrite` (Persisting user config.toml)

Codex Desktop persists a subset of settings by calling into the open-source `codex app-server`
config write APIs, rather than writing TOML itself. This is the "write side" counterpart to
`config/read` (see `docs/37-config-read-and-requirements-bridge.md`).

This is a direct coupling point between the Electron renderer UX and `codex`'s layered config
system, because the GUI writes end up in `$CODEX_HOME/config.toml` and then feed subsequent
`thread/start` execution.

## Renderer: AppServerManager Config Write Methods

Renderer-side helper methods are defined on the app-server client/manager:

- `writeConfigValue(params)` -> JSON-RPC `config/value/write`
- `batchWriteConfigValue(params)` -> JSON-RPC `config/batchWrite`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`writeConfigValue`, `batchWriteConfigValue`)

### Example: default model + reasoning effort

The renderer persists the user's default model settings by issuing a batch write:

- keyPath `model` (mergeStrategy `upsert`)
- keyPath `model_reasoning_effort` (mergeStrategy `upsert`)
- `filePath: null`, `expectedVersion: null` (defaults to user config layer)

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`setDefaultModelConfig`)

### Example: MCP server enable/disable toggle

The MCP settings UI toggles a server via a single-value write:

- keyPath: ``mcp_servers.${key}.enabled``
- value: boolean
- mergeStrategy: `upsert`
- filePath: `null`, expectedVersion: `null`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2294` (`useUpdateMcpServerEnabled`)

### Example: personality writes with optimistic concurrency

Personality selection is persisted with `expectedVersion`/`filePath` coming from a
`configWriteTarget` object (so the UI can avoid lost updates):

- keyPath `model_personality`
- mergeStrategy `upsert`
- filePath + expectedVersion: derived from the latest `config/read` state

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2500` (writes `model_personality`)

## Protocol Shapes (Generated JSON Schema)

### `config/value/write`

Params schema:
- `docs/_generated/app-server-schema/v2/ConfigValueWriteParams.json`

Key fields:
- `keyPath: string`
- `value: any` (null clears the path)
- `mergeStrategy: "replace" | "upsert"`
- `expectedVersion?: string | null`
- `filePath?: string | null` (defaults to user `config.toml` when omitted)

### `config/batchWrite`

Params schema:
- `docs/_generated/app-server-schema/v2/ConfigBatchWriteParams.json`

Key fields:
- `edits: Array<{ keyPath, value, mergeStrategy }>`
- `expectedVersion?: string | null`
- `filePath?: string | null`

### Write response

Response schema:
- `docs/_generated/app-server-schema/v2/ConfigWriteResponse.json`

Key fields:
- `status: "ok" | "okOverridden"` (server detected that a higher-precedence layer overrides the write)
- `version: string` (new user-layer version)
- `filePath: string` (canonical path to the config file that was written)
- `overriddenMetadata?: { effectiveValue, message, overridingLayer } | null`

## Open-Source Implementation (`codex`)

### App-server request handlers

`codex app-server` exposes config writes via `ConfigApi`, which forwards to
`codex_core::config::ConfigService`:

- `ConfigApi::write_value` implements `config/value/write`
- `ConfigApi::batch_write` implements `config/batchWrite`

Anchor:
- `codex/codex-rs/app-server/src/config_api.rs:66` (`write_value`)
- `codex/codex-rs/app-server/src/config_api.rs:74` (`batch_write`)

### Core write semantics (safety + concurrency)

In `ConfigService::apply_edits`, the backend enforces key invariants that the desktop relies on:

- Writes are restricted to the user config layer: provided `filePath` must match
  `$CODEX_HOME/config.toml` (other layers are treated as read-only).
- `expectedVersion` implements optimistic concurrency; mismatch yields a
  `ConfigVersionConflict` write error.
- `mergeStrategy`:
  - `upsert` merges tables when both existing and new values are tables
  - otherwise the value is replaced (or the path cleared when `value` is null)
- The service computes `overriddenMetadata` and sets `status = okOverridden` when a
  higher-precedence config layer changes the effective value after the write.

Anchors:
- `codex/codex-rs/core/src/config/mod.rs:98` (`CONFIG_TOML_FILE = "config.toml"`)
- `codex/codex-rs/core/src/config/service.rs:205` (`write_value`)
- `codex/codex-rs/core/src/config/service.rs:249` (enforces writes only to user config file)
- `codex/codex-rs/core/src/config/service.rs:275` (expectedVersion conflict check)
- `codex/codex-rs/core/src/config/service.rs:352` (returns `ok` vs `okOverridden`)

## Related: `configWarning` notifications

Separately from write responses, the app-server can emit `configWarning` notifications (e.g., when
config parsing/validation fails and defaults are used). These are buffered until initialization
and then flushed to the client.

Anchors:
- `codex/codex-rs/app-server/src/message_processor.rs:271` (flushes queued config warnings after `initialize`)
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (renderer handles `case "configWarning": ...` by showing a toaster)
