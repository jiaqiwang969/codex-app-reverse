# Fuzzy File Search (`fuzzyFileSearch`) and Cancellation Tokens

Codex Desktop uses an app-server JSON-RPC method `fuzzyFileSearch` to implement "search for a file
by name/path" across one or more root directories, with cancellation support for rapid typing.

This is a coupling point between the Electron renderer and the open-source `codex` backend
(`codex_file_search`).

## Renderer: Wrapper Adds a Stable Cancellation Token

The renderer app-server manager exposes:

- `fuzzyFileSearch(params)` -> JSON-RPC `fuzzyFileSearch`

It forces a stable cancellation token:

- `cancellationToken: "vscode-fuzzy-file-search"`

So repeated searches can cancel the previous in-flight search on the backend.

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`fuzzyFileSearch(Ye){ return sendRequest(\"fuzzyFileSearch\", { ...Ye, cancellationToken: \"vscode-fuzzy-file-search\" }) }`)

## Protocol Shapes (Generated JSON Schema)

Params:
- `docs/_generated/app-server-schema/FuzzyFileSearchParams.json`
  - `query: string`
  - `roots: string[]`
  - `cancellationToken?: string | null`

Response:
- `docs/_generated/app-server-schema/FuzzyFileSearchResponse.json`
  - `files: FuzzyFileSearchResult[]`

Each result includes:
- `root: string`
- `path: string`
- `file_name: string`
- `score: number`
- `indices?: number[] | null` (match indices for UI highlighting)

## Open-Source Implementation (`codex`)

### App-server handler: per-token cancellation

The app-server handler keeps a map of pending searches keyed by `cancellation_token`:

- if a new request arrives with the same token, it flips the previous request's `AtomicBool` to
  cancel the worker threads for the previous search.
- after the search completes, it removes the entry if it still owns the current flag.

Anchors:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:4620` (`fuzzy_file_search`)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:4627` (cancel previous pending search for same token)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:4647` (cleanup entry when done)

Behavior details:
- empty `query` -> returns `files: []`
- empty `roots` -> returns `files: []`

### Search engine: `codex_file_search`

The actual fuzzy matching is implemented by `codex_file_search` (in this repo as `codex/codex-rs/file-search`):

- app-server uses a fixed match limit of 50 and up to 12 worker threads
- `compute_indices: true` (so UI can highlight the matched characters)
- `respect_gitignore: true` (inherited default)
- results are sorted by score desc, then path asc

Anchors:
- `codex/codex-rs/app-server/src/fuzzy_file_search.rs:11` (`MATCH_LIMIT = 50`, `MAX_THREADS = 12`)
- `codex/codex-rs/app-server/src/fuzzy_file_search.rs:18` (`run_fuzzy_file_search`)
- `codex/codex-rs/app-server/src/fuzzy_file_search.rs:54` (`file_search::run(...)` with `compute_indices: true`)
- `codex/codex-rs/file-search/src/lib.rs:90` (`FileSearchOptions` includes `respect_gitignore`)
- `codex/codex-rs/file-search/src/lib.rs:287` (`pub fn run(...)` accepts `cancel_flag`)

