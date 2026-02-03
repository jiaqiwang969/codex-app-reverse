# File IO + “Open in Editor” Endpoints (`read-file*`, `read-git-file-binary`, `open-file`, `find-files`)

Codex Desktop exposes several filesystem- and git-related helpers over the internal
`vscode://codex/*` RPC bridge. These are used by the renderer for UI features like:
- rendering local images referenced from Markdown
- opening a file/line in an external editor
- searching the workspace for config files

These helpers live in the Electron *main process* (not the Rust `codex app-server`).

See also:
- `docs/25-vscode-protocol-rpc-bridge.md`
- `docs/26-workspace-roots-and-cwd.md` (workspace root selection that influences these calls)

## Path Resolution: `resolveOpenFilePath`

Many endpoints call `resolveOpenFilePath(path, workspaceRoot)` to turn UI-provided strings into
an absolute filesystem path.

Observed behavior:
- strips leading `a/` or `b/` (unified diff prefixes) before normalizing
- if the input is already “absolute” (or workspaceRoot is missing), returns it as-is
- otherwise joins the path under the current workspace root and returns that joined path
- includes a fallback that avoids double-root segments when the incoming path already contains
  the workspace folder name

Anchor:
- `codex_app_asar/.vite/build/main.js:531` (`resolveOpenFilePath(...) { ... }`)

## `read-file`

Main handler:
- `codex_app_asar/.vite/build/main.js:531` (`"read-file": async ({ path }) => ...`)

Behavior:
- resolves a path with `resolveOpenFilePath(path, getWorkspaceRoot())`
- reads as text via the host-aware fs wrapper (`Ze.readFile(..., hostConfig)`)
- returns `{ contents: string }`

## `read-file-binary`

Main handler:
- `codex_app_asar/.vite/build/main.js:531` (`"read-file-binary": async ({ path }) => ...`)

Behavior:
- resolves a path with `resolveOpenFilePath(path, getWorkspaceRoot())`
- reads bytes and returns base64: `{ contentsBase64: string }`

Renderer usage example (Markdown images):
- if an `<img src>` is an absolute filesystem path, the renderer fetches bytes through
  `read-file-binary` and rewrites to a `data:` URL

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2500` (Markdown image component calls `useFetchFromVSCode("read-file-binary", ...)`)

## `read-git-file-binary`

Main handler:
- `codex_app_asar/.vite/build/main.js:531` (`"read-git-file-binary": async ({ cwd, path, ref }) => ...`)

Behavior summary:
- resolves the git repo root via `gitManager.getWorktreeRepository(cwd, hostConfig)`
- rejects paths that are absolute or escape (`..`)
- uses `git show` to read file bytes:
  - `ref==="head"` -> `git show HEAD:<path>`
  - else -> `git show :<path>` (index)
- returns base64 of raw stdout buffer (or `{ contentsBase64: null }` on any failure)

Anchor:
- `codex_app_asar/.vite/build/main.js:531` (`const c = ref==="head" ? \`HEAD:${s}\` : \`:${s}\`; await $e(root, ["show", c], ...)`)

Renderer usage example:
- “git-sourced” image references use `read-git-file-binary` instead of reading from disk

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2500` (image component calls `useFetchFromVSCode("read-git-file-binary", ...)`)

## `open-file`

Main handler:
- `codex_app_asar/.vite/build/main.js:531` (`"open-file": async ({ path, target, line, column, cwd, ... }) => ...`)

Behavior summary:
- resolves the path against the provided `cwd` (or current workspace root)
- selects an “open target” (VS Code / Cursor / Finder / Terminal / etc.) based on:
  - explicit `target`, or
  - detected installed targets + stored preference (`OPEN_IN_TARGET_PREFERENCES`)
- if a line is provided, passes `{line, column}` to the open-target runner (when supported)
- optional: persist preferred target per path (`persistPreferredTargetPath`)

Renderer usage example:
- code review assistant “Finding” cards include a button that calls `open-file` with `{ path, line }`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2500` (`const mt = useMutationFromVSCode("open-file")`)

## `find-files`

Main handler:
- `codex_app_asar/.vite/build/main.js:531` (`"find-files": async ({ query, cwd }) => ...`)

Behavior summary:
- runs a file search starting at `cwd` (or workspace root) and returns `{ files: [...] }`

Renderer usage example:
- used to locate local environment config files (query `"environment"`)

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2500` (`useFetchFromVSCode("find-files", { params: { query: "environment", cwd } })`)

