# Worktree Snapshot: Tarball + Upload (`prepare-worktree-snapshot`, `upload-worktree-snapshot`)

Codex Desktop can create a “worktree snapshot” tarball from a local git repository and upload it
to a server-provided URL. This is implemented as two `vscode://codex/*` endpoints:

- `vscode://codex/prepare-worktree-snapshot` -> creates a `.tar.gz` on disk and returns metadata
- `vscode://codex/upload-worktree-snapshot` -> HTTP PUT uploads the tarball, then deletes it

These endpoints are part of the internal VSCode RPC bridge (renderer -> main), not the Rust
`codex app-server` JSON-RPC protocol.

See also:
- `docs/25-vscode-protocol-rpc-bridge.md`

## Renderer Call Site (Cloud Task Creation)

The renderer uses this flow when creating a “cloud task” from a local repo:
1. Determine `gitRoot` for the repo (via origin URL mapping).
2. Call `prepare-worktree-snapshot` (optionally passing a branch name).
3. Call a server API to get an upload URL (`createWorktreeSnapshotUploadUrl`).
4. Call `upload-worktree-snapshot` to PUT the tarball to that URL.
5. Call a server API to finalize (`finishWorktreeSnapshotUpload`) and attach returned `file_id`.

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2500` (cloud task creation; calls both endpoints in sequence)

## `prepare-worktree-snapshot` (Main Process)

Handler:
- `codex_app_asar/.vite/build/main.js:531` (`"prepare-worktree-snapshot": async ({ gitRoot, snapshotBranch }) => hZ(...)`)

Implementation:
- `codex_app_asar/.vite/build/main.js:381` (`async function hZ(gitRoot, snapshotBranch, hostConfig) { ... }`)

Behavior summary:
- Rejects remote host configs (SSH): `Cannot create a worktree snapshot on a remote host`.
- Collects repo metadata:
  - `commitSha`: `git rev-parse HEAD`
  - `branch`: `git rev-parse --abbrev-ref HEAD` (null if detached)
  - `remotes`: parsed from `git remote -v` (push URLs)
- Creates a tarball in the OS temp dir named like:
  - `<repoName>-snapshot-<timestamp>.tar.gz`
- Two snapshot modes:
  - **Branch snapshot** (when `snapshotBranch` is provided and non-empty):
    - uses `git archive --format=tar.gz -o <tarball> <snapshotBranch>`
    - excludes untracked/ignored files by construction
  - **Working tree snapshot** (when `snapshotBranch` is null/empty):
    - enumerates files with `git ls-files --cached --others --exclude-standard -z`
      (tracked + untracked, excluding ignored)
    - shells out to `tar --null -czf <tarball> -C <gitRoot> --files-from -`
      and feeds the NUL-separated file list on stdin
- Returns:
  - `tarballPath`, `tarballFilename`, `tarballSize`, `repoName`
  - `branch`, `snapshotBranch` (falls back to branch or commit sha)
  - `commitSha`, `remotes`, `contentType: "application/gzip"`

## `upload-worktree-snapshot` (Main Process)

Handler:
- `codex_app_asar/.vite/build/main.js:531` (`"upload-worktree-snapshot": async ({ tarballPath, uploadUrl, ... }) => gZ(...)`)

Implementation:
- `codex_app_asar/.vite/build/main.js:381` (`async function gZ({ tarballPath, uploadUrl, ... }) { ... }`)

Behavior summary:
- Streams the tarball file in an HTTP `PUT` to `uploadUrl` using `fetch(...)`.
- Sets headers:
  - `Content-Type`
  - `Content-Length`
  - `x-ms-blob-type: BlockBlob` (suggests an Azure Blob Storage signed upload URL)
- On completion (success or failure), it:
  - destroys the read stream
  - attempts to delete `tarballPath` (best-effort cleanup)

