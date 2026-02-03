# File Change Approvals (`item/fileChange/requestApproval`) + Patch Item Lifecycle

This layer documents how **file edits** flow from `codex app-server` to Codex Desktop:

1) server emits a `fileChange` thread item (with diffs),
2) server asks the UI for approval (`item/fileChange/requestApproval`),
3) UI replies with a decision (`accept`, `acceptForSession`, `decline`, `cancel`),
4) server applies (or skips) the patch and completes the item.

This is a direct coupling between the Desktop UI and the embedded `codex` backend.

Non-goal: bypassing approvals / sandbox; this note is about protocol wiring and state transitions.

## Protocol: `fileChange` Thread Item (Carries Diffs)

The server surfaces file edits as a thread item:
- `type: "fileChange"`
- `id: string` (item id)
- `status: PatchApplyStatus` (`inProgress` / `completed` / `failed` / `declined`)
- `changes: FileUpdateChange[]`

Anchors:
- `docs/_generated/app-server-schema/ServerNotification.json:6902` (`FileChangeThreadItem`)
- `docs/_generated/app-server-schema/ServerNotification.json:4821` (`PatchApplyStatus`)
- `docs/_generated/app-server-schema/ServerNotification.json:4181` (`FileUpdateChange`)

`FileUpdateChange` fields:
- `path: string`
- `kind: PatchChangeKind` (add/delete/update/move)
- `diff: string` (unified diff or file content for add/delete)

## Protocol: Approval Request (`item/fileChange/requestApproval`)

Server-initiated request:
- `method: "item/fileChange/requestApproval"`
- params include:
  - `threadId`, `turnId`, `itemId`
  - `reason` (optional)
  - `grantRoot` (optional; “allow writes under this root for remainder of session”)

Schema:
- `docs/_generated/app-server-schema/FileChangeRequestApprovalParams.json`
- `docs/_generated/app-server-schema/FileChangeRequestApprovalResponse.json`

## Desktop Renderer: Attaching The Approval Request To The Patch Item

The renderer converts the `fileChange` thread item into a UI `patch` item:
- maps `status` to `success`:
  - `inProgress` -> `null`
  - `completed` -> `true`
  - `failed` / `declined` -> `false`
- maps `changes` via `mapFileUpdateChanges(...)`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:157` (case `"fileChange"`)

When a server request arrives (`item/fileChange/requestApproval`), the renderer:
- finds the most recent patch item matching `itemId`
- attaches:
  - `approvalRequestId = request.id`
  - `grantRoot = params.grantRoot`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:157` (case `"item/fileChange/requestApproval"`)

## Desktop Renderer: Approval UI -> Decision Mapping

The same `ApprovalRequestPanel` used for exec approvals is used for patch approvals.

Patch options:
- **Yes** -> `"accept"`
- **Yes, and don't ask again this session** -> `"acceptForSession"`
- **No** -> `"cancel"` (desktop chooses `cancel` rather than `decline`)

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2325` (`function ApprovalRequestPanel(...) { ... }`)

## Open-Source `codex`: How v2 File Changes Are Emitted + Approved

In the open-source backend, file changes are handled in `bespoke_event_handling.rs`:

1) A patch event is adapted into a `ThreadItem::FileChange` and emitted via `item/started`
   (only once per `item_id`).

2) The server sends `item/fileChange/requestApproval` and awaits a response.

3) On decline/cancel, the server **immediately completes** the fileChange item with
   `PatchApplyStatus::Declined`.

4) On accept/acceptForSession, the server does **not** complete the item immediately; it allows
   the later patch-apply completion event (`PatchApplyEnd`) to drive the final `item/completed`.

Anchors:
- `codex/codex-rs/app-server/src/bespoke_event_handling.rs:156` (v2 path emits `ThreadItem::FileChange` + sends `FileChangeRequestApproval`)
- `codex/codex-rs/app-server/src/bespoke_event_handling.rs:1605` (`map_file_change_approval_decision(...)`)
- `codex/codex-rs/app-server/src/bespoke_event_handling.rs:1621` (`on_file_change_request_approval_response(...)`)

Important detail: the v2 adapter currently reuses the core `call_id` as the app-server `item_id`:
- “repurpose the call_id as the item_id”

Anchor:
- `codex/codex-rs/app-server/src/bespoke_event_handling.rs:156`

## Version Note: Legacy v1 `applyPatchApproval` vs v2 `item/fileChange/requestApproval`

The open-source backend still has a v1 approval request (`applyPatchApproval`) that includes patch
data, but the desktop renderer warns it ignores legacy approval request methods.

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:157` (case `"applyPatchApproval"`)

Implication:
- This Codex Desktop build expects to operate against the v2 file-change approval request
  (`item/fileChange/requestApproval`).

## Quick Repro Commands

```bash
# Renderer patch item + approval attachment + decision mapping
rg -n 'case\"fileChange\"|item/fileChange/requestApproval|function ApprovalRequestPanel\\(' codex_app_asar/webview/assets/index-C4i7VkvA.js

# Protocol shapes
sed -n '1,120p' docs/_generated/app-server-schema/FileChangeRequestApprovalParams.json
rg -n 'FileChangeThreadItem|FileUpdateChange|PatchApplyStatus' docs/_generated/app-server-schema/ServerNotification.json | head

# Open-source implementation anchors
rg -n 'FileChangeRequestApprovalParams|on_file_change_request_approval_response|map_file_change_approval_decision' codex/codex-rs/app-server/src/bespoke_event_handling.rs
```

