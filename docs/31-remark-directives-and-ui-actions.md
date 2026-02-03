# Remark Directives: UI Actions From Model Output

Codex Desktop uses *remark directives* (syntax like `::name{key="value"}`) embedded in the
assistant’s text to drive UI-side actions. This is separate from:
- JSON-RPC tool calls (`codex app-server` protocol), and
- `vscode://codex/*` bridge endpoints.

Instead, directives are **plain text** produced by the model and parsed by the renderer.

This mechanism is enabled by the desktop-injected developer instructions (`docs/30-...`), which
teach the model the directive names and formatting rules.

## Directive Parsing

Renderer parses directives from the last agent message using:
- `extractDirectives(text)` (remark-directive / micromark pipeline)

Anchor (entry point for “turn completed” processing):
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:182` (`handleTurnDirectives(...) { const ut = extractDirectives(ct) ... }`)

Observed directive names (constants):
- `inbox-item`
- `archive-thread`
- `automation-update`
- `code-comment`
- citation directives: `codex-file-citation`, `codex-image-citation`, `codex-terminal-citation`

Anchor (constants):
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:1732` (search for `*_DIRECTIVE_NAME="..."`)

## `::inbox-item{...}` -> Create Inbox Items

When a completed turn contains one or more `inbox-item` directives, the renderer:
- de-dupes items by id (uses `id` attribute when present)
- dispatches `messageBus.dispatchMessage("inbox-items-create", ...)`

Payload includes:
- `conversationId`
- `turnId`
- `items: [{ id, title, description }]`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:182` (`APP_ACTION_ADD_INBOX_ITEM_DIRECTIVE_NAME="inbox-item"`)

## `::archive-thread` -> Archive Conversation

If a completed turn includes `archive-thread`, the renderer:
1. strips directive lines from the assistant message (`stripDirectiveLines`)
2. persists an “archived automation message” record via VSCode bridge:
   - `fetchFromVSCode("automation-run-archive", { threadId, archivedAssistantMessage, archivedReason: "auto" })`
3. calls `performArchiveConversation(conversationId, cwd)` and refreshes the conversation list

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:182` (`APP_ACTION_ARCHIVE_THREAD_DIRECTIVE_NAME="archive-thread"`)

Note: this reuses the `automation-run-archive` endpoint even when archiving an interactive
conversation, suggesting a shared “archive metadata” storage path.

## `::code-comment{...}` -> Code Review Findings Store

Renderer extracts inline review findings from `code-comment` directives and stores them under a
shared object key (used by the diff/review UI).

Flow:
- on turn completion: `CodeCommentSync` reads `lastAgentMessage`
- parses findings via `parseCodeCommentFindings(...)` (directive attributes validated by schema)
- updates shared object `diff_comments_from_model` keyed by `conversationId`

Note: `CodeCommentSync` also merges “structured JSON” code review findings (when present) using
`parseAssistantMessageJson(..., codeReviewResponseSchema)`; see
`docs/60-code-review-structured-output-and-diff-comments.md`.

Anchors:
- parsing + schema: `codex_app_asar/webview/assets/index-C4i7VkvA.js:124` (directive parser plumbing) and `codex_app_asar/webview/assets/index-C4i7VkvA.js:1732` (`codeCommentDirectiveSchema`, `parseCodeCommentFindings`)
- sync hook: `codex_app_asar/webview/assets/index-C4i7VkvA.js:1732` (`function CodeCommentSync(){... addTurnCompletedListener(...) ...}`)

Coupling to other subsystems:
- finding cards can call `vscode://codex/open-file` to open file/line in an external editor
  (see `docs/29-file-io-and-open-file-endpoints.md`).

## `::automation-update{...}` -> Automation UI Card

The renderer recognizes `automation-update` directives and renders a dedicated UI card that can:
- open an existing automation (view mode)
- suggest creating a new automation
- suggest updating an existing automation

The actual create/update actions are executed via VSCode bridge endpoints:
- `automation-create`, `automation-update`, `automation-delete`, etc. (see `docs/25-vscode-protocol-rpc-bridge.md`)

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:1732` (`AUTOMATION_UPDATE_DIRECTIVE_NAME="automation-update"`)
