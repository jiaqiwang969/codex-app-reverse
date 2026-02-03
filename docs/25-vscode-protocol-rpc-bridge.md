# `vscode://codex/*` RPC Bridge (Renderer <-> Main)

The desktop app includes a second (non-JSON-RPC) request/response channel besides `mcp-*`:
the renderer issues “VSCode-style” RPC calls by POSTing JSON to URLs of the form:

`vscode://codex/<method>`

The Electron main process intercepts these requests and executes an internal handler map.

This mechanism is used for “desktop services” that are not part of the `codex app-server` JSON-RPC
protocol: workspace roots, file read/open dialogs, git/GitHub helpers, recommended skills install,
etc.

## Renderer Side: `WebFetchWrapper` + `fetchFromVSCode`

Renderer bundle defines:
- `class WebFetchWrapper` that proxies network requests via the desktop message bus:
  - sends: `fetch`, `cancel-fetch`, `fetch-stream`, `cancel-fetch-stream`
  - receives: `fetch-response` (and stream events/errors/completion)
- `fetchFromVSCode(method, {params, select, signal}?)` which does:
  - `POST vscode://codex/<method>` with JSON body of `params`
  - returns parsed JSON result (`.body`)
- `useFetchFromVSCode(...)` / `useMutationFromVSCode(...)` wrappers around React Query.

Anchors:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:180` (`class WebFetchWrapper`, `function fetchFromVSCode`, `function useFetchFromVSCode`, `function useMutationFromVSCode`)

## Desktop Message Types

These are part of the desktop-internal message protocol (renderer <-> main):
- request: `fetch`, `fetch-stream`
- cancel: `cancel-fetch`, `cancel-fetch-stream`
- response: `fetch-response`

Main switch wiring:
- `codex_app_asar/.vite/build/main.js:533` (`case"fetch"`, `case"fetch-stream"`, etc.)

See also: `docs/14-electron-message-protocol.md`

## Main Side: Fetch Wrapper + VSCode Scheme Dispatch

The main process implements a fetch wrapper that:
- treats normal `http(s)` URLs as network fetches (Electron `net.fetch`)
- treats `vscode://codex/...` as **internal RPC** and routes to a handler map

Anchors:
- scheme prefix constant: `codex_app_asar/.vite/build/main.js:531` (`wO="vscode://codex/"`)
- fetch wrapper class: `codex_app_asar/.vite/build/main.js:531` (`class lce{ ... handleRequest(...) ... }`)
- response emission example: `codex_app_asar/.vite/build/main.js:531` (`type:"fetch-response"`)

## Observed Endpoint Surface (Renderer-Referenced)

The following endpoints are referenced by the renderer bundle (static scan).

### `useFetchFromVSCode` / `fetchFromVSCode` Endpoints (45)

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

### `useMutationFromVSCode` Endpoints (19)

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

## How This Couples To Open-Source `codex`

Some endpoints directly manipulate state that the `codex` backend consumes, e.g.:
- skills installation/removal (lands in `.codex/skills` or `$CODEX_HOME/skills`): see `docs/24-recommended-skills-installation.md`
- workspace root selection affects cwd/config layer resolution, which changes `skills/list` and other `codex app-server` behaviors

This bridge is therefore part of the “GUI shell” around `codex-cli`: it provides OS/UI services
that are not implemented inside the Rust `app-server` but are required for a full desktop
experience.
