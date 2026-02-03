# M-14 Electron <-> Renderer Message Protocol (Desktop Internal) - DDD Requirements Mirror

This document mirrors `docs/14-electron-message-protocol.md` by re-walking the Desktop Shell and
preload bridge implementation, then translating the Electron-internal message protocol into DDD
integration language (a published language between the Renderer UI and Desktop Shell).

## Sources and traceability

Primary source notes:
- `docs/14-electron-message-protocol.md`

Transport channels (Desktop Shell constants):
- `codex_app_asar/.vite/build/main.js:486`
  - `codex_desktop:message-from-view` (renderer -> main, via preload)
  - `codex_desktop:message-for-view` (main -> renderer, via preload)

Preload translation (renderer receives messages as browser-native events):
- `codex_app_asar/.vite/build/preload.js:1`
  - `ipcRenderer.on("codex_desktop:message-for-view", ...)` ->
    `window.dispatchEvent(new MessageEvent("message", { data }))`

Desktop Shell message handler (inbound switch on `payload.type`):
- `codex_app_asar/.vite/build/main.js:533` (`Ft=Et("electron-message-handler")`, `switch(r){case ...}`)

Trusted sender gate (policy before handling inbound messages):
- `codex_app_asar/.vite/build/main.js:552` (`ipcMain.handle("codex_desktop:message-from-view", ...)` + `Hi(...)`)

MCP/app-server envelope bridging inside the same message protocol:
- `codex_app_asar/.vite/build/main.js:528` (`{type:"mcp-request",request:...}`, `{type:"mcp-notification",method,params}`, `{type:"mcp-response",message:...}`)

Reproduction commands (selected):
```bash
# Find the message handler (switch on payload.type)
rg -n 'Et\\(\"electron-message-handler\"\\)|switch\\(r\\)\\{case\"export-logs\"' codex_app_asar/.vite/build/main.js

# Confirm IPC channel names
rg -n 'codex_desktop:message-from-view|codex_desktop:message-for-view' codex_app_asar/.vite/build/main.js

# Extract the *top-level* case labels from switch(r) (observed renderer->main message types)
python - <<'PY'
from pathlib import Path
s = Path('codex_app_asar/.vite/build/main.js').read_text('utf-8', errors='replace')
open_i = s.find('switch(r){')
open_i = s.find('{', open_i)
depth = 1
i = open_i + 1
CODE,SINGLE,DOUBLE,TEMPLATE = 0,1,2,3
state = CODE
esc = False
tmpl_targets = []
LINE,BLOCK = 1,2
comment = 0
out = []
def ident(c): return c.isalnum() or c in ['_', '$']
while i < len(s):
  ch = s[i]
  nxt = s[i+1] if i+1 < len(s) else ''
  if comment == LINE:
    if ch == '\\n': comment = 0
    i += 1; continue
  if comment == BLOCK:
    if ch == '*' and nxt == '/': comment = 0; i += 2
    else: i += 1
    continue
  if state == CODE:
    if ch == '/' and nxt == '/': comment = LINE; i += 2; continue
    if ch == '/' and nxt == '*': comment = BLOCK; i += 2; continue
    if ch == \"'\": state = SINGLE; esc = False; i += 1; continue
    if ch == '\"': state = DOUBLE; esc = False; i += 1; continue
    if ch == '`': state = TEMPLATE; esc = False; i += 1; continue
    if ch == '{': depth += 1; i += 1; continue
    if ch == '}':
      depth -= 1; i += 1
      if tmpl_targets and depth == tmpl_targets[-1]:
        tmpl_targets.pop(); state = TEMPLATE
      if depth == 0: break
      continue
    if depth == 1 and ch == 'c' and s.startswith('case', i):
      prev = s[i-1] if i-1 >= 0 else ''
      if prev and ident(prev): i += 1; continue
      j = i + 4
      while j < len(s) and s[j] in ' \\t\\r\\n': j += 1
      q = s[j] if j < len(s) else ''
      if q in ['\"', \"'\"]:
        j += 1
        val = []; e2 = False
        while j < len(s):
          c2 = s[j]
          if e2: val.append(c2); e2 = False; j += 1; continue
          if c2 == '\\\\': e2 = True; j += 1; continue
          if c2 == q: break
          val.append(c2); j += 1
        if j < len(s) and s[j] == q:
          out.append(''.join(val))
          i = j + 1
          continue
    i += 1; continue
  if state == SINGLE:
    if esc: esc = False; i += 1; continue
    if ch == '\\\\': esc = True; i += 1; continue
    if ch == \"'\": state = CODE; i += 1; continue
    i += 1; continue
  if state == DOUBLE:
    if esc: esc = False; i += 1; continue
    if ch == '\\\\': esc = True; i += 1; continue
    if ch == '\"': state = CODE; i += 1; continue
    i += 1; continue
  if state == TEMPLATE:
    if esc: esc = False; i += 1; continue
    if ch == '\\\\': esc = True; i += 1; continue
    if ch == '`': state = CODE; i += 1; continue
    if ch == '$' and nxt == '{':
      depth += 1
      tmpl_targets.append(depth - 1)
      state = CODE
      i += 2
      continue
    i += 1; continue
seen = set(); uniq = []
for t in out:
  if t not in seen:
    seen.add(t); uniq.append(t)
print('\\n'.join(uniq))
print('\\ncount', len(uniq))
PY

# Inspect the MCP/app-server envelope bridging payloads
rg -n 'type:\"mcp-request\"|type:\"mcp-notification\"|type:\"mcp-response\"' codex_app_asar/.vite/build/main.js
```

## Bounded context and purpose

Bounded context: Desktop Internal Messaging (Renderer UI <-> Desktop Shell)

Purpose:
- Provide a stable (per-app-build) contract for the renderer to request privileged operations from
  the Desktop Shell without direct access to Electron/Node APIs.
- Provide a delivery mechanism for the Desktop Shell to publish UI-facing events/state changes to
  the renderer (via preload translation to browser-native `MessageEvent`).

DDD framing:
- This protocol is an internal Published Language between two bounded contexts:
  - Renderer UI (web application running in an Electron renderer)
  - Desktop Shell (privileged orchestrator in the Electron main process)
- The Preload Bridge is an Anti-Corruption Layer (ACL): it translates between Electron IPC and a
  browser-like message surface and restricts what the renderer can invoke.

## Published language: envelope and transport

Envelope:
- Payloads are plain JS objects with a required discriminator:
  - `type: string`
- The meaning and required fields are per-`type` and implemented by the Desktop Shell message
  handler (`switch(r){...}`).

Transport:
- Renderer -> Desktop Shell: `codex_desktop:message-from-view` (IPC invoke)
- Desktop Shell -> renderer: `codex_desktop:message-for-view` (IPC event -> `MessageEvent`)

Sources:
- Channel constants: `codex_app_asar/.vite/build/main.js:486`
- Preload translation: `codex_app_asar/.vite/build/preload.js:1`

## Observed renderer -> Desktop Shell message types (validated)

In this workspace snapshot, the Desktop Shell `switch(r)` contains 66 top-level `case` labels
for renderer-originated payloads (`codex_app_asar/.vite/build/main.js:533`).

Note: the source doc `docs/14-electron-message-protocol.md` lists 56; the bundle in this
workspace contains additional cases (e.g., `terminal-create`, `worker-request`, editor/VSCode open
actions, diff/plan helpers). Treat the list below as the authoritative observed surface for this
build.

Logs / telemetry:
- `log-message`
- `set-telemetry-user`
- `export-logs`

App + backend lifecycle:
- `ready`
- `open-debug-window`
- `install-app-update`
- `codex-app-server-restart`

Power / window / focus:
- `power-save-blocker-set`
- `electron-set-window-mode`
- `electron-set-badge-count`
- `electron-window-focus-request`
- `view-focused`

Permissions:
- `electron-request-microphone-permission`

Host management:
- `electron-add-ssh-host`

Workspace roots:
- `electron-add-new-workspace-root-option`
- `electron-pick-workspace-root-option`
- `electron-update-workspace-root-options`
- `electron-rename-workspace-root-option`
- `electron-set-active-workspace-root`
- `electron-onboarding-skip-workspace`

Inbox / archive / thread state:
- `inbox-items-create`
- `inbox-item-set-read-state`
- `archive-thread`
- `unarchive-thread`
- `thread-archived`
- `thread-unarchived`
- `thread-stream-state-changed`

Thread overlay control and proxying:
- `open-thread-overlay`
- `thread-overlay-set-always-on-top`
- `thread-overlay-proxy-start-turn-request`
- `thread-overlay-proxy-start-turn-response`
- `thread-overlay-proxy-interrupt-request`
- `thread-overlay-proxy-interrupt-response`

Persisted UI state (atom store):
- `persisted-atom-sync-request`
- `persisted-atom-update`
- `persisted-atom-reset`

Shared objects:
- `shared-object-subscribe`
- `shared-object-unsubscribe`
- `shared-object-set`

MCP/app-server message bridging (nested protocol):
- `mcp-request`
- `mcp-notification`
- `mcp-response`

Fetch proxying:
- `fetch`
- `cancel-fetch`
- `fetch-stream`
- `cancel-fetch-stream`

Desktop notifications:
- `desktop-notification-show`
- `desktop-notification-hide`

Diff / plan helpers:
- `show-diff`
- `update-diff-if-open`
- `show-plan-summary`

External navigation / editor actions:
- `open-in-browser`
- `navigate-in-new-editor-tab`
- `open-vscode-command`
- `open-extension-settings`
- `open-keyboard-shortcuts`
- `open-config-toml`
- `show-settings`
- `install-wsl`

Worker subsystem requests:
- `worker-request`
- `worker-request-cancel`

Integrated terminal commands:
- `terminal-create`
- `terminal-attach`
- `terminal-write`
- `terminal-resize`
- `terminal-close`

## Nested protocol: MCP/app-server envelope bridging

The same `type`-based message protocol is used to carry app-server JSON-RPC-like messages between
the renderer and the Desktop Shell as an internal envelope.

Observed payload shapes (from the Desktop Shell bundle):
- Server request forwarded to windows:
  - `mcp-request`: `{ type: "mcp-request", request: <JSON-RPC request> }`
- Server notification forwarded to windows:
  - `mcp-notification`: `{ type: "mcp-notification", method: string, params: any }`
- Response routed back to a requesting window (or broadcast):
  - `mcp-response`: `{ type: "mcp-response", message: <JSON-RPC response|error> }`

Source: `codex_app_asar/.vite/build/main.js:528`.

DDD interpretation:
- This is an Anti-Corruption Layer pattern in practice:
  - The Local Backend Published Language (app-server JSONL/JSON-RPC-like messages) is preserved as
    nested payloads (`request` / `message`) but transported over the renderer/shell internal bus.
  - The renderer does not connect to the backend transport directly; the Desktop Shell mediates.

## Invariants and constraints

Security/policy constraints:
- The Desktop Shell applies a trusted-sender gate before accepting `message-from-view` payloads.
  (`codex_app_asar/.vite/build/main.js:552`)

Compatibility constraints:
- There is no separate schema bundle for this protocol. The effective contract is the combination
  of:
  - the message handler switch cases in the Desktop Shell, and
  - the renderer code that emits/consumes these `type` values.
- As a result, this protocol should be treated as build-coupled (changes ship with the app).

## Open questions

- Document and reconcile drift vs `docs/14-electron-message-protocol.md` (56 vs 66 message types)
  as the reverse notes evolve.
- Worker messages (`worker-request`, `worker-request-cancel`) likely interact with a separate
  worker IPC channel family (`codex_desktop:worker:*`); capture the full contract in the worker
  subsystem mirror (`M-16`).

