# `git` Worker: Request/Response API

This document enumerates the `git` worker-thread API exposed inside the Codex Desktop app.

Context:
- `docs/16-worker-subsystem.md` explains the high-level worker-thread transport
- this file focuses on the concrete `git` worker methods + event stream

## Where This Lives
- Worker bundle: `codex_app_asar/.vite/build/worker.js`
- Worker entrypoint (parentPort message loop): `codex_app_asar/.vite/build/worker.js:303`
- Worker router (workerId -> handler): `codex_app_asar/.vite/build/worker.js:301` (`function _8`)

Only one workerId is implemented in this build:
- `workerId: "git"` -> `new f8(emit, gitManager)`

Source: `codex_app_asar/.vite/build/worker.js:301`

## Wire Format
### Main -> Worker
Worker receives messages on `parentPort` with a `workerId` gate:
- `type: "worker-request"` -> execute a request (`handleRequest`)
- `type: "worker-request-cancel"` -> cancel by request id (`handleCancel`)
- `type: "worker-sentry-user-update"` -> propagate auth/user info into Sentry/Datadog

Source: `codex_app_asar/.vite/build/worker.js:303`

### Worker -> Main
Worker posts messages back to the parent including `workerId`:
- `type: "worker-response"` with `response: { id, method, result }`
- `type: "worker-event"` with `event: { type, ... }`

Source: `codex_app_asar/.vite/build/worker.js:303`

### Result Envelope
`response.result` is a tagged union:
- success: `{ type: "ok", value: <payload> }`
- error: `{ type: "error", error: { message: string } }`

Source: `codex_app_asar/.vite/build/worker.js:56` (`function Oe`, `function xa`)

## Cancellation Semantics
Each request is executed under an `AbortController`.

Cancelable vs uncancelable:
- cancelable (most methods): tracked in `inFlightRequests`; if canceled before start, request is
  aborted and no response is emitted
- uncancelable:
  - `delete-worktree`
  - `invalidate-stable-metadata`
  - `git-init-repo`

Source: `codex_app_asar/.vite/build/worker.js:301` (`class f8` `handleRequest/handleCancel`)

## Worker Events
### `git-repo-changed`
Emitted with:
- `type: "git-repo-changed"`
- `changeType`: one of `head`, `remote-refs`, `synced-branch`
- `root`, `commonDir`

These are debounced (500ms) file-watcher driven updates.

Source: `codex_app_asar/.vite/build/worker.js:301` (`class l8`)

### `create-worktree-stream`
A log/progress stream emitted during `create-worktree`:
- `type: "create-worktree-stream"`
- `streamId`: caller-provided id
- `stream`: stream name/category (string)
- `data`: string payload

Source: `codex_app_asar/.vite/build/worker.js:301` (`handleCreateWorktree`)

## `git` Worker Methods (31)
Each method is dispatched from `switch(request.method)` inside `f8.handleRequest`.

All methods optionally accept:
- `params.hostConfig` (used to run git operations remotely, e.g. via SSH-host configs)

Source: `codex_app_asar/.vite/build/worker.js:301` (`handleRequest`)

### Repository Metadata / Watch Setup
- `stable-metadata`: `{ cwd }` -> `{ commonDir, root }` (also starts watchers for repo changes)
- `invalidate-stable-metadata`: no params -> `{ success: true }`

### Branch and Remote Context
- `current-branch`: `{ root }` -> `{ branch }`
- `upstream-branch`: `{ root }` -> `{ branch, upstream: { branch } | null }`
- `branch-ahead-count`: `{ root }` -> `{ commitsAhead: number }`
- `default-branch`: `{ root }` -> `{ branch: string | null }`
- `base-branch`: `{ root }` -> `{ local: string | null, remote: string | null }`
- `recent-branches`: `{ root, limit? }` -> `{ branches: string[] }`

### Status / Diffs / Working Tree
- `status-summary`: `{ cwd }` -> status summary object (used for UI indicators)
- `branch-changes`: `{ cwd }` -> branch diff summary object (gitManager-backed)
- `staged-and-unstaged-changes`: `{ cwd, paths? }` -> changes object
- `untracked-changes`: `{ cwd, paths? }` -> changes object
- `tracked-uncommitted-changes`: `{ cwd }` -> `{ trackedChanges: ... }`

### Synced Branch Feature
These methods operate on a per-repo synced-branch configuration file (`codex-synced-branch.json`)
and on local/remote comparison:
- `synced-branch`: `{ cwd }` -> `{ branch, base, hasConflicts }`
- `synced-branch-changes`: `{ cwd }` -> `{ gitRoot, branch, base, unsyncedChanges, branchChanges }`
- `synced-branch-state`: `{ cwd, direction }` -> detailed snapshot + diff stats

### Git Data Access
- `submodule-paths`: `{ root }` -> `{ paths: string[] }`
- `cat-file`: `{ cwd, oid, path, fallbackToDisk? }` -> typed `{ type: "success"|"error", ... }`
- `index-info`: `{ cwd }` -> index info object

### Git Config Helpers
- `config-value`: `{ root, key, scope }` -> `{ value: string | null }`
- `set-config-value`: `{ root, key, value, scope }` -> `{ success: boolean }`

### Worktrees
- `create-worktree`: `{ cwd, streamId, startingState, localEnvironmentConfigPath? }`
  -> `{ worktreeGitRoot, worktreeWorkspaceRoot }` (emits `create-worktree-stream`)
- `codex-worktree`: no params -> `{ worktrees }` (Codex-specific worktree registry)
- `list-worktrees`: `{ cwd }` -> `{ worktrees }`
- `worktree-snapshot-ref`: `{ candidateRoots, worktreePath }` -> snapshot ref object
- `restore-worktree`: `{ repoRoot, worktreePath }` -> `{ success: boolean }`
- `delete-worktree`: `{ worktree, hostConfig?, force?, reason? }` -> `{ success: boolean }`

Implementation detail: deletes are deduped by key `${hostConfig.id|"local"}|${worktree}`.

Source: `codex_app_asar/.vite/build/worker.js:301` (`scheduleWorktreeDelete`)

### Applying Changes / Committing
- `apply-changes`: patch/apply request -> apply result object
- `commit`: `{ cwd, message, includeUnstaged? }` -> `{ status, commitSha?, error?, execOutput? }`

