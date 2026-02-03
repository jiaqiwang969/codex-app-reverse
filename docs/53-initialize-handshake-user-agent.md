# Initialize Handshake (`initialize`) and the Returned `userAgent`

The Desktop app’s app-server bridge performs an `initialize` handshake immediately after spawning
`codex app-server`. This handshake is not cosmetic: it establishes **originator identity** and the
**User-Agent string** used by backend HTTP clients.

This note ties together:
- the desktop-side `initialize` request,
- the generated protocol schema, and
- the open-source Rust implementation in `codex/`.

## Protocol shapes (generated schema)

V1 schema:
- Params: `docs/_generated/app-server-schema/v1/InitializeParams.json`
- Response: `docs/_generated/app-server-schema/v1/InitializeResponse.json` (returns `userAgent`)

Key fields:
- `clientInfo.name` (string; required)
- `clientInfo.title` (string|null)
- `clientInfo.version` (string; required)

## Desktop sends `initialize` right after spawn

The Electron main process calls `sendInitializeRequest()` after starting the child process.

Observed request shape (schematic):
```json
{
  "id": "...",
  "method": "initialize",
  "params": {
    "clientInfo": {
      "name": "Codex Desktop",
      "title": "Codex Desktop",
      "version": "260202.0859"
    }
  }
}
```

Anchor:
- `codex_app_asar/.vite/build/main.js:527` (`sendInitializeRequest`)

## Backend behavior (open-source `codex` mapping)

`initialize` is handled in:
- `codex/codex-rs/app-server/src/message_processor.rs:220`

Key behaviors:

1) **Originator selection**
- Attempts to set the default originator from `clientInfo.name`.
  - `codex/codex-rs/app-server/src/message_processor.rs:239`
- If the originator is already set via env var (`CODEX_INTERNAL_ORIGINATOR_OVERRIDE`), the server
  treats this as expected and proceeds without error.
  - `codex/codex-rs/app-server/src/message_processor.rs:252`

2) **User-Agent suffix**
- Sets a global suffix used in `get_codex_user_agent()` to:
  - `{clientInfo.name}; {clientInfo.version}`
  - `codex/codex-rs/app-server/src/message_processor.rs:261`

3) **Return `InitializeResponse.user_agent`**
- Calls `get_codex_user_agent()` and returns it as the `userAgent` response field.
  - `codex/codex-rs/app-server/src/message_processor.rs:266`

## Observed example (from the embedded CLI in this workspace)

Running the embedded `codex` binary (`codex-cli 0.94.0-alpha.10`) in app-server mode and sending a
single `initialize` request yields a response like:

```json
{"id":"init-1","result":{"userAgent":"Codex Desktop/0.94.0-alpha.10 (Mac OS 26.0.0; arm64) ghostty/1.3.0-main_db75502fe (Codex Desktop; 260202.0859)"}}
```

Notes:
- The terminal segment (here `ghostty/...`) is environment-dependent.
- The suffix `(Codex Desktop; 260202.0859)` matches the `{name}; {version}` rule above.

Repro (from repo root):
```bash
python - <<'PY'
import json, os, subprocess
msg = {
  "id": "init-1",
  "method": "initialize",
  "params": {"clientInfo": {"name": "Codex Desktop", "title": "Codex Desktop", "version": "260202.0859"}},
}
proc = subprocess.run(
  ["./codex/codex", "app-server", "--analytics-default-enabled"],
  input=(json.dumps(msg) + "\n").encode("utf-8"),
  stdout=subprocess.PIPE,
  stderr=subprocess.PIPE,
  env={**os.environ, "CODEX_INTERNAL_ORIGINATOR_OVERRIDE": "Codex Desktop"},
  timeout=5,
)
print(proc.stdout.decode("utf-8", errors="replace").strip())
PY
```

