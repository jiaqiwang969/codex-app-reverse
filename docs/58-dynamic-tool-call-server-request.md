# Dynamic Tool Call (`item/tool/call`) - Protocol + OSS Implementation, Desktop Renderer Ignores It

The app-server protocol includes a generic **dynamic tool call** mechanism where the `codex`
backend can ask the client (Desktop/UI) to run a tool and return a string result.

In this Codex Desktop DMG build, the renderer bundle recognizes the request type but **does not
handle it**, implying that the shipped Desktop relies on other tool execution paths (notably MCP).

## Protocol: Server Request Shape

Server-initiated request:
- `method: "item/tool/call"`
- params:
  - `tool` (string)
  - `arguments` (arbitrary JSON)
  - `threadId`, `turnId`, `callId`

Schema:
- `docs/_generated/app-server-schema/DynamicToolCallParams.json`
- `docs/_generated/app-server-schema/DynamicToolCallResponse.json`

## Open-Source Implementation (What `codex` Expects A Client To Do)

In open-source `codex`:
- Dynamic tool usage is represented as an event:
  - `EventMsg::DynamicToolCallRequest(...)`
- The app-server bridges that to a server request (`item/tool/call`) and waits for the response.

Anchors:
- `codex/codex-rs/core/src/tools/handlers/dynamic.rs:90` (emits `DynamicToolCallRequest`)
- `codex/codex-rs/app-server/src/bespoke_event_handling.rs:328` (maps event -> server request)
- `codex/codex-rs/app-server/src/dynamic_tools.rs:1` (decodes `DynamicToolCallResponse`)
- `codex/codex-rs/app-server/tests/suite/v2/dynamic_tools.rs:188` (test expects the request)

## Desktop DMG Behavior (Renderer)

The renderer’s server-request mapping switch statement explicitly ignores:
- `case "item/tool/call": break;`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:157`

Implication:
- This desktop build is not wired to execute “dynamic tools” via client-side callbacks.
- Instead, tool execution is expected to happen inside `codex` itself (e.g., MCP tool calls surfaced
  as `mcpToolCall` items), or via other dedicated desktop IPC endpoints.

## Quick Repro Commands

```bash
# Show the renderer ignores the request method
rg -n 'item/tool/call' codex_app_asar/webview/assets/index-*.js

# Protocol schemas
sed -n '1,120p' docs/_generated/app-server-schema/DynamicToolCallParams.json
sed -n '1,80p'  docs/_generated/app-server-schema/DynamicToolCallResponse.json

# Open-source request path
rg -n 'DynamicToolCallRequest|DynamicToolCallParams|ServerRequestPayload::DynamicToolCall' codex/codex-rs -S | head
```

