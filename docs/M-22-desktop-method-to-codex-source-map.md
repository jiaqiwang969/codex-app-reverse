# M-22 Desktop JSON-RPC Methods -> `codex` Source Map - DDD Requirements Mirror

This document mirrors `docs/22-desktop-method-to-codex-source-map.md` by treating the renderer-used
subset of the App-Server Published Language as an integration contract and mapping each `method`
to the server-side application service entrypoint in the open-source `codex/` implementation.

## Sources and traceability

Primary source notes:
- `docs/22-desktop-method-to-codex-source-map.md`

Upstream method inventory (renderer static scan):
- `docs/20-renderer-app-server-client.md` (renderer-referenced method set)
- Renderer bundle: `codex_app_asar/webview/assets/index-C4i7VkvA.js`

Downstream implementation anchors (open-source `codex`):
- App-Server runtime + typing gate: `codex/codex-rs/app-server/src/message_processor.rs:187`
- Core request router: `codex/codex-rs/app-server/src/codex_message_processor.rs:428`

Version alignment note (build-specific mapping):
- Embedded CLI version: `codex-cli 0.94.0-alpha.10` (`docs/07-cli-app-server.md:13`)
- Matching tag: `rust-v0.94.0-alpha.10` (use `git show rust-v0.94.0-alpha.10:<path>` to re-derive)

## Bounded context and purpose

Bounded contexts:
- Renderer UI (Webview Client)
- App-Server (Local Backend, `codex app-server`)

Purpose:
- Provide a traceability map from a Published Language operation (`method` string) to the
  concrete server-side handler that implements it in this version.
- Make the orchestration boundary explicit: which requests are handled by the App-Server boundary
  layer vs forwarded into the core Codex request processor.

DDD framing:
- The `method` union is a Published Language contract. This map is the downstream "implementation
  index" that links contract operations to application services inside the App-Server bounded
  context.
- The renderer is a downstream client that uses only a subset of the contract surface (see
  `docs/20-renderer-app-server-client.md`).

## Contract routing model (server-side)

Routing layers (observed):
- Boundary router: `MessageProcessor`
  - Converts raw JSON-RPC into typed `ClientRequest` (`codex/codex-rs/app-server/src/message_processor.rs:187`).
  - Enforces initialization gate (see `docs/M-21-codex-app-server-runtime-dispatch.md`).
  - Handles config-related methods directly (see rows for `config/*` in the map).
- Core router: `CodexMessageProcessor::process_request`
  - Dispatches most `ClientRequest` variants via a `match` over the enum.
  - `Initialize` must not reach this layer (it panics if it does):
    `codex/codex-rs/app-server/src/codex_message_processor.rs:430`.

## Method map (renderer-referenced subset)

This table is intentionally the same mapping artifact as `docs/22-desktop-method-to-codex-source-map.md`,
but read as a DDD integration matrix: contract operation -> dispatch site -> handler entrypoint.

Legend (same semantics as source):
- `variant`: inferred Rust enum variant under `codex_app_server_protocol::ClientRequest`
- `dispatch`: where the app-server routes that variant
- `handler_def`: where the concrete handler function is defined

| method | renderer_ref | variant | dispatch | handler | handler_def |
|---|---|---|---|---|---|
| initialize | codex_app_asar/webview/assets/index-C4i7VkvA.js:26 | Initialize | codex/codex-rs/app-server/src/message_processor.rs:218 | - | - |
| thread/start | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | ThreadStart | codex/codex-rs/app-server/src/codex_message_processor.rs:434 | thread_start | codex/codex-rs/app-server/src/codex_message_processor.rs:1603 |
| thread/resume | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | ThreadResume | codex/codex-rs/app-server/src/codex_message_processor.rs:437 | thread_resume | codex/codex-rs/app-server/src/codex_message_processor.rs:2297 |
| thread/archive | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | ThreadArchive | codex/codex-rs/app-server/src/codex_message_processor.rs:443 | thread_archive | codex/codex-rs/app-server/src/codex_message_processor.rs:1787 |
| thread/unarchive | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | ThreadUnarchive | codex/codex-rs/app-server/src/codex_message_processor.rs:449 | thread_unarchive | codex/codex-rs/app-server/src/codex_message_processor.rs:1867 |
| thread/list | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | ThreadList | codex/codex-rs/app-server/src/codex_message_processor.rs:455 | thread_list | codex/codex-rs/app-server/src/codex_message_processor.rs:2085 |
| thread/read | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | ThreadRead | codex/codex-rs/app-server/src/codex_message_processor.rs:461 | thread_read | codex/codex-rs/app-server/src/codex_message_processor.rs:2181 |
| skills/list | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | SkillsList | codex/codex-rs/app-server/src/codex_message_processor.rs:464 | skills_list | codex/codex-rs/app-server/src/codex_message_processor.rs:4031 |
| skills/config/write | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | SkillsConfigWrite | codex/codex-rs/app-server/src/codex_message_processor.rs:470 | skills_config_write | codex/codex-rs/app-server/src/codex_message_processor.rs:4056 |
| turn/start | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | TurnStart | codex/codex-rs/app-server/src/codex_message_processor.rs:473 | turn_start | codex/codex-rs/app-server/src/codex_message_processor.rs:4115 |
| turn/interrupt | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | TurnInterrupt | codex/codex-rs/app-server/src/codex_message_processor.rs:476 | turn_interrupt | codex/codex-rs/app-server/src/codex_message_processor.rs:4421 |
| model/list | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | ModelList | codex/codex-rs/app-server/src/codex_message_processor.rs:494 | Self::list_models | codex/codex-rs/app-server/src/codex_message_processor.rs:2934 |
| collaborationMode/list | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | CollaborationModeList | codex/codex-rs/app-server/src/codex_message_processor.rs:503 | Self::list_collaboration_modes | codex/codex-rs/app-server/src/codex_message_processor.rs:2998 |
| mcpServer/oauth/login | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | McpServerOauthLogin | codex/codex-rs/app-server/src/codex_message_processor.rs:515 | mcp_server_oauth_login | codex/codex-rs/app-server/src/codex_message_processor.rs:3071 |
| mcpServerStatus/list | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | McpServerStatusList | codex/codex-rs/app-server/src/codex_message_processor.rs:521 | list_mcp_server_status | codex/codex-rs/app-server/src/codex_message_processor.rs:3168 |
| account/login/start | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | LoginAccount | codex/codex-rs/app-server/src/codex_message_processor.rs:524 | login_v2 | codex/codex-rs/app-server/src/codex_message_processor.rs:637 |
| account/login/cancel | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | CancelLoginAccount | codex/codex-rs/app-server/src/codex_message_processor.rs:533 | cancel_login_v2 | codex/codex-rs/app-server/src/codex_message_processor.rs:1019 |
| account/logout | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | LogoutAccount | codex/codex-rs/app-server/src/codex_message_processor.rs:527 | logout_v2 | codex/codex-rs/app-server/src/codex_message_processor.rs:1178 |
| feedback/upload | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | FeedbackUpload | codex/codex-rs/app-server/src/codex_message_processor.rs:631 | upload_feedback | codex/codex-rs/app-server/src/codex_message_processor.rs:4660 |
| config/read | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | ConfigRead | codex/codex-rs/app-server/src/message_processor.rs:310 | handle_config_read | codex/codex-rs/app-server/src/message_processor.rs:363 |
| config/value/write | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | ConfigValueWrite | codex/codex-rs/app-server/src/message_processor.rs:313 | handle_config_value_write | codex/codex-rs/app-server/src/message_processor.rs:370 |
| config/batchWrite | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | ConfigBatchWrite | codex/codex-rs/app-server/src/message_processor.rs:316 | handle_config_batch_write | codex/codex-rs/app-server/src/message_processor.rs:381 |
| configRequirements/read | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | ConfigRequirementsRead | codex/codex-rs/app-server/src/message_processor.rs:319 | handle_config_requirements_read | codex/codex-rs/app-server/src/message_processor.rs:392 |
| account/read | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | GetAccount | codex/codex-rs/app-server/src/codex_message_processor.rs:536 | get_account | codex/codex-rs/app-server/src/codex_message_processor.rs:1256 |
| archiveConversation | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | ArchiveConversation | codex/codex-rs/app-server/src/codex_message_processor.rs:545 | archive_conversation | codex/codex-rs/app-server/src/codex_message_processor.rs:3697 |
| interruptConversation | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | InterruptConversation | codex/codex-rs/app-server/src/codex_message_processor.rs:554 | interrupt_conversation | codex/codex-rs/app-server/src/codex_message_processor.rs:4087 |
| gitDiffToRemote | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | GitDiffToRemote | codex/codex-rs/app-server/src/codex_message_processor.rs:563 | git_diff_to_origin | codex/codex-rs/app-server/src/codex_message_processor.rs:4599 |
| getUserSavedConfig | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | GetUserSavedConfig | codex/codex-rs/app-server/src/codex_message_processor.rs:587 | get_user_saved_config | codex/codex-rs/app-server/src/codex_message_processor.rs:1360 |
| setDefaultModel | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | SetDefaultModel | codex/codex-rs/app-server/src/codex_message_processor.rs:593 | set_default_model | codex/codex-rs/app-server/src/codex_message_processor.rs:1392 |
| fuzzyFileSearch | codex_app_asar/webview/assets/index-C4i7VkvA.js:181 | FuzzyFileSearch | codex/codex-rs/app-server/src/codex_message_processor.rs:608 | fuzzy_file_search | codex/codex-rs/app-server/src/codex_message_processor.rs:4620 |

## Invariants and constraints

- This mapping is build-specific. When the embedded CLI version changes, the source anchors must
  be re-derived against the matching `codex/` tag (see version alignment above).
- `initialize` is a boundary responsibility and must be handled before other methods; it must not
  reach `CodexMessageProcessor` (`codex/codex-rs/app-server/src/codex_message_processor.rs:430`).
- Config methods are expected to be handled by `MessageProcessor`; `CodexMessageProcessor` treats
  receiving them as unexpected and logs warnings.
  (`codex/codex-rs/app-server/src/codex_message_processor.rs:617`)

## Observability and reproduction (selected)

```bash
# Inspect the core request router match arms (dispatch table)
nl -ba codex/codex-rs/app-server/src/codex_message_processor.rs | sed -n "420,560p"

# Confirm a specific handler definition anchor (example: thread_start)
rg -n "async fn thread_start" codex/codex-rs/app-server/src/codex_message_processor.rs
nl -ba codex/codex-rs/app-server/src/codex_message_processor.rs | sed -n "1595,1625p"

# Confirm config methods are handled at the MessageProcessor boundary
nl -ba codex/codex-rs/app-server/src/message_processor.rs | sed -n "180,340p"
nl -ba codex/codex-rs/app-server/src/message_processor.rs | sed -n "350,410p"
```

## Open questions

- Should this mapping be treated as an explicit compatibility matrix for the Desktop client (i.e.,
  a "required subset" of the Published Language), or is it only a reverse-engineering aid?
- Do any renderer-visible features depend on methods not referenced by static string scan (e.g.,
  computed method names or dynamic dispatch not captured by bundle scanning)?
