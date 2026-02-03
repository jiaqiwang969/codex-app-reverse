# `turn/start` Input: `UserInput` Variants (Text/Image/Skill/Mention)

This note documents the v2 `turn/start` “input” payload model, which is a core coupling point
between the desktop UI and `codex app-server` (and thus `codex-cli`).

In v2, a user turn is not a single string; it is an ordered list of typed input items.

## Protocol: `TurnStartParams.input[]`

`turn/start` requires:
- `threadId`
- `input: UserInput[]`

Schema:
- `docs/_generated/app-server-schema/codex_app_server_protocol.schemas.json:8238` (`TurnStartParams`)
- `docs/_generated/app-server-schema/codex_app_server_protocol.schemas.json:8118` (`UserInput`)

## `UserInput` Variants (v2)

From the generated schema (`UserInput` oneOf):
- `TextUserInput`: `{ type:"text", text:string, text_elements: TextElement[] }`
- `ImageUserInput`: `{ type:"image", url:string }`
- `LocalImageUserInput`: `{ type:"localImage", path:string }`
- `SkillUserInput`: `{ type:"skill", name:string, path:string }`
- `MentionUserInput`: `{ type:"mention", name:string, path:string }`

Notes:
- `text_elements` are UI-defined spans within the `text` buffer; they carry a byte range and an
  optional placeholder (they do not carry file paths themselves).

Schema anchors:
- `docs/_generated/app-server-schema/codex_app_server_protocol.schemas.json:8083` (`TextElement`)
- `docs/_generated/app-server-schema/codex_app_server_protocol.schemas.json:8118` (`UserInput`)

## Open-Source Implementation (Clean-Room Mapping)

The v2 protocol types are defined in:
- `codex/codex-rs/app-server-protocol/src/protocol/v2.rs:1958` (`TextElement`)
- `codex/codex-rs/app-server-protocol/src/protocol/v2.rs:2001` (`enum UserInput`)
- `codex/codex-rs/app-server-protocol/src/protocol/v2.rs:1831` (`struct TurnStartParams`)

On the server side, `turn/start` maps the v2 input items into core input items:
- `params.input.into_iter().map(V2UserInput::into_core).collect()`

Anchor:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:4115` (`async fn turn_start(...)`)

## Renderer Note: Extra `attachments` Field

The renderer’s `startTurn(...)` request object includes an `attachments` field alongside `input`.
In the open-source v2 `TurnStartParams` struct there is no `attachments` field, so it is expected
to be ignored by serde in this protocol version (unknown fields are not denied).

Anchor (renderer request construction):
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`async startTurn(...) { ... attachments: ... }`)

