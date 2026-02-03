# M-25 `vscode://codex/*` RPC Bridge (Renderer <-> Main) - DDD Requirements Mirror

This document mirrors `docs/25-vscode-protocol-rpc-bridge.md` by re-walking the renderer and main
bundles and translating the `vscode://codex/<method>` request/response bridge into DDD-oriented
integration requirements.

## Sources and traceability

Primary source notes:
- `docs/25-vscode-protocol-rpc-bridge.md`

Desktop artifacts (extracted asar):
- Renderer-side fetch proxy + RPC helpers:
  `codex_app_asar/webview/assets/index-C4i7VkvA.js:180`
  (`class WebFetchWrapper`, `useFetchFromVSCode`, `fetchFromVSCode`, `useMutationFromVSCode`)
- Main-side VSCode scheme prefix + fetch wrapper:
  `codex_app_asar/.vite/build/main.js:531` (`wO="vscode://codex/"`, `class lce`, `handleVsCodeFetchRequest`)
- Main-side handler-map dispatch for VSCode methods:
  `codex_app_asar/.vite/build/main.js:531` (`handleVSCodeRequest(...)` uses `this.handlers[method](...)`)
- Desktop-internal message routing for fetch messages:
  `codex_app_asar/.vite/build/main.js:533` (`case"fetch"`, `case"cancel-fetch"`, `case"fetch-stream"`, `case"cancel-fetch-stream"`)

Related background (desktop message protocol):
- `docs/14-electron-message-protocol.md` (DDD mirror: `docs/M-14-electron-message-protocol.md`)

## Bounded contexts and purpose

Primary bounded contexts involved:
- Renderer UI (Webview Client)
- Desktop Shell (Electron main process)

Supporting contexts (invoked through handler map; not expanded in this document):
- File System + OS Dialogs (open/read, save dialogs, open-in-targets)
- Local Git and GitHub helpers
- Workspace Root Management
- Skills Installation/Removal (see `docs/M-24-recommended-skills-installation.md`)

Purpose (this layer):
- Provide a desktop-internal RPC surface for "desktop services" that are intentionally *not* part
  of the `codex app-server` Published Language.
- Allow the renderer to invoke these services using a VSCode-like URL scheme:
  `vscode://codex/<method>` with a JSON request body and a JSON response.

DDD framing:
- This bridge is an internal Application Service API inside the Desktop Shell bounded context.
- It behaves like an Anti-Corruption Layer (ACL) between the renderer and a set of heterogeneous
  adapters (filesystem, OS integrations, git tooling), without exposing those adapters directly to
  the renderer.

## Published language and integration contracts

### Contract: VSCode scheme request envelope

Renderer contract (client-side):
- Invoke a method by POSTing to `vscode://codex/<method>` with a JSON-serialized request body.
  (`fetchFromVSCode(...)` uses `WebFetchWrapper.getInstance().post(\`vscode://codex/${method}\`, JSON.stringify(params))`)
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:180`)

Main contract (server-side):
- Identify internal RPC requests by URL prefix match: `url.startsWith("vscode://codex/")`.
  (`codex_app_asar/.vite/build/main.js:531`)
- Route to handler `handleVSCodeRequest(originWebContents, method, params)` and return:
  - success: `{ type:"fetch-response", responseType:"success", status:200, bodyJsonString: JSON.stringify(result) }`
  - error: `{ type:"fetch-response", responseType:"error", status:432, error: <message> }`
  (`codex_app_asar/.vite/build/main.js:531`)

Requirements interpretation:
- The Published Language for this API is implicit (string `method` + free-form JSON `params` +
  JSON result), and is versioned only by the desktop app build (no schema surfaced in
  `docs/_generated/app-server-schema/**`).

### Contract: desktop-internal transport messages (renderer <-> main)

Transport messages (renderer -> main):
- `fetch` (request/response)
- `cancel-fetch` (cancellation)
- `fetch-stream` / `cancel-fetch-stream` (streaming variant)
(`codex_app_asar/webview/assets/index-C4i7VkvA.js:180`, `codex_app_asar/.vite/build/main.js:533`)

Transport messages (main -> renderer):
- `fetch-response`
- `fetch-stream-event` / `fetch-stream-error` / `fetch-stream-complete`
(`codex_app_asar/webview/assets/index-C4i7VkvA.js:180`)

## Responsibilities and orchestration

### Renderer UI: WebFetchWrapper (request correlation + cancellation)

Observed behavior:
- Generates a monotonic string `requestId` (incrementing counter) per request, stores a pending
  promise resolver, and dispatches a `fetch` message over the desktop message bus.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:180`)
- If an AbortSignal is provided, registers an `abort` listener that dispatches `cancel-fetch`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:180`)
- Resolves/rejects the pending promise on `fetch-response`:
  - `responseType:"success"` parses `bodyJsonString` as JSON
  - `responseType:"error"` rejects with `FetchError(error, status)`
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:180`)

### Renderer UI: `useFetchFromVSCode` / `useMutationFromVSCode` / `fetchFromVSCode`

Observed behavior:
- `useFetchFromVSCode(method, opts)` is a React Query wrapper:
  - always POSTs to `vscode://codex/<method>` with JSON params (even for reads)
  - derives a query key from `["vscode", method, JSON.stringify(params)]`
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:180`)
- `useMutationFromVSCode(method)` POSTs similarly and returns `.body` as the mutation result.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:180`)
- `fetchFromVSCode(method, {params, select, signal}?)` is a direct helper that returns the parsed
  body (optionally mapped via `select`).
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:180`)

Requirements interpretation:
- The renderer treats the VSCode scheme API as a uniform JSON endpoint surface and applies CQRS
  conventions at the call site (React Query "queries" vs "mutations"), even though the transport
  itself is always a POST.

### Desktop Shell: message handler -> fetch wrapper

Observed behavior:
- The Desktop Shell routes desktop-internal messages to a fetch wrapper:
  - `fetch` -> `fetchWrapper.handleRequest(...)`
  - `cancel-fetch` -> `fetchWrapper.cancelRequest(...)`
  - `fetch-stream` -> `fetchWrapper.handleStreamRequest(...)`
  - `cancel-fetch-stream` -> `fetchWrapper.cancelStreamRequest(...)`
  (`codex_app_asar/.vite/build/main.js:533`)

### Desktop Shell: fetch wrapper routes by URL scheme

Observed behavior:
- Distinguishes internal RPC from network fetch by prefix:
  - `vscode://codex/` -> internal handler map dispatch
  - `http(s)://...` -> `Electron.net.fetch` (with additional policies outside this doc's scope)
  (`codex_app_asar/.vite/build/main.js:531`)

## Commands, queries, policies, and invariants

### Policy: handler-map dispatch by string method

Observed behavior:
- `handleVSCodeRequest(origin, method, params)` dispatches by method name:
  `this.handlers[method]({ ...params, origin })`.
  (`codex_app_asar/.vite/build/main.js:531`)
- If a method is not implemented (signaled by an internal sentinel error type), the bridge
  rethrows as `"<method> not implemented in Electron."`. (`codex_app_asar/.vite/build/main.js:531`)

Requirements interpretation:
- Method names are the primary compatibility surface. Adding/removing/renaming methods is a
  breaking change for the renderer unless the renderer is updated in lockstep.

### Invariant: request correlation via requestId

Observed behavior:
- Both request and response messages carry `requestId`; the renderer maintains a pending map and
  drops responses without a pending request.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:180`)

### Invariant: streaming fetch is not implemented (Electron shell)

Observed behavior:
- Main-side `handleStreamRequest(...)` responds with `fetch-stream-error` and a message:
  "Streaming fetch is not implemented in the Electron shell."
  (`codex_app_asar/.vite/build/main.js:531`)

Requirements interpretation:
- Any renderer feature relying on `fetch-stream` must tolerate a hard failure in the Electron
  desktop runtime (unless implemented in a future build).

## Observed endpoint surface (renderer-referenced)

This list is derived from a static scan of the renderer bundle for `useFetchFromVSCode(...)`,
`fetchFromVSCode(...)`, and `useMutationFromVSCode(...)`. It is an "observed client contract" (what
the renderer attempts to call), not a guarantee that every endpoint is implemented in the main
handler map.

### Query-style endpoints (useFetchFromVSCode / fetchFromVSCode)

`account-info`
`active-workspace-roots`
`automation-run-archive`
`child-processes`
`codex-agents-md`
`codex-home`
`developer-instructions`
`extension-info`
`find-files`
`generate-pull-request-message`
`generate-thread-title`
`get-configuration`
`get-copilot-api-proxy-info`
`get-global-state`
`gh-cli-status`
`gh-pr-status`
`git-merge-base`
`git-origins`
`has-custom-cli-executable`
`ide-context`
`inbox-items`
`is-copilot-api-available`
`list-automations`
`list-pending-automation-run-threads`
`list-pinned-threads`
`local-environment`
`local-environments`
`locale-info`
`mcp-codex-config`
`open-in-targets`
`openai-api-key`
`os-info`
`paths-exist`
`pending-automation-runs`
`prepare-worktree-snapshot`
`read-file`
`read-file-binary`
`read-git-file-binary`
`recommended-skills`
`set-global-state`
`set-pinned-threads-order`
`set-thread-pinned`
`third-party-notices`
`upload-worktree-snapshot`
`workspace-root-options`

### Command-style endpoints (useMutationFromVSCode)

`add-workspace-root-option`
`apply-patch`
`automation-create`
`automation-delete`
`automation-run-delete`
`automation-run-now`
`automation-update`
`codex-agents-md-save`
`gh-pr-create`
`git-checkout-branch`
`git-create-branch`
`git-push`
`install-recommended-skill`
`local-environment-config-save`
`open-file`
`remove-skill`
`set-configuration`
`set-global-state`
`set-preferred-app`

## Observability and reproduction (selected)

```bash
# Renderer: WebFetchWrapper + request/response message types
rg -n "class WebFetchWrapper" codex_app_asar/webview/assets/index-C4i7VkvA.js
rg -n 'dispatchMessage\\(\"fetch\"|\"cancel-fetch\"|\"fetch-stream\"|\"cancel-fetch-stream\"' \
  codex_app_asar/webview/assets/index-C4i7VkvA.js
rg -n 'subscribe\\(\"fetch-response\"|\"fetch-stream-event\"|\"fetch-stream-error\"|\"fetch-stream-complete\"' \
  codex_app_asar/webview/assets/index-C4i7VkvA.js

# Renderer: VSCode scheme helpers
rg -n "useFetchFromVSCode\\(|useMutationFromVSCode\\(|fetchFromVSCode\\(" \
  codex_app_asar/webview/assets/index-C4i7VkvA.js

# Main: fetch message routing
rg -n 'case\"fetch\"|case\"cancel-fetch\"|case\"fetch-stream\"|case\"cancel-fetch-stream\"' \
  codex_app_asar/.vite/build/main.js

# Main: VSCode scheme prefix and dispatch
rg -n 'wO=\"vscode://codex/\"|isVsCodeFetchRequest\\(|handleVsCodeFetchRequest\\(|handleVSCodeRequest\\(' \
  codex_app_asar/.vite/build/main.js

# Re-derive the observed endpoint lists from the renderer bundle
python - <<'PY'
import re
from pathlib import Path
s = Path("codex_app_asar/webview/assets/index-C4i7VkvA.js").read_text("utf-8", errors="replace")
query = set(re.findall(r'(?:useFetchFromVSCode|fetchFromVSCode)\\(\"([^\"]+)\"', s))
mut = set(re.findall(r'useMutationFromVSCode\\(\"([^\"]+)\"', s))
print("query_endpoints", len(query))
print("\\n".join(sorted(query)))
print("\\nmutation_endpoints", len(mut))
print("\\n".join(sorted(mut)))
PY
```

## Open questions

- Is there an explicit versioning strategy for the `vscode://codex/*` method surface (beyond
  shipping the renderer and main in lockstep)?
- Should the Electron shell implement `fetch-stream` (currently returns a hard error), or should
  the renderer avoid stream fetch usage in desktop builds?
