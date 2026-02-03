# `codex app-server`: JSONL Runtime + Dispatch (Open-Source Mapping)

This document ties the **Codex Desktop** backend process (spawned from `Codex.dmg`) to the
open-source `codex` implementation under `codex/`.

Version alignment note:
- The embedded CLI shipped in this workspace reports `codex-cli 0.94.0-alpha.10`
  (`docs/07-cli-app-server.md:13`).
- The `codex/` repo contains a matching tag `rust-v0.94.0-alpha.10`. If you want the *exact* source
  baseline for the embedded binary, prefer `git show rust-v0.94.0-alpha.10:<path>` when re-checking
  the anchors below.

Focus:
- how `codex app-server` reads/writes JSONL on stdio
- where JSON-RPC messages are parsed and dispatched to concrete method handlers
- where desktop-injected env/config values (like `CODEX_INTERNAL_ORIGINATOR_OVERRIDE`) land

## Entry Point
The `codex app-server` binary entrypoint is:
- `codex/codex-rs/app-server/src/main.rs:1`

It calls:
- `codex_app_server::run_main(...)` (`codex/codex-rs/app-server/src/lib.rs:170`)

This is the server the Electron main process spawns (see `docs/15-codex-cli-bridge.md` and
`docs/18-app-server-connection-internals.md`).

## JSONL Transport (stdin -> processor -> stdout)
`run_main` is structured as 3 async tasks connected by bounded channels:

1) **stdin reader task**: read line-delimited JSON and deserialize to `JSONRPCMessage`
- reads `stdin` with `BufReader::lines()`
- parses each line using `serde_json::from_str::<JSONRPCMessage>()`
- sends decoded messages to `incoming_tx`

Source: `codex/codex-rs/app-server/src/lib.rs:180`

2) **processor task**: receives `JSONRPCMessage` and routes it
- matches on message kind:
  - `Request` -> `processor.process_request(...)`
  - `Response` -> `processor.process_response(...)`
  - `Notification` -> `processor.process_notification(...)`
  - `Error` -> `processor.process_error(...)`

Source: `codex/codex-rs/app-server/src/lib.rs:355`

3) **stdout writer task**: serialize `OutgoingMessage` to JSON + newline
- converts `OutgoingMessage` -> `serde_json::Value` -> string
- appends `\n` and writes to `stdout`

Source: `codex/codex-rs/app-server/src/lib.rs:385`

Why this matters for the desktop app:
- the Electron main process writes `JSON.stringify(msg) + "\n"` to the child stdin
- the Electron main process reads stdout line-by-line and `JSON.parse`s

This is a direct match to the server's JSONL framing.

## Typed Method Dispatch (`ClientRequest` enum)
Within the processor, incoming JSON-RPC requests are converted into a typed protocol enum:
- `codex_app_server_protocol::ClientRequest`

Steps:
1) `JSONRPCRequest` is first serialized to a `serde_json::Value`
2) that value is then deserialized into `ClientRequest`

Source: `codex/codex-rs/app-server/src/message_processor.rs:187`

This means the string `method` names used by the desktop app must match one of the variants in the
protocol crate (and the generated schema under `docs/_generated/app-server-schema/`).

## Initialization Gate
`initialize` is handled internally by `MessageProcessor`:
- rejects double-initialize
- rejects any non-`initialize` request before initialization (`"Not initialized"`)

Source: `codex/codex-rs/app-server/src/message_processor.rs:215`

This matches the Electron main process behavior:
- it sends `initialize` immediately after spawn
- it treats any pre-initialize message as suspicious and drops it

Desktop side source: `codex_app_asar/.vite/build/main.js:527` (`sendInitializeRequest`, `handleIncomingLine`)

## Config API vs Core Method Handling
After init, the processor handles a small subset directly:
- `config/read`
- `config/value/write`
- `config/batchWrite`
- `configRequirements/read`

Everything else is forwarded to the main Codex message processor:
- `self.codex_message_processor.process_request(other).await`

Source: `codex/codex-rs/app-server/src/message_processor.rs:309`

This split is useful when mapping desktop behavior:
- UI config screens hit `ConfigApi`
- conversation lifecycle (`thread/*`, `turn/*`, items, approvals) goes through `CodexMessageProcessor`

## Originator / User-Agent: Desktop Env Hook
The Electron main process sets:
- `CODEX_INTERNAL_ORIGINATOR_OVERRIDE="Codex Desktop"`

Desktop side source: `codex_app_asar/.vite/build/main.js:527`

On the server side:
- the originator can be sourced from `CODEX_INTERNAL_ORIGINATOR_OVERRIDE`
- `initialize` sets the default originator (and includes client name/version in the UA suffix)
- the initialize response returns a composed `user_agent`

Sources:
- env var constant + originator logic: `codex/codex-rs/core/src/default_client.rs:28`
- originator value selection: `codex/codex-rs/core/src/default_client.rs:46`
- initialize sets originator + UA suffix: `codex/codex-rs/app-server/src/message_processor.rs:239`

Practical effect:
- requests made by the app-server to upstream APIs can be attributed to the desktop client
  (`Originator` + `User-Agent` suffix).
