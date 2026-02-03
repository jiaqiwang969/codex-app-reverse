# MCP Server Refresh API (`config/mcpServer/reload`)

The app-server protocol includes a dedicated method to refresh MCP server connections for
currently loaded threads:

- `config/mcpServer/reload`

This exists because changing `mcp_servers.*` on disk does not automatically rebuild the in-memory
`McpConnectionManager` for threads that are already running.

Even if the desktop UI does not appear to call this method, it is part of the end-to-end MCP
architecture exposed by `codex app-server`.

## Protocol Surface

Method:
- `config/mcpServer/reload` (no params, returns `{}`)

Anchor (method string mapping in protocol):
- `codex/codex-rs/app-server-protocol/src/protocol/common.rs:274` (`McpServerRefresh => "config/mcpServer/reload"`)

Open-source README mentions this use case explicitly:
- `codex/codex-rs/app-server/README.md:100` (reload MCP server config from disk and queue refresh for loaded threads)

## Open-Source App-Server Handler (`codex`)

The request dispatcher routes:

- `ClientRequest::McpServerRefresh` -> `mcp_server_refresh(...)`

Anchors:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:518` (`ClientRequest::McpServerRefresh`)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:3020` (`mcp_server_refresh`)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:3029` (serializes `mcp_servers`)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:3042` (serializes `mcp_oauth_credentials_store_mode`)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:3066` (`thread_manager.refresh_mcp_servers(refresh_config).await`)

Behavior (from code):
1. Load latest effective config.
2. Serialize current `config.mcp_servers` and `config.mcp_oauth_credentials_store_mode` into JSON.
3. Call offering-level `thread_manager.refresh_mcp_servers(...)` to broadcast an `Op::RefreshMcpServers`
   to each loaded thread (no-op for threads not currently in memory).
4. Return an empty response.

## Core Thread-Level Semantics (How Refresh Applies)

### Broadcast from ThreadManager

The thread manager iterates in-memory threads and submits:

- `Op::RefreshMcpServers { config: refresh_config }`

Anchor:
- `codex/codex-rs/core/src/thread_manager.rs:169` (`refresh_mcp_servers`)

### Session stores a pending refresh request

When the session receives `Op::RefreshMcpServers`, the handler records it as a pending refresh:

Anchor:
- `codex/codex-rs/core/src/codex.rs:2856` (`handlers::refresh_mcp_servers` sets `pending_mcp_server_refresh_config`)

### Refresh occurs on the next active turn

At the start of a turn/review, Codex checks for a pending refresh and, if present, rebuilds the
session's `McpConnectionManager` (initialize with updated server map and auth statuses).

Anchors:
- `codex/codex-rs/core/src/codex.rs:2347` (`refresh_mcp_servers_if_requested`)
- `codex/codex-rs/core/src/codex.rs:2690` (invokes refresh before spawning the main task for a user turn)
- `codex/codex-rs/core/src/codex.rs:3112` (invokes refresh before running review)

## Desktop Bundle Status (Observed)

In this extracted desktop bundle, a string search did not find any direct usage of:

- `"config/mcpServer/reload"`

So, although the method exists in the protocol and open-source backend, the shipped desktop UI
may rely on:
- starting new threads after MCP config changes, or
- restarting the app-server, or
- accepting that MCP server changes apply only after resume/restart.
