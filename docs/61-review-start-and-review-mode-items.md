# `review/start` + Review Mode Thread Items (`enteredReviewMode` / `exitedReviewMode`)

The `codex app-server` protocol includes a dedicated reviewer entrypoint:
- client request: `review/start`
- server response: `ReviewStartResponse` (similar to `turn/start`)
- progress signaling: `enteredReviewMode` / `exitedReviewMode` thread items emitted via
  `item/started` + `item/completed`

This note documents the protocol surface and the open-source implementation shipped with this DMG,
and then checks whether the **Codex Desktop renderer** in this build actually uses it.

Non-goal: bypassing auth/approvals/sandboxing; this is about protocol wiring only.

## Protocol Surface (Generated Schema)

### Request: `review/start`

Schema:
- `docs/_generated/app-server-schema/v2/ReviewStartParams.json`

Key fields (high level):
- `threadId`: the thread to review against (v2 thread id string)
- `target`: what should be reviewed (a tagged union / “review target”)
- `delivery`: optional (inline vs detached delivery semantics)

### Response: `ReviewStartResponse`

Schema:
- `docs/_generated/app-server-schema/v2/ReviewStartResponse.json`

Key fields:
- `turn`: a `Turn` object (status starts as `inProgress`)
- `reviewThreadId`: thread id where the review is running (may equal `threadId` for inline)

### Review Mode Thread Items

Thread item union includes:
- `enteredReviewMode` — `{ id, review }` (a short user-facing hint)
- `exitedReviewMode` — `{ id, review }` (final review text or a fallback message)

TypeScript union reference:
- `docs/_generated/app-server-ts/v2/ThreadItem.ts:81`

## Open-Source `codex` Implementation (DMG-Embedded CLI)

### Request dispatch

`review/start` is handled in the v2 message processor:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:479` (`ClientRequest::ReviewStart`)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:4367` (`async fn review_start(...)`)

High-level flow:
1) Load the parent thread (`load_thread`).
2) Convert `target` into a core `ReviewRequest` + display text.
3) Choose delivery:
   - inline: submit `Op::Review` on the parent thread,
   - detached: fork a new thread from the parent’s rollout and submit `Op::Review` there.
4) Send `ReviewStartResponse` and emit a `turn/started` notification.

Supporting helpers:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:4197` (`build_review_turn(...)`)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:4219` (`emit_review_started(...)`)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:4269` (`start_inline_review(...)`)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:4300` (`start_detached_review(...)`)

### Enter/exit review mode notifications

The actual “review mode” items are emitted by event adaptation:
- `codex/codex-rs/app-server/src/bespoke_event_handling.rs:757` (`EventMsg::EnteredReviewMode`)
- `codex/codex-rs/app-server/src/bespoke_event_handling.rs:804` (`EventMsg::ExitedReviewMode`)

Observed behavior:
- both review-mode items are sent as **immediate** `item/started` + `item/completed` pairs
  (no streaming deltas for these item types).
- `exitedReviewMode.review` is rendered from the structured review output when available.

## Codex Desktop Renderer: Is `review/start` Used In This DMG Build?

### Method reference scan

The renderer bundle does **not** reference `review/start` as a client request method:
- `docs/20-renderer-app-server-client.md` (`review/start` listed under “Not referenced”)

### Item type reference scan

This renderer bundle also does **not** reference the literal thread item type strings:
- `enteredReviewMode`
- `exitedReviewMode`

Repro:
```bash
rg -n 'review/start|enteredReviewMode|exitedReviewMode' \\
  codex_app_asar/webview/assets/index-C4i7VkvA.js
```

Implication:
- Although the embedded `codex` backend supports review mode, this specific Codex Desktop build
  likely does not surface it as a UI feature (or it is gated behind runtime feature flags / dead
  code eliminated from this bundle).

## Reproduction Commands

```bash
# Schema shapes
sed -n '1,160p' docs/_generated/app-server-schema/v2/ReviewStartParams.json
sed -n '1,200p' docs/_generated/app-server-schema/v2/ReviewStartResponse.json

# Open-source dispatch + handler
rg -n 'ClientRequest::ReviewStart|async fn review_start\\(' \\
  codex/codex-rs/app-server/src/codex_message_processor.rs

# Review-mode event mapping
rg -n 'EnteredReviewMode|ExitedReviewMode' \\
  codex/codex-rs/app-server/src/bespoke_event_handling.rs
```

