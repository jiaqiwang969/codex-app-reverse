# Code Review Structured Output + Diff Comments Store (`diff_comments_from_model`)

Codex Desktop’s renderer supports **code review “findings”** as a first-class UI concept (cards
with file/line links). Findings can be extracted from model output in two ways:

1) **Remark directives** (`::code-comment{...}`) embedded in the assistant text (documented in
   `docs/31-remark-directives-and-ui-actions.md`).
2) **Structured JSON output** embedded in the assistant message body that validates against a
   renderer-side schema (`codeReviewResponseSchema`).

This document focuses on the **structured output** path and how both sources are merged into the
shared-object store `diff_comments_from_model`.

Non-goal: bypassing auth/approvals/sandboxing; this is strictly about the UI’s parsing pipeline and
its coupling points to the open-source `codex app-server` protocol.

## Renderer: Code Review Output Schema (Zod)

The renderer defines a Zod schema for code review responses:
- `codeReviewStructuredOutputchema` (one “finding”)
- `codeReviewResponseSchema` (collection + optional overall fields)

Finding shape:
- `title: string`
- `body: string`
- `confidence_score: number (0..1)`
- `priority: int (0..3) | null | undefined`
- `code_location`:
  - `absolute_file_path: string`
  - `line_range: { start: int, end: int }`

Top-level response:
- `findings: finding[]`
- `overall_correctness: "patch is correct" | "patch is incorrect" | null | undefined`
- `overall_explanation: string | null | undefined`
- `overall_confidence_score: number (0..1) | null | undefined`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:126` (`codeReviewResponseSchema=object({findings:...})`)

## Renderer: Prompt Markers For Review/Sync Modes

The same area defines several sentinel headings used to parse/compose “review flavored” prompts:
- `CODE_REVIEW_BEGIN="## Code review guidelines:"`
- `AUTO_RESOLVE_MERGE_BEGIN="## Auto resolve merge:"`
- `PRIOR_CONVERSATION_BEGIN="## Prior conversation with Codex:"`
- `COMMENTS_BEGIN="# Diff comments:"`
- `REVIEW_FINDINGS_BEGIN="# Review findings:"`
- `PROMPT_REQUEST_BEGIN="## My request for Codex:"`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:126` (`CODE_REVIEW_BEGIN=...`)

## Renderer: Converting JSON Output -> UI Item (`type: "code-review"`)

If an assistant message contains JSON that parses under `codeReviewResponseSchema`, the renderer
can normalize it into a dedicated UI item:
- `type: "code-review"`
- `findings: [...]`
- `overallCorrectness`, `overallExplanation`, `overallConfidenceScore`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:160` (`finalizeJsonOutputAssistantMessage(...)`)

## Renderer: Merging Directive Findings + JSON Findings

On turn completion, the renderer merges:
- directive-based findings (`parseCodeCommentFindings(...)`), and
- JSON findings (`parseAssistantMessageJson(..., codeReviewResponseSchema)`).

The merge happens in:
- `getCodeCommentFindingsFromMessage(lastAgentMessage)`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2853` (`getCodeCommentFindingsFromMessage(...)`)

## Renderer: Persistence Target (`diff_comments_from_model`)

`CodeCommentSync` subscribes to “turn completed” events and updates a shared object:
- shared object key: `diff_comments_from_model`
- per conversation: keyed by `conversationId`

When a completed turn contains findings, the renderer calls:
- `updateCodeCommentStore({ conversationId, findings, workspaceRoot, setDiffComments })`

Anchors:
- subscription + key: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2853` (`useSharedObject("diff_comments_from_model")`, `addTurnCompletedListener(...)`)
- store update call: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2853` (`updateCodeCommentStore({...})`)

Downstream coupling:
- finding cards can call `vscode://codex/open-file` to open `path` at `line` (see
  `docs/29-file-io-and-open-file-endpoints.md`).

## Coupling To `codex app-server`

### `review/start` exists, but this renderer build doesn’t reference it

The generated app-server protocol includes a dedicated `review/start` method plus thread items
`enteredReviewMode` / `exitedReviewMode` (emitted as `item/started` + `item/completed`).

However, the renderer bundle in this DMG build does **not** reference `review/start` as a client
request method (see `docs/20-renderer-app-server-client.md`).

### Optional `outputSchema` is plumbed through `turn/start`

Even when using plain `turn/start`, the protocol supports an optional output schema:
- client wire field: `outputSchema` (JSON Schema as a JSON value)

Renderer constructs and sends `turn/start` params with:
- `outputSchema: lt.outputSchema ?? null`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`startTurn(...)` builds `St={..., outputSchema: ...}` then `sendRequest("turn/start", St, ...)`)

Open-source handler maps that field into the core turn submission:
- `final_output_json_schema: params.output_schema`

Anchor:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:4115` (`async fn turn_start(...)`)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:4161` (`final_output_json_schema: params.output_schema`)

Note: in this bundle, `CodeCommentSync` parses JSON review output *if present*; a direct UI call
site that sets `outputSchema` for review was not identified by static string scan.

## Reproduction Commands

```bash
# Renderer schema + prompt markers
rg -n 'codeReviewResponseSchema|CODE_REVIEW_BEGIN|AUTO_RESOLVE_MERGE_BEGIN' \\
  codex_app_asar/webview/assets/index-C4i7VkvA.js

# JSON -> UI item
rg -n 'finalizeJsonOutputAssistantMessage\\(' \\
  codex_app_asar/webview/assets/index-C4i7VkvA.js

# Findings merge + shared object key
rg -n 'getCodeCommentFindingsFromMessage|diff_comments_from_model|CodeCommentSync' \\
  codex_app_asar/webview/assets/index-C4i7VkvA.js

# Renderer turn/start param plumbing (includes outputSchema pass-through)
rg -n 'async startTurn\\(|sendRequest\\(\"turn/start\"|outputSchema:lt\\.outputSchema' \\
  codex_app_asar/webview/assets/index-C4i7VkvA.js

# Open-source turn/start output schema plumbing
rg -n 'async fn turn_start\\(|final_output_json_schema: params\\.output_schema' \\
  codex/codex-rs/app-server/src/codex_message_processor.rs
```

