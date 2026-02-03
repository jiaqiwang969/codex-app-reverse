# M-21 `codex app-server`: JSONL Runtime + Dispatch - DDD Requirements Mirror

This document mirrors `docs/21-codex-app-server-runtime-dispatch.md` by re-walking the open-source
`codex` implementation under `codex/` and expressing the runtime/dispatch layer in DDD-oriented
integration requirements (ports/adapters, published language enforcement, policies/invariants).

## Sources and traceability

Primary source notes:
- `docs/21-codex-app-server-runtime-dispatch.md`

Version alignment (as stated by the source notes):
- Embedded CLI version: `codex-cli 0.94.0-alpha.10` (`docs/07-cli-app-server.md:13`)
- Matching source tag: `rust-v0.94.0-alpha.10` (use `git show rust-v0.94.0-alpha.10:<path>` when re-checking)

Open-source entrypoints and runtime pipeline:
- `codex app-server` entrypoint: `codex/codex-rs/app-server/src/main.rs:1`
- Main runner: `codex/codex-rs/app-server/src/lib.rs:170` (`run_main(...)`)
- JSONL stdin reader task: `codex/codex-rs/app-server/src/lib.rs:180`
- Processor task routing by message kind: `codex/codex-rs/app-server/src/lib.rs:355`
- JSONL stdout writer task: `codex/codex-rs/app-server/src/lib.rs:385`

Typed dispatch + policies:
- JSON-RPC request -> typed `ClientRequest` conversion: `codex/codex-rs/app-server/src/message_processor.rs:187`
- Initialization gate (`Already initialized` / `Not initialized`): `codex/codex-rs/app-server/src/message_processor.rs:215`
- Config API handled internally; everything else forwarded: `codex/codex-rs/app-server/src/message_processor.rs:309`

Originator / User-Agent attribution:
- Env var constant: `codex/codex-rs/core/src/default_client.rs:28`
- Originator selection precedence: `codex/codex-rs/core/src/default_client.rs:46`
- Initialize sets originator and UA suffix, returns `user_agent`: `codex/codex-rs/app-server/src/message_processor.rs:239`
- UA suffix formatting and header sanitization: `codex/codex-rs/core/src/default_client.rs:117`

Desktop injection (upstream adapter):
- Desktop sets `CODEX_INTERNAL_ORIGINATOR_OVERRIDE="Codex Desktop"`:
  `codex_app_asar/.vite/build/main.js:427` (string presence confirmed via `rg`)

## Bounded context and purpose

Bounded context: App-Server (Local Backend, `codex app-server`)

Purpose (this layer):
- Expose the App-Server Published Language over a stable transport (JSONL over stdio).
- Enforce protocol shape/typing at the boundary by converting raw JSON-RPC requests into typed
  method unions (`ClientRequest`).
- Apply session-level policies (initialization gate, client attribution) before delegating to the
  core request processor.

DDD framing:
- This runtime layer is an application/infrastructure seam: it is not the "domain" of Codex, but
  the bounded-context boundary that (a) speaks the Published Language and (b) hosts the dispatch
  pipeline.

## Ports and adapters

### Inbound/outbound port: Stdio JSONL (transport)

Port contract (wire-level):
- Each message is exactly one JSON object per line (`\n` delimited).
- Inbound: server reads `stdin` lines, parses each line as `JSONRPCMessage`.
  (`codex/codex-rs/app-server/src/lib.rs:180`)
- Outbound: server writes serialized `OutgoingMessage` as JSON + trailing newline to `stdout`.
  (`codex/codex-rs/app-server/src/lib.rs:385`)

Adapter responsibility:
- The Desktop Shell (upstream) must frame messages as `JSON.stringify(msg) + "\n"` and read stdout
  line-by-line (as described in `docs/21-codex-app-server-runtime-dispatch.md`).

### Upstream policy input: Environment variables

Port contract:
- `CODEX_INTERNAL_ORIGINATOR_OVERRIDE` may be set by the upstream host process to force attribution.
  (`codex/codex-rs/core/src/default_client.rs:28`)

## Runtime orchestration (application-level pipeline)

Observed structure (run_main):
- The runtime is structured as three async tasks connected by bounded channels:
  - stdin reader -> `incoming_tx` (decoded `JSONRPCMessage`)
  - processor -> `outgoing_tx` (`OutgoingMessage`)
  - stdout writer consumes outgoing channel and writes JSONL to stdout
  (`codex/codex-rs/app-server/src/lib.rs:170`)

Policy: malformed input lines
- Each stdin line is parsed with `serde_json::from_str::<JSONRPCMessage>()`.
- On parse failure, the server logs an error and continues processing subsequent lines.
  (`codex/codex-rs/app-server/src/lib.rs:187`)

## Published language enforcement and dispatch

### Typed method dispatch (`ClientRequest`)

Observed behavior:
- For a JSON-RPC request, the server:
  1) serializes `JSONRPCRequest` into `serde_json::Value`
  2) deserializes that value into `codex_app_server_protocol::ClientRequest`
  (`codex/codex-rs/app-server/src/message_processor.rs:187`)

Requirements interpretation:
- Method names and params sent by the desktop must conform to the Published Language union; invalid
  requests are rejected at the boundary (before they reach core processing).

### Message kind routing (`JSONRPCMessage`)

Observed behavior:
- The processor routes by message kind:
  - Request -> `process_request`
  - Response -> `process_response`
  - Notification -> `process_notification`
  - Error -> `process_error`
  (`codex/codex-rs/app-server/src/lib.rs:355`)

## Policies and invariants

### Initialization gate (session lifecycle policy)

Observed behavior:
- `initialize` is handled internally by `MessageProcessor` to manage the `initialized` state.
- Double-initialize is rejected with a JSON-RPC error (`"Already initialized"`).
- Any non-`initialize` request before initialization is rejected with `"Not initialized"`.
  (`codex/codex-rs/app-server/src/message_processor.rs:215`,
   `codex/codex-rs/app-server/src/message_processor.rs:285`)

Requirements interpretation:
- A client must establish a session by successfully calling `initialize` before invoking other
  methods.

### Config API handled locally vs forwarded to core

Observed behavior:
- After initialization, the runtime handles a narrow subset of methods directly:
  - `config/read`
  - `config/value/write`
  - `config/batchWrite`
  - `configRequirements/read`
- All other `ClientRequest` variants are forwarded to `codex_message_processor.process_request(...)`.
  (`codex/codex-rs/app-server/src/message_processor.rs:309`)

DDD interpretation:
- Within the App-Server bounded context, "Configuration Management" is treated as a local
  application service that can be processed without involving the rest of the core request
  processor. The remainder of the method surface is delegated to the core application service
  (`CodexMessageProcessor`).

### Originator and User-Agent attribution

Observed behavior:
- The originator value is selected with precedence:
  1) `CODEX_INTERNAL_ORIGINATOR_OVERRIDE` env var, if present
  2) a provided originator value
  3) a default constant (`DEFAULT_ORIGINATOR`)
  (`codex/codex-rs/core/src/default_client.rs:46`)
- During `initialize`:
  - the server attempts to set the default originator using `clientInfo.name`
  - sets a UA suffix of the form `"<clientInfo.name>; <clientInfo.version>"`
  - returns a composed `user_agent` string in the `initialize` response
  (`codex/codex-rs/app-server/src/message_processor.rs:239`)
- The UA suffix is formatted as a parenthesized suffix and sanitized for header validity.
  (`codex/codex-rs/core/src/default_client.rs:117`)

Requirements interpretation:
- The upstream host (Desktop Shell) may enforce a stable originator across the entire process via
  an env var; this is a cross-cutting attribution policy for downstream API calls.
- The app-server returns its effective `user_agent` to the client as a diagnostic/observability
  artifact of initialization.

## Observability and reproduction (selected)

```bash
# Confirm the app-server entrypoint and run_main wiring
nl -ba codex/codex-rs/app-server/src/main.rs | sed -n "1,60p"
nl -ba codex/codex-rs/app-server/src/lib.rs | sed -n "160,210p"

# Confirm processor routing and stdout JSONL framing
nl -ba codex/codex-rs/app-server/src/lib.rs | sed -n "330,410p"

# Confirm request typing + initialization gate + config split
nl -ba codex/codex-rs/app-server/src/message_processor.rs | sed -n "180,340p"

# Confirm originator env var + UA suffix composition
nl -ba codex/codex-rs/core/src/default_client.rs | sed -n "20,80p"
nl -ba codex/codex-rs/core/src/default_client.rs | sed -n "116,150p"
```

## Open questions

- Is the config-method special-casing intended as a stable "sub-context" boundary, or is it an
  implementation optimization that may change across versions?
- Are there any other desktop-injected env/config hooks beyond `CODEX_INTERNAL_ORIGINATOR_OVERRIDE`
  that should be treated as part of the stable integration contract?
