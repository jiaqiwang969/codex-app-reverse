# M-19 `git` Worker: Request/Response API - DDD Requirements Mirror

This document mirrors `docs/19-git-worker-api.md` by re-walking the `git` worker implementation
inside the worker-thread bundle (`.vite/build/worker.js`) and translating it into DDD-oriented
integration requirements (bounded context, published language, policies, invariants).

## Sources and traceability

Primary source notes:
- `docs/19-git-worker-api.md`
- Cross-reference: `docs/16-worker-subsystem.md` and `docs/M-16-worker-subsystem.md` (transport and routing)

Worker bundle and entrypoints:
- Worker bundle: `codex_app_asar/.vite/build/worker.js`
- Worker entrypoint (workerData + parentPort loop): `codex_app_asar/.vite/build/worker.js:303`
- Worker role router: `codex_app_asar/.vite/build/worker.js:301` (`function _8(workerId, ...)`)

Published language helpers (result envelope):
- `codex_app_asar/.vite/build/worker.js:56`
  - `function Oe(value) -> { type: "ok", value }`
  - `function xa(error) -> { type: "error", error: { message } }`

API surface (method union, validated from `switch(t.method)`):
- `codex_app_asar/.vite/build/worker.js:301` (`class f8 ... switch(t.method){case ...}`)

Cancellation policy (cancelable vs uncancelable methods):
- `codex_app_asar/.vite/build/worker.js:301` (`AbortController`, `inFlightRequests`, method allowlist)

Repo watcher events:
- `codex_app_asar/.vite/build/worker.js:301` (`class l8`, debounced `git-repo-changed` events)

Worktree delete dedupe key:
- `codex_app_asar/.vite/build/worker.js:301` (`scheduleWorktreeDelete` key `${hostConfig.id ?? "local"}|${worktree}`)

Reproduction commands (selected):
```bash
# Confirm the git worker router exists and only returns a git handler in this build
rg -n 'function _8\\(e,t,n\\)\\{switch\\(e\\)\\{case\"git\"' codex_app_asar/.vite/build/worker.js

# Extract the git worker method names from switch(t.method)
python - <<'PY'
from pathlib import Path
s = Path('codex_app_asar/.vite/build/worker.js').read_text('utf-8', errors='replace')
start = s.find('switch(t.method)')
brace = s.find('{', start)
CODE,SINGLE,DOUBLE,TEMPLATE = 0,1,2,3
state=CODE; comment=0; LINE,BLOCK=1,2; esc=False; depth=0
cases=[]
def is_ident(c): return c.isalnum() or c in ['_', '$']
i=brace
while i < len(s):
  ch=s[i]; nxt=s[i+1] if i+1 < len(s) else ''
  if comment==LINE:
    if ch=='\n': comment=0
    i+=1; continue
  if comment==BLOCK:
    if ch=='*' and nxt=='/': comment=0; i+=2; continue
    i+=1; continue
  if state==CODE:
    if ch=='/' and nxt=='/': comment=LINE; i+=2; continue
    if ch=='/' and nxt=='*': comment=BLOCK; i+=2; continue
    if ch==chr(39): state=SINGLE; esc=False; i+=1; continue
    if ch==chr(34): state=DOUBLE; esc=False; i+=1; continue
    if ch==chr(96): state=TEMPLATE; esc=False; i+=1; continue
    if ch=='{': depth+=1; i+=1; continue
    if ch=='}':
      depth-=1; i+=1
      if depth==0: break
      continue
    if depth==1 and ch=='c' and s.startswith('case', i):
      prev=s[i-1] if i-1 >= 0 else ''
      if prev and is_ident(prev): i+=1; continue
      j=i+4
      while j < len(s) and s[j] in ' \t\r\n': j+=1
      q=s[j] if j < len(s) else ''
      if q in [chr(34), chr(39)]:
        j+=1; val=[]; e2=False
        while j < len(s):
          c2=s[j]
          if e2: val.append(c2); e2=False; j+=1; continue
          if c2==chr(92): e2=True; j+=1; continue
          if c2==q: break
          val.append(c2); j+=1
        if j < len(s) and s[j]==q:
          cases.append(''.join(val))
          i=j+1
          continue
    i+=1; continue
  if state==SINGLE:
    if esc: esc=False; i+=1; continue
    if ch==chr(92): esc=True; i+=1; continue
    if ch==chr(39): state=CODE; i+=1; continue
    i+=1; continue
  if state==DOUBLE:
    if esc: esc=False; i+=1; continue
    if ch==chr(92): esc=True; i+=1; continue
    if ch==chr(34): state=CODE; i+=1; continue
    i+=1; continue
  if state==TEMPLATE:
    if esc: esc=False; i+=1; continue
    if ch==chr(92): esc=True; i+=1; continue
    if ch==chr(96): state=CODE; i+=1; continue
    i+=1; continue
seen=set(); uniq=[]
for c in cases:
  if c not in seen:
    uniq.append(c); seen.add(c)
print('count', len(uniq))
print('\n'.join(uniq))
PY

# Confirm watcher event type and the worktree delete dedupe key
rg -n 'type:\"git-repo-changed\"|create-worktree-stream|scheduleWorktreeDelete\\(t\\)\\{const r=\\`\\$\\{t\\.hostConfig\\?\\.id\\?\\?\"local\"\\}\\|' \
  codex_app_asar/.vite/build/worker.js
```

## Bounded context and purpose

Bounded context: Git Integration (Worker Role: `git`)

Purpose:
- Provide repository-derived state needed by the renderer UI (branch context, status/diffs, synced
  branch state, submodule paths, file content, config values).
- Provide repo-affecting operations that the UI can request (worktree lifecycle, apply-changes,
  commit, and selected repo mutation operations), without blocking the Desktop Shell event loop.
- Emit a small event stream so the UI can react to repo changes without polling.

DDD framing:
- The git worker is an internal application service that exposes a Published Language (RPC-like)
  to the Desktop Shell and renderer clients. It is not a domain model of Git; it is an integration
  boundary around external tooling (git, filesystem, host execution).

## Published language (internal): request/response and events

### Request

Worker bus command:
- `worker-request` carries a request object with:
  - `id` (correlation id)
  - `method` (one of the git worker method strings)
  - `params` (method-specific payload)

Source: `codex_app_asar/.vite/build/worker.js:303` (calls `UI.handleRequest(e.request)`).

Host execution hint:
- The handler reads `t.params.hostConfig ?? null` and passes it through to git operations.
  (`codex_app_asar/.vite/build/worker.js:301`)

### Response

Worker bus reply:
- `worker-response` carries `response: { id, method, result }`.
  (`codex_app_asar/.vite/build/worker.js:301`)

Result envelope (tagged union):
- `ok`: `{ type: "ok", value: <payload> }`
- `error`: `{ type: "error", error: { message: string } }`
  (`codex_app_asar/.vite/build/worker.js:56`)

### Events

Worker bus event:
- `worker-event` carries `event: { type, ... }`.
  (`codex_app_asar/.vite/build/worker.js:301`)

Observed git worker event types (2):
- `git-repo-changed` (debounced)
- `create-worktree-stream` (progress/log stream)
  (`codex_app_asar/.vite/build/worker.js:301`)

## API surface: git worker methods (validated)

The method surface is a fixed union of 31 strings in this build (from `switch(t.method)` in the
git worker handler).

Validated method list (31):
- `stable-metadata`
- `current-branch`
- `upstream-branch`
- `branch-ahead-count`
- `default-branch`
- `base-branch`
- `recent-branches`
- `branch-changes`
- `status-summary`
- `staged-and-unstaged-changes`
- `untracked-changes`
- `synced-branch`
- `synced-branch-changes`
- `synced-branch-state`
- `overwrite-repo`
- `invalidate-stable-metadata`
- `git-init-repo`
- `tracked-uncommitted-changes`
- `submodule-paths`
- `cat-file`
- `index-info`
- `config-value`
- `set-config-value`
- `create-worktree`
- `codex-worktree`
- `list-worktrees`
- `worktree-snapshot-ref`
- `restore-worktree`
- `delete-worktree`
- `apply-changes`
- `commit`

Source: `codex_app_asar/.vite/build/worker.js:301` (method dispatch switch).

Notes:
- `overwrite-repo` and `git-init-repo` are present in the dispatch switch but are not described in
  detail in `docs/19-git-worker-api.md`. Treat them as part of the Published Language surface for
  this build.
  (`codex_app_asar/.vite/build/worker.js:301`)

## Policies and invariants

### Cancellation semantics (AbortController)

Policy:
- Each request is executed under an `AbortController`.
- Most methods are cancelable (tracked in `inFlightRequests`); cancellation aborts the controller.
- Some methods are uncancelable and ignore cancellation:
  - `delete-worktree`
  - `invalidate-stable-metadata`
  - `git-init-repo`
  (`codex_app_asar/.vite/build/worker.js:301`)

Observed behavior for "cancel before start":
- If a cancelable request id is already in `canceledRequests` when execution begins, the worker
  aborts and returns early (no response emitted).
  (`codex_app_asar/.vite/build/worker.js:301`)

### Repo watching (stable metadata as a watch initializer)

Policy:
- `stable-metadata` resolves `{ commonDir, root }` via `gitManager.getStableMetadata(...)`.
- On success, the worker ensures a watcher exists (keyed by host + repo root) and starts it.
  (`codex_app_asar/.vite/build/worker.js:301`)

Watch key invariant:
- Watch key is `${hostConfig.id ?? "local"}|${repoRoot}`.
  (`codex_app_asar/.vite/build/worker.js:301`)

Event invariant:
- Watchers emit debounced `git-repo-changed` events with `changeType` values:
  - `head`
  - `remote-refs`
  - `synced-branch`
  (`codex_app_asar/.vite/build/worker.js:301`)

### Worktree delete dedupe (idempotency policy)

Policy:
- `delete-worktree` calls `scheduleWorktreeDelete(...)`.
- Deletes are deduped by key `${hostConfig.id ?? "local"}|${worktree}` so repeated deletes return
  the same in-flight promise.
  (`codex_app_asar/.vite/build/worker.js:301`)

## Ports and adapters (integration architecture)

Ports (capabilities the git worker requires):
- GitRepositoryPort: read derived repo state (branch, status, diff summaries, index info).
- RepoMutationPort: apply changes and commit.
- WorktreePort: create/list/restore/delete worktrees and produce snapshot refs.
- WatchPort: watch repo change sources and emit a normalized change event.
- HostExecutionPort: optionally execute operations using a selected `hostConfig` (remote host hint).

Adapters (observed):
- Worker thread adapter: message loop over `parentPort` with workerId gating and typed messages.
  (`codex_app_asar/.vite/build/worker.js:303`)
- GitManager adapter: `this.gitManager` and helper functions called from method handlers.
  (`codex_app_asar/.vite/build/worker.js:301`)
- Filesystem watcher adapter: `class l8` emits `git-repo-changed` based on watched git paths.
  (`codex_app_asar/.vite/build/worker.js:301`)

## Open questions

- Clarify the intent and payload shapes for `overwrite-repo` and `git-init-repo` as first-class
  parts of the git worker Published Language (they exist in dispatch but are not described in the
  source doc).
- Determine which renderer features depend on `create-worktree-stream` and whether additional
  progress/event types should be treated as part of a stable contract or as best-effort logging.
