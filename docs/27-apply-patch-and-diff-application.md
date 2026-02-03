# `apply-patch` (vscode://codex/apply-patch)

Codex Desktop implements a *non-JSON-RPC* endpoint `vscode://codex/apply-patch` used by the
renderer to stage/unstage/revert hunks by applying a unified diff via the system `git` binary.

This is part of the “VSCode protocol RPC bridge” (renderer -> main) rather than the Rust
`codex app-server` protocol.

See also:
- `docs/25-vscode-protocol-rpc-bridge.md`
- `docs/19-git-worker-api.md` (separate `git` worker surface)

## Endpoint Shape (Observed)

Request params (renderer -> main):
- `cwd: string` (workspace folder; must be inside a git repo)
- `diff: string` (unified diff text)
- `revert?: boolean` (maps to `git apply -R`)
- `target?: "unstaged" | "staged" | "staged-and-unstaged"` (defaults to `"unstaged"`)
- `allowBinary?: boolean` (maps to `git apply --binary`)
- `origin?: string` (accepted by main handler but stripped before executing)

Response (main -> renderer):
- `status: "success" | "partial-success" | "error"`
- `appliedPaths: string[]`
- `skippedPaths: string[]`
- `conflictedPaths: string[]`
- `execOutput?: { command: string, output: string }` (best-effort summary)

Anchors:
- endpoint handler map: `codex_app_asar/.vite/build/main.js:531` (`"apply-patch": async ({ origin, ...n }) => vF(...)`)
- implementation: `codex_app_asar/.vite/build/main.js:372` (`async function vF(...) { ... }`)

## Renderer Usage: Staging/Unstaging/Reverting Hunks

Renderer defines `useApplyPatch(...)`, which:
- uses `useMutationFromVSCode("apply-patch")`
- builds a *subset* patch (section/file/hunk) from a full diff
- calls `apply-patch` with `{ cwd, diff, revert, target }`
- refreshes git-change state and re-reads touched paths after completion

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2806` (`function useApplyPatch(...) { ... }`)

## Main Implementation: `git apply` + Output Parsing

High-level algorithm inside `vF` (`codex_app_asar/.vite/build/main.js:372`):
1. Resolve git repository root for `cwd` via `gitManager.getWorktreeRepository(...)`.
   - If not found: throws `${cwd} is not a git repository`.
2. Create a temp directory:
   - local: `mkdtemp($TMPDIR/codex-apply-*)`
   - remote (SSH host): `mktemp -d "${TMPDIR:-/tmp}/codex-apply-XXXXXX"`
3. Write `diff` to `<tempDir>/patch.diff`.
4. Special case: `revert=true && target==="unstaged"`
   - resolve git `index` path with `git rev-parse --git-path index` (`hF` / `IY`)
   - copy that index into `<tempDir>/index` and set `GIT_INDEX_FILE=<tempDir>/index`
   - “stage paths first” into the temp index via `git --no-optional-locks add -- <paths>` (`PY`)
   - this avoids mutating the *real* index while still enabling `git apply --3way -R` to work
5. Build `git apply` arguments:
   - base: `apply --3way`
   - `revert`: add `-R`
   - `allowBinary`: add `--binary`
   - `target==="staged"`: add `--cached` (apply to index only)
   - `target==="staged-and-unstaged"`: add `--index` (apply to both index and working tree)
   - finally append the patch file path
6. Execute git; treat exit code `1` as a “partial success” (allowed non-zero).
7. Parse stdout/stderr to group paths:
   - `kY(stdout, stderr)` recognizes VSCode-style `git apply` messages and returns:
     `{ appliedPaths, skippedPaths, conflictedPaths }`
8. Map exit codes to `status`:
   - `0` -> `success`
   - `1` -> `partial-success`
   - other / aborted -> `error`
9. Cleanup temp dir (local rm -rf; remote rm -rf).

Supporting helpers:
- path extraction from patch headers: `codex_app_asar/.vite/build/main.js:372` (`function MY(diff) { ... diff --git a/... b/... }`)
- “stage paths first” logic: `codex_app_asar/.vite/build/main.js:372` (`async function PY(gitRoot, diff, ...)`)
- remote execution wrapper: `codex_app_asar/.vite/build/main.js:372` (`async function Xl(hostConfig, cmd, ...)`)

## Coupling To Open-Source `codex`

Even though `apply-patch` is implemented in the Electron main process (not in Rust `app-server`),
its behavior mirrors the open-source CLI’s patch-application logic:
- unified diff application uses `git apply --3way` and parses stdout/stderr into
  applied/skipped/conflicted paths: `codex/codex-rs/utils/git/src/apply.rs:37`
- the CLI subcommand `codex apply <task_id>` uses the same `codex_git::apply_git_patch` helper:
  `codex/codex-rs/chatgpt/src/apply_command.rs:1`

Practical interpretation:
- the desktop app “owns” local working-tree/index mutation via `git` helpers (like `apply-patch`)
- the Rust backend (`codex app-server`) supplies *content* (suggested diffs / tool-driven edits),
  but the desktop UI still needs local git operations to stage/unstage/revert those edits

