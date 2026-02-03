# M-28 Worktree Snapshot (Tarball + Upload) - DDD Requirements Mirror

This document mirrors `docs/28-worktree-snapshot-tarball-upload.md` by re-walking the renderer and
main-process artifacts implementing `vscode://codex/prepare-worktree-snapshot` and
`vscode://codex/upload-worktree-snapshot`, then translating the behavior into DDD-oriented
integration requirements for exporting a local repository snapshot to a server-provided upload
URL.

## Sources and traceability

Primary source notes:
- `docs/28-worktree-snapshot-tarball-upload.md`

Desktop artifacts (extracted asar):
- VSCode-scheme handler map entries:
  `codex_app_asar/.vite/build/main.js:531`
  (`"prepare-worktree-snapshot":async(...)=>hZ(...)`, `"upload-worktree-snapshot":async(...)=>gZ(...)`)
- Snapshot creation implementation + helpers:
  `codex_app_asar/.vite/build/main.js:381`
  (`hZ`, `XY` repo-size guard, `dZ` tar writer, `fZ` ls-files enumerator, `mZ` remote parser)
- Upload implementation:
  `codex_app_asar/.vite/build/main.js:381` (`gZ`)

Renderer artifacts (cloud task creation flow that uses these endpoints):
- Local worktree snapshot orchestration:
  `codex_app_asar/webview/assets/index-C4i7VkvA.js:2500`
  (calls `prepare-worktree-snapshot` then `upload-worktree-snapshot`)
- Server API calls to obtain an upload URL and finalize:
  `codex_app_asar/webview/assets/index-C4i7VkvA.js:224`
  (`createWorktreeSnapshotUploadUrl`, `finishWorktreeSnapshotUpload`)

Related transport:
- VSCode scheme RPC bridge: `docs/M-25-vscode-protocol-rpc-bridge.md`

## Bounded contexts and purpose

Primary bounded contexts involved:
- Renderer UI (Webview Client)
- Desktop Shell (Electron main process)

External systems (invoked via adapters):
- System `git` binary (repository metadata + file enumeration + optional archive)
- System `tar` binary (tarball creation for working tree snapshots)
- HTTP client (Node `fetch`) to upload tarball to a server-provided URL
- Local filesystem tempdir (tarball materialization)

Purpose (this layer):
- Convert a local repository state into a portable archive (`.tar.gz`) and upload it to a
  server-provided URL as part of "cloud task creation" from a local workspace.

DDD framing:
- "Worktree Snapshot Export" is an application-level integration capability spanning contexts:
  - Renderer: orchestrates user intent ("create cloud task from local repo")
  - Desktop Shell: executes privileged local effects (git/tar/FS, upload)
  - Cloud Service: issues upload URLs and accepts finalization metadata

## Ubiquitous language (local to this layer)

Term: Worktree Snapshot
- Definition: A point-in-time archive representing either:
  - a named branch state ("branch snapshot"), or
  - the working tree contents including untracked files ("working tree snapshot").
  (`codex_app_asar/.vite/build/main.js:381` (`hZ`, `fZ`, `dZ`))

Term: Snapshot Branch
- Definition: A branch name optionally supplied to snapshot creation. When provided, the snapshot
  is generated via `git archive` from that ref.
  (`codex_app_asar/.vite/build/main.js:381` (`hZ`))

Term: Tarball
- Definition: A temporary `.tar.gz` file created in the OS temp dir and uploaded via HTTP PUT.
  (`codex_app_asar/.vite/build/main.js:381` (`hZ`, `gZ`))

Term: Upload URL
- Definition: A server-provided URL used for direct tarball upload (renderer obtains it via
  `createWorktreeSnapshotUploadUrl`).
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:224`, `codex_app_asar/webview/assets/index-C4i7VkvA.js:2500`)

Term: File ID / ETag (server-side identifiers)
- Definition: Identifiers returned by the cloud service for the uploaded snapshot, used to attach
  the snapshot to a cloud task.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:224`, `codex_app_asar/webview/assets/index-C4i7VkvA.js:2500`)

## Desktop-internal command contracts (VSCode scheme)

These commands are implemented by the Desktop Shell handler map and invoked from the renderer via
the VSCode scheme bridge (`vscode://codex/<method>`; see `docs/M-25-vscode-protocol-rpc-bridge.md`).

### Command: `prepare-worktree-snapshot`

Handler (shape observed):
- Input: `{ gitRoot: string, snapshotBranch?: string | null }`
- Output: metadata object describing the created tarball:
  `{ tarballPath, tarballFilename, tarballSize, repoName, branch, snapshotBranch, commitSha, remotes, contentType }`
  (`codex_app_asar/.vite/build/main.js:531`, `codex_app_asar/.vite/build/main.js:381`)

Preconditions / failures:
- If `gitRoot` is missing, the handler throws `gitRoot is required`.
  (`codex_app_asar/.vite/build/main.js:531`)
- If invoked with a remote host config (SSH), snapshot creation is rejected:
  `Cannot create a worktree snapshot on a remote host`.
  (`codex_app_asar/.vite/build/main.js:381`)

### Command: `upload-worktree-snapshot`

Handler (shape observed):
- Input: `{ tarballPath: string, uploadUrl: string, contentLength: number, contentType: string }`
- Output: `{ success: true }` on success, `{ success: false }` on failure.
  (`codex_app_asar/.vite/build/main.js:531`)

Failure semantics:
- The handler catches upload errors, logs them, and returns `{ success: false }` without a
  structured error payload.
  (`codex_app_asar/.vite/build/main.js:531`)

Requirements interpretation:
- These commands are not part of the Rust `codex app-server` Published Language
  (`docs/_generated/**`); they are internal Desktop Shell APIs for privileged local operations.

## Responsibilities and orchestration

### Renderer UI: cloud task creation uses snapshot export

Observed orchestration (renderer-side):
- Determine a local `gitRoot` from a repo origin URL (`gitRootForOriginUrl(...)`).
- Call `prepare-worktree-snapshot` with:
  - `gitRoot`
  - `snapshotBranch` when the starting state is a branch; otherwise `null`.
- Request an upload URL from the cloud service:
  - `createWorktreeSnapshotUploadUrl({ repoName, filename, contentType, anticipatedFileSize })`
  - then upload via `upload-worktree-snapshot({ tarballPath, uploadUrl, contentLength, contentType })`
- Finalize with the cloud service:
  - `finishWorktreeSnapshotUpload({ fileId, etag })`
- Attach the returned `file_id` as a repo input to the cloud task (kind `local_worktree`).
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2500`,
   `codex_app_asar/webview/assets/index-C4i7VkvA.js:224`)

DDD framing:
- The renderer acts as an application orchestrator coordinating:
  - Desktop Shell commands (local effects)
  - Cloud Service APIs (upload URL issuance + finalization)
  - A resulting "Cloud Task" command payload including a reference to the uploaded snapshot.

### Desktop Shell: snapshot creation and upload services

Observed responsibilities:
- Snapshot creation (`hZ`):
  - Validate constraints (local-only host, repo size limit).
  - Gather repo identity metadata (branch, commit SHA, remotes).
  - Generate a tarball in OS tempdir using either `git archive` or `tar` + `git ls-files`.
  - Return metadata required by the renderer to obtain an upload URL and perform the upload.
  (`codex_app_asar/.vite/build/main.js:381`)
- Upload (`gZ`):
  - Stream a local tarball file via HTTP PUT to a server-provided URL.
  - Ensure best-effort cleanup of the tarball regardless of upload outcome.
  (`codex_app_asar/.vite/build/main.js:381`)

## Policies and invariants (Desktop Shell)

### Local-only policy (no remote host configs)

- Snapshot creation rejects remote host configs:
  `Cannot create a worktree snapshot on a remote host`.
  (`codex_app_asar/.vite/build/main.js:381`)

Requirements interpretation:
- "Worktree snapshot upload" is treated as a local-workspace capability; remote workspaces may
  require different mechanics (not implemented here).

### Repository size guard (prevent oversized uploads)

Observed behavior:
- Snapshot creation runs `git count-objects -v`, derives an approximate repository size from
  `size` + `size-pack`, and enforces a maximum of `sY=200*1024*1024` bytes (200 MiB).
  (`codex_app_asar/.vite/build/main.js:379` (`XY(...)`, `sY=200*1024*1024`))

Failure message:
- `Repository is too large (<size>). Maximum allowed size is <limit>.`
  (`codex_app_asar/.vite/build/main.js:379`)

### Snapshot mode policy (branch vs working tree)

Branch snapshot:
- Trigger: `snapshotBranch` is non-empty.
- Implementation: `git archive --format=tar.gz -o <tarballPath> <snapshotBranch>`.
- Implication: Untracked files and ignored files are excluded by construction.
  (`codex_app_asar/.vite/build/main.js:381` (`hZ`))

Working tree snapshot:
- Trigger: `snapshotBranch` is empty or null.
- File selection: `git ls-files --cached --others --exclude-standard -z`
  (tracked + untracked, excluding ignored).
- Archive creation: spawn `tar --null -czf <tarballPath> -C <gitRoot> --files-from -` and feed
  the NUL-separated path list on stdin.
  (`codex_app_asar/.vite/build/main.js:381` (`fZ`, `dZ`, `hZ`))

### Metadata policy (repo identity for server-side association)

Observed metadata extraction:
- `commitSha`: `git rev-parse HEAD`
- `branch`: `git rev-parse --abbrev-ref HEAD` (null when detached)
- `remotes`: parsed from `git remote -v` and keeping push URLs by remote name
  (`codex_app_asar/.vite/build/main.js:381` (`_u`, `mZ`, `hZ`))

Return fields (observed):
- `snapshotBranch` returned as `snapshotBranch ?? branch ?? commitSha` (fallback semantics).
  (`codex_app_asar/.vite/build/main.js:381` (`hZ`))

### Cleanup invariant: tarball is ephemeral

Observed behavior:
- Upload always attempts to delete `tarballPath` in a `finally` block (best-effort):
  `unlink(tarballPath).catch(()=>{})`.
  (`codex_app_asar/.vite/build/main.js:381` (`gZ`))

Requirements interpretation:
- The tarball should be treated as a single-use artifact. Retrying upload generally requires
  calling `prepare-worktree-snapshot` again to recreate a tarball.

### Upload headers and storage compatibility

Observed headers:
- `Content-Type: <contentType>`
- `Content-Length: <contentLength>`
- `x-ms-blob-type: BlockBlob`
  (`codex_app_asar/.vite/build/main.js:381` (`gZ`))

Interpretation (explicitly an inference):
- The `x-ms-blob-type` header is consistent with Azure Blob Storage signed upload URLs.

## Observability and reproduction (selected)

```bash
# Renderer: cloud task flow uses both endpoints
rg -n 'prepare-worktree-snapshot|upload-worktree-snapshot' \
  codex_app_asar/webview/assets/index-C4i7VkvA.js

# Renderer: server APIs to get upload URL and finalize
rg -n 'createWorktreeSnapshotUploadUrl|finishWorktreeSnapshotUpload|worktree_snapshots' \
  codex_app_asar/webview/assets/index-C4i7VkvA.js

# Main: handler map entries
rg -n 'prepare-worktree-snapshot|upload-worktree-snapshot' \
  codex_app_asar/.vite/build/main.js

# Main: snapshot + upload implementations and key policies
rg -n 'async function hZ\\(|async function gZ\\(|async function XY\\(|const sY=200\\*1024\\*1024|wn\\.spawn\\(\"tar\"' \
  codex_app_asar/.vite/build/main.js
```

## Open questions / assumptions

- Assumption: `contentType` is always `"application/gzip"` in the current implementation, but it
  is still passed explicitly through the upload command for flexibility.
  (`codex_app_asar/.vite/build/main.js:381` (`hZ` returns `contentType:"application/gzip"`,
   `gZ` accepts `contentType`))
