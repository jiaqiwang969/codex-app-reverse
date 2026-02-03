# Command Execution Output Streaming: Buffering + Truncation (`item/commandExecution/outputDelta`)

This layer documents how **command execution output** (from `codex app-server`) is streamed to the
Codex Desktop renderer and rendered efficiently.

Key idea: the backend emits many small `outputDelta` notifications; the renderer **buffers** and
**caps** output to avoid UI thrash and runaway memory.

Non-goal: bypassing approvals/sandbox. This is purely about streaming + UI state updates.

## Protocol: Output Delta Notification

Server -> client notification:
- `method: "item/commandExecution/outputDelta"`
- params:
  - `threadId`, `turnId`, `itemId`
  - `delta: string`

Schema:
- `docs/_generated/app-server-schema/ServerNotification.json` (`CommandExecutionOutputDeltaNotification`)

Related thread item:
- `type: "commandExecution"` (on `item/started` / `item/completed`)
- includes `aggregatedOutput?: string` and `exitCode?: number`

## Renderer: Throttling (`OutputDeltaQueue`)

Instead of applying each delta immediately, the renderer enqueues them into a small buffer that
flushes periodically:

- flush interval: `OUTPUT_DELTA_FLUSH_INTERVAL_MS = 50` ms
- buffer key: `${conversationId}:${turnId??"null"}:${itemId}`
- per-buffer cap: `DEFAULT_MAX_CAPPED_OUTPUT_CHARS = 20000` chars (keeps the *tail*)

Anchors:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (constructor sets `this.outputDeltaQueue=new OutputDeltaQueue({flushIntervalMs:OUTPUT_DELTA_FLUSH_INTERVAL_MS,...})`)
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:88` (`DEFAULT_MAX_CAPPED_OUTPUT_CHARS=2e4;`, `OUTPUT_DELTA_FLUSH_INTERVAL_MS=50;`, `class OutputDeltaQueue`)

## Renderer: Capped Append Semantics (`appendCappedOutput`)

`appendCappedOutput({ current, delta, maxChars })` implements the “keep tail” policy:
- if `current + delta` fits -> append
- else -> keep the last `maxChars` characters, always including the newest delta tail

This is used both:
- when buffering deltas in `OutputDeltaQueue.enqueue`, and
- when applying deltas into the stored `aggregatedOutput` for a command execution item.

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:88` (`function appendCappedOutput({current,delta,maxChars=DEFAULT_MAX_CAPPED_OUTPUT_CHARS})`)

## Renderer: Truncation Marker (`[output truncated]`)

When output exceeds the cap, the renderer prefixes the stored output with:
```
[output truncated]
```

Implementation details:
- on each apply, it strips the marker (if present), appends the new delta with `appendCappedOutput`,
  then re-adds the marker if truncation happened.
- if a delta arrives for an item that doesn’t exist yet, it logs and drops it.

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`applyOutputDelta(...) { const pt=\`[output truncated]\\n\` ... }`)

## Open-Source `codex`: Where Deltas Come From

In the open-source backend, deltas are emitted from the core event stream:
- `EventMsg::ExecCommandOutputDelta` -> `item/commandExecution/outputDelta`

Important nuance: the same underlying event is also used for `apply_patch` tool calls; the app-server
adapts those as **file change** output deltas instead:
- if the call id is known as a FileChange item -> emit `item/fileChange/outputDelta`
- else -> emit `item/commandExecution/outputDelta`

Anchors:
- `codex/codex-rs/app-server/src/bespoke_event_handling.rs:916` (`EventMsg::ExecCommandOutputDelta(...)`)
- `codex/codex-rs/app-server/src/bespoke_event_handling.rs:939` (branches to `FileChangeOutputDeltaNotification` vs `CommandExecutionOutputDeltaNotification`)

## Renderer Gap: `item/fileChange/outputDelta` Is Ignored

The renderer bundle in this DMG build has an explicit switch case for:
- `item/fileChange/outputDelta`

…but it is a no-op (`break`), so patch-apply textual output (if any) is not surfaced in the UI via
this notification channel.

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (case `"item/fileChange/outputDelta": break`)

Related: file-change approvals + lifecycle are documented in:
- `docs/59-file-change-approvals-and-patch-item-lifecycle.md`

## Renderer Gap: `item/commandExecution/terminalInteraction`

The protocol includes `item/commandExecution/terminalInteraction` notifications (interactive stdin),
and the open-source backend emits them (`EventMsg::TerminalInteraction`), but this renderer build
does not reference that notification method (static scan in `docs/20-...`).

Anchors:
- `codex/codex-rs/app-server/src/bespoke_event_handling.rs:977` (`EventMsg::TerminalInteraction(...)`)
- `docs/20-renderer-app-server-client.md` (notification list: `item/commandExecution/terminalInteraction` is “not referenced”)

Implication:
- “Interactive command execution” (if supported by the backend) is not implemented in this renderer
  build; interactive terminals are instead handled by the desktop’s PTY subsystem
  (`docs/12-terminal-subsystem.md`).

## Reproduction Commands

```bash
# Renderer output buffering + truncation
rg -n 'OutputDeltaQueue|OUTPUT_DELTA_FLUSH_INTERVAL_MS|DEFAULT_MAX_CAPPED_OUTPUT_CHARS|appendCappedOutput\\(|applyOutputDelta\\(' \\
  codex_app_asar/webview/assets/index-C4i7VkvA.js

# Renderer no-op for fileChange output deltas
rg -n 'case\"item/fileChange/outputDelta\"' codex_app_asar/webview/assets/index-C4i7VkvA.js

# Open-source emission of output deltas (commandExecution vs fileChange)
rg -n 'ExecCommandOutputDelta|CommandExecutionOutputDeltaNotification|FileChangeOutputDeltaNotification|TerminalInteraction' \\
  codex/codex-rs/app-server/src/bespoke_event_handling.rs
```

