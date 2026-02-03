# M-27 `apply-patch` (Unified Diff Application) - DDD Requirements Mirror

This document mirrors `docs/27-apply-patch-and-diff-application.md` by re-walking the renderer and
main-process artifacts implementing `vscode://codex/apply-patch`, then translating the behavior
into DDD-oriented integration requirements for staging/unstaging/reverting hunks via unified diffs
and the system `git` binary.

## Sources and traceability

Primary source notes:
- `docs/27-apply-patch-and-diff-application.md`

Desktop artifacts (extracted asar):
- VSCode-scheme handler entry:
  `codex_app_asar/.vite/build/main.js:531`
  (`"apply-patch":async({origin:t,...n})=>vF(n,this.gitManager,this.hostConfig)`)
- ApplyPatch implementation and helpers:
  - command output shaping + index path resolution:
    `codex_app_asar/.vite/build/main.js:371` (`dc(...)`, `IY(...)`, `hF(...)`, `RY(...)`)
  - output parser + patch application + staging and remote tempdir helpers:
    `codex_app_asar/.vite/build/main.js:372` (`kY(...)`, `MY(...)`, `vF(...)`, `PY(...)`, `Xl(...)`, `LY/UY/FY/$Y`)

Renderer artifacts:
- Patch behavior selection + patch construction helpers:
  `codex_app_asar/webview/assets/index-C4i7VkvA.js:2800`
  (`getApplyPatchBehavior`, `buildHeaderLines`, `buildHunkPatch`, `buildFilePatch`, `buildSectionPatch`)
- Mutation wrapper + orchestration:
  `codex_app_asar/webview/assets/index-C4i7VkvA.js:2806` (`useApplyPatch`)

Open-source analogs (behavioral coupling, not a desktop contract):
- `git apply` helper + output parser (notes: parser is ported from VS Code):
  `codex/codex-rs/utils/git/src/apply.rs:41`
- CLI command applying an agent diff using `apply_git_patch`:
  `codex/codex-rs/chatgpt/src/apply_command.rs:21`

Related transport:
- VSCode scheme RPC bridge: `docs/M-25-vscode-protocol-rpc-bridge.md`

## Bounded contexts and purpose

Primary bounded contexts involved:
- Renderer UI (Webview Client)
- Desktop Shell (Electron main process)

External systems (invoked via adapters):
- System `git` binary (working tree + index mutation)
- Local filesystem tempdir (and remote tempdir over SSH when using a remote host config)

Purpose (this layer):
- Provide a desktop-internal command API to apply a unified diff against a workspace repository
  for review workflows (stage/unstage/revert at section/file/hunk granularity).
- Keep the Rust `codex app-server` out of the business of mutating the local working copy; the
  Desktop Shell owns local `git` effects and provides the renderer a narrow command surface.

DDD framing:
- `apply-patch` is an Application Service command in the Desktop Shell bounded context.
- The service acts as an adapter-facing orchestration layer around the `git` executable, returning
  a structured outcome that the renderer can use as a read-model refresh trigger.

## Ubiquitous language (local to this layer)

Term: Unified Diff / Patch Text
- Definition: A unified diff string sent from renderer to the Desktop Shell for application via
  `git apply`.
- Sources:
  - request field `diff`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2806`
  - main applies via patch file `patch.diff`: `codex_app_asar/.vite/build/main.js:372`

Term: ApplyPatch Target
- Definition: Where the patch is applied.
- Observed values:
  - `unstaged` (working tree)
  - `staged` (index only; `git apply --cached`)
  - `staged-and-unstaged` (index + working tree; `git apply --index`)
  (`codex_app_asar/.vite/build/main.js:372`, `codex_app_asar/webview/assets/index-C4i7VkvA.js:2800`)

Term: Revert (Reverse Apply)
- Definition: Apply the diff in reverse (`git apply -R`).
  (`codex_app_asar/.vite/build/main.js:372`, `codex_app_asar/webview/assets/index-C4i7VkvA.js:2800`)

Term: ApplyPatch Outcome
- Definition: The command result classification returned to the renderer:
  - `success` (exit code 0)
  - `partial-success` (exit code 1)
  - `error` (other / aborted)
  (`codex_app_asar/.vite/build/main.js:372`)

Term: Applied / Skipped / Conflicted Paths
- Definition: Path groupings derived by parsing `git apply` stdout/stderr.
  (`codex_app_asar/.vite/build/main.js:372` (`kY(...)`))

Term: Temporary Index (for safe revert to working tree)
- Definition: A copied git index file used via `GIT_INDEX_FILE` to avoid mutating the real index
  during certain revert flows.
  (`codex_app_asar/.vite/build/main.js:371` (`hF(...)`, `RY(...)`),
   `codex_app_asar/.vite/build/main.js:372` (`vF(...)`, `PY(...)`))

## Desktop-internal command contract (`vscode://codex/apply-patch`)

Transport:
- Invoked as a VSCode-scheme method; the renderer uses `useMutationFromVSCode("apply-patch", ...)`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2806`,
   `codex_app_asar/webview/assets/index-C4i7VkvA.js:180` (bridge helper))

Command name:
- `apply-patch` (resolved from `vscode://codex/apply-patch`).
  (`codex_app_asar/.vite/build/main.js:531`)

Input (observed fields):
- `cwd: string` (workspace path, used to resolve git worktree root)
- `diff: string` (unified diff text)
- `revert?: boolean`
- `target?: "unstaged" | "staged" | "staged-and-unstaged"` (default `"unstaged"`)
- `allowBinary?: boolean` (maps to `git apply --binary`)
- `env?: Record<string,string>` (passed through to git subprocess env)
- `origin?: string` (accepted by handler but removed before invoking implementation)
  (`codex_app_asar/.vite/build/main.js:531`, `codex_app_asar/.vite/build/main.js:372`)

Output (observed fields):
- `status: "success" | "partial-success" | "error"`
- `appliedPaths: string[]`
- `skippedPaths: string[]`
- `conflictedPaths: string[]`
- `execOutput?: { command: string, output: string }` (best-effort summary)
  (`codex_app_asar/.vite/build/main.js:372`, `codex_app_asar/.vite/build/main.js:371`)

Requirements interpretation:
- This contract is not part of the `codex app-server` Published Language (`docs/_generated/**`);
  it is versioned only by the desktop build and should be treated as an internal "Shell API".

## Responsibilities and orchestration

### Renderer UI: patch selection, behavior selection, and refresh

Patch text construction (scope narrowing):
- The renderer constructs a minimal patch from a larger diff depending on the UI action scope:
  - section: `buildSectionPatch(fullPatch)`
  - file: `buildFilePatch(fullPatch, path)`
  - hunk: `buildHunkPatch(fullPatch, path, hunkIndex)`
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2806`,
   `codex_app_asar/webview/assets/index-C4i7VkvA.js:2800`)

Behavior selection (action -> target/revert):
- `getApplyPatchBehavior(action, stageFilter)` maps UI intent to command parameters:
  - `action==="stage"` -> `{ target:"staged", revert:false }`
  - `action==="unstage"` -> `{ target:"staged", revert:true }`
  - otherwise (revert):
    - `stageFilter==="unstaged"` -> `{ target:"unstaged", revert:true }`
    - else -> `{ target:"staged-and-unstaged", revert:true }`
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2800`)

Two-step revert when viewing staged changes:
- If `action==="revert"` and `stageFilter==="staged"`, the renderer performs:
  1) `apply-patch` with `target:"staged"` (must be `status==="success"` to continue)
  2) `apply-patch` with `target:"unstaged"` (result can degrade to `partial-success`)
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2806`)

Read-model refresh policy (after mutation settles):
- After the mutation settles, the renderer:
  - aggregates all touched paths from `appliedPaths + skippedPaths + conflictedPaths`
  - if empty but a diff was provided, falls back to extracting paths from the diff text
  - triggers `refreshPathsFast([...paths])` and then `refetchGitChanges()`
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2806`)

Requirements interpretation:
- The renderer treats ApplyPatch as a command that produces an "affected paths" event payload.
- The immediate goal is UI consistency (invalidate/refresh) rather than deep domain modeling.

### Desktop Shell: apply-patch handler -> ApplyPatch service

Handler entry behavior:
- The VSCode handler map destructures and discards `origin` and forwards the remaining params into
  the implementation `vF(...)`.
  (`codex_app_asar/.vite/build/main.js:531`)

ApplyPatch service behavior (high-level):
- Resolve git worktree root from `cwd` and fail fast if not a git repo.
- Materialize the patch as a temp file (`patch.diff`) on the active host (local or remote).
- Execute `git apply` with flags derived from `{revert,target,allowBinary}` and parse output into
  `{applied, skipped, conflicted}` path sets.
- Return a status mapped from exit code and always cleanup temp files.
  (`codex_app_asar/.vite/build/main.js:372`)

## Policies and invariants (Desktop Shell)

### Precondition: `cwd` must resolve to a git repository

- The implementation looks up the worktree repository root from `cwd` and throws:
  `${cwd} is not a git repository` when absent.
  (`codex_app_asar/.vite/build/main.js:372`)

### Canonical invocation: always use `git apply --3way`

Observed command assembly:
- Base args start with `["apply", "--3way"]`.
- Optional flags:
  - `revert=true` adds `-R`
  - `allowBinary=true` adds `--binary`
  - `target==="staged"` adds `--cached`
  - `target==="staged-and-unstaged"` adds `--index`
  - patch file path appended last
  (`codex_app_asar/.vite/build/main.js:372`)

### Exit code mapping policy

- `0` -> `status:"success"`
- `1` -> `status:"partial-success"` (treated as allowed non-zero)
- other / aborted / unknown -> `status:"error"`
  (`codex_app_asar/.vite/build/main.js:372`)

### Revert-to-working-tree safety policy: temporary index + stage paths first

Conditional policy:
- When `revert=true` and `target==="unstaged"`, the implementation attempts to:
  - resolve the git index path via `git rev-parse --git-path index` (`hF` -> `IY`)
  - copy the index into the temp dir and set `GIT_INDEX_FILE` to that copy (`RY`)
  - stage only existing paths referenced by the diff into the temp index (`PY`)
  (`codex_app_asar/.vite/build/main.js:371`, `codex_app_asar/.vite/build/main.js:372`)

Requirements interpretation:
- This is an application-level policy to avoid mutating the user's real staging area while still
  improving the chances of a successful `git apply --3way -R` to the working tree.

### Output parsing and path classification

Observed behavior:
- The Desktop Shell parses combined stdout/stderr and classifies paths using regex patterns for:
  - clean apply: `Applied patch ... cleanly`
  - conflict: `Applied patch ... with conflicts`, `Applying patch ... with N rejects`, `U <path>`
  - skipped/error: `error: patch failed: <path>`, `patch does not apply`, index mismatch, binary
    patch errors, etc.
- Results are returned as sorted arrays.
  (`codex_app_asar/.vite/build/main.js:372` (`kY(...)`))

Invariant (implementation-level):
- The parser reconciles overlaps so a single path is not reported simultaneously as applied and
  skipped/conflicted.
  (`codex_app_asar/.vite/build/main.js:372`)

### Host awareness: local vs remote tempdir and file operations

Observed behavior:
- Tempdir creation:
  - local: `mkdtemp($TMPDIR/codex-apply-*)`
  - remote: `mktemp -d "${TMPDIR:-/tmp}/codex-apply-XXXXXX"` executed via SSH wrapper `Xl`
  (`codex_app_asar/.vite/build/main.js:372`)
- Writing and deleting the patch file:
  - local: filesystem write/rm
  - remote: `cat > <path>` and `rm -rf <dir>` executed via `Xl`
  (`codex_app_asar/.vite/build/main.js:372`)

Requirements interpretation:
- ApplyPatch is implemented as a host-aware infrastructure operation: temp artifacts are created
  on the active host (local or remote). The `git` command runner is invoked with the same
  `hostConfig` parameter, implying it can be host-aware as well.

## Relationship to open-source `codex` (analogy)

Observed open-source behavior:
- `codex_git::apply_git_patch` writes the diff to a temp file, runs `git apply --3way`, and parses
  stdout/stderr into applied/skipped/conflicted paths. (`codex/codex-rs/utils/git/src/apply.rs:41`)
- For revert (in the CLI implementation), the helper stages referenced paths first to avoid index
  mismatch on reverse apply. (`codex/codex-rs/utils/git/src/apply.rs:320`)
- The CLI `codex apply <task_id>` uses this helper to apply an agent-provided diff.
  (`codex/codex-rs/chatgpt/src/apply_command.rs:21`)

Requirements interpretation:
- Desktop `apply-patch` is a shell-level analogue to the CLI helper:
  - same core primitive: `git apply` + output parsing
  - desktop adds UI-facing targets (`--cached` / `--index`) and a temporary-index strategy for a
    narrower revert scenario (`revert && target==="unstaged"`).

## Observability and reproduction (selected)

```bash
# Main: handler map entry
rg -n 'apply-patch\":async' codex_app_asar/.vite/build/main.js

# Main: ApplyPatch implementation and helpers
rg -n 'function vF\\(|function kY\\(|function MY\\(|function PY\\(|function hF\\(|rev-parse\",\"--git-path\"' \
  codex_app_asar/.vite/build/main.js

# Renderer: behavior selection + apply command orchestration
rg -n 'function getApplyPatchBehavior\\(|function useApplyPatch\\(' \
  codex_app_asar/webview/assets/index-C4i7VkvA.js

# Open-source analogue: git apply helper and CLI apply
rg -n 'apply_git_patch|parse_git_apply_output|stage_paths' codex/codex-rs/utils/git/src/apply.rs
rg -n 'run_apply_command|apply_git_patch' codex/codex-rs/chatgpt/src/apply_command.rs
```

## Open questions / assumptions

- Assumption: `env` is an optional, internal-only parameter used by the Desktop Shell command
  runner; the current renderer call sites appear to pass only `{cwd,diff,revert,target}`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2806`, `codex_app_asar/.vite/build/main.js:372`)
