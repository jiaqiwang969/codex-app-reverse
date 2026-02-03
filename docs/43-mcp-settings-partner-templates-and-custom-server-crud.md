# MCP Settings: Partner Templates + Custom Server CRUD (Writes to `mcp_servers.*`)

Codex Desktop contains an MCP settings UI that can:
- install a small set of "partner" MCP servers (pre-baked templates),
- add/update/remove custom MCP servers,
- enable/disable a server,
- start OAuth login for a server that reports `notLoggedIn`.

Most of these operations are implemented by writing keys under `mcp_servers.*` via the app-server
config write APIs (see `docs/40-config-write-merge-and-versioning.md`).

## Partner MCP Server Templates (Built Into the Renderer Bundle)

The MCP settings chunk defines a list of recommended servers (template configs) and writes them
under `mcp_servers.<id>`:

- Linear: streamable HTTP
  - `mcp_servers.linear = { url: "https://mcp.linear.app/mcp" }`
- Notion: streamable HTTP
  - `mcp_servers.notion = { url: "https://mcp.notion.com/mcp" }`
- Figma: streamable HTTP
  - `mcp_servers.figma = { url: "https://mcp.figma.com/mcp" }`
- Playwright: stdio (local process)
  - `mcp_servers.playwright = { command: "npx", args: ["@playwright/mcp@latest"] }`

Anchor:
- `codex_app_asar/webview/assets/mcp-settings-9_5v777Z.js:1` (constant `de=[{id:\"linear\"...config:{keyPath:\"mcp_servers.linear\",value:{url:\"https://mcp.linear.app/mcp\"}}}, ...]`)

## Custom MCP Server CRUD (Save / Uninstall)

### Save (create/update)

When the user saves a server, the UI writes the full object at:

- keyPath: `mcp_servers.<name>`
- value: an object derived from the form state (stdio or streamable_http fields)
- mergeStrategy: `"replace"`
- filePath + expectedVersion: taken from the "user config write target" (optimistic concurrency)

Anchor:
- `codex_app_asar/webview/assets/mcp-settings-9_5v777Z.js:1`
  - `V=\`mcp_servers.${w}\`; ... edits:[{ keyPath:V, value:ee, mergeStrategy:\"replace\" }]`
  - error string: `Failed to save MCP server ...`

### Uninstall (remove)

Uninstall clears the server key by writing null:

- keyPath: `mcp_servers.<name>`
- value: `null`
- mergeStrategy: `"replace"`

Anchor:
- `codex_app_asar/webview/assets/mcp-settings-9_5v777Z.js:1`
  - `edits:[{ keyPath:w, value:null, mergeStrategy:\"replace\" }]`
  - error string: `Failed to uninstall MCP server ...`

### Config write target (filePath + expectedVersion)

The settings UI threads `filePath` and `expectedVersion` through to the config write calls, which
matches the backend's optimistic concurrency checks.

The renderer bundle contains helpers that resolve this write target from `config/read` results:

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2294` (`resolveUserConfigWriteTarget`, `resolveConfigWriteTarget`)

## Mapping To Open-Source `codex` Config Types

The values written under `mcp_servers.<name>` are shaped to match the open-source config schema,
which uses a flattened transport config:

- streamable HTTP fields: `url`, `http_headers`, `env_http_headers`, `bearer_token_env_var`, ...
- stdio fields: `command`, `args`, `env`, `env_vars`, `cwd`, ...
- shared fields: `enabled`, `enabled_tools`, `disabled_tools`, `scopes`, ...

Anchors:
- `codex/codex-rs/core/src/config/types.rs:36` (`McpServerConfig` and deserialization from `RawMcpServerConfig`)
- `codex/codex-rs/core/src/config/types.rs:79` (`RawMcpServerConfig` fields like `command`, `args`, `url`, `http_headers`, `env_http_headers`)

## Related Runtime Behavior

- After changes, the UI invalidates the MCP status query and re-runs `mcpServerStatus/list` to
  re-enumerate tools/resources/auth status (see `docs/42-mcp-server-status-list-and-snapshot.md`).
- This desktop bundle contains `mcpServerStatus/list` and `mcpServer/oauth/login` calls, but a
  string search did not find any usage of `config/mcpServer/reload` (which exists in the protocol
  as the "refresh MCP servers for loaded threads" method). If the desktop never calls it, running
  threads may not refresh their MCP connection manager until they are restarted/resumed.

