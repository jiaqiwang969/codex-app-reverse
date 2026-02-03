# ChatGPT External Auth Tokens (`chatgptAuthTokens`) - Protocol Exists, Desktop Ignores It

The `codex app-server` protocol defines an auth mode where **ChatGPT OAuth tokens are supplied by
an external host app** (instead of Codex performing the OAuth flow and persisting credentials).

This matters because it is a **clean boundary** between:
- a host GUI that already has ChatGPT session tokens, and
- the `codex` backend that needs bearer tokens for API calls.

This document records what exists in the protocol + open-source backend, and what the shipped
Codex Desktop DMG appears to implement (or not implement).

Non-goal: instructions to obtain tokens or bypass authentication. This is a structural protocol note.

## Protocol: AuthMode Includes `chatgptAuthTokens`

The protocol’s `AuthMode` enum includes:
- `apikey` (stored by Codex)
- `chatgpt` (managed by Codex; tokens persisted/refreshed by Codex)
- `chatgptAuthTokens` (**external tokens**, memory-only; refresh handled by host app)

Anchors:
- `docs/_generated/app-server-schema/v1/GetAuthStatusResponse.json:19`
- `codex/codex-rs/app-server-protocol/src/protocol/common.rs:24`

## Protocol: v2 Login Can Activate External Auth

`account/login/start` supports a third variant in v2:
- `{ type: "chatgptAuthTokens", accessToken: <jwt>, idToken: <jwt> }`

Anchors:
- `docs/_generated/app-server-schema/v2/LoginAccountParams.json:40`
- `docs/_generated/app-server-schema/v2/LoginAccountResponse.json:53`

Open-source handler:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:632` (`LoginAccountParams::ChatgptAuthTokens { ... }`)
- `codex/codex-rs/app-server/src/codex_message_processor.rs:1041` (`login_chatgpt_auth_tokens(...)`)

Key behavior (open-source):
- validates the ID token (`parse_id_token`)
- enforces `forced_chatgpt_workspace_id` if configured
- stores tokens via an **ephemeral credential store** (memory-only)

Anchor:
- `codex/codex-rs/core/src/auth.rs:390` (`login_with_chatgpt_auth_tokens(... AuthCredentialsStoreMode::Ephemeral)`)

## Protocol: Server-Initiated Token Refresh (`account/chatgptAuthTokens/refresh`)

When running in `chatgptAuthTokens` mode and a backend request hits `401 Unauthorized`, Codex can
ask the host app for fresh tokens via a **server-initiated request**:
- request method: `account/chatgptAuthTokens/refresh`
- response payload: `{ accessToken, idToken }`

Schema:
- `docs/_generated/app-server-schema/ChatgptAuthTokensRefreshParams.json`
- `docs/_generated/app-server-schema/ChatgptAuthTokensRefreshResponse.json`

Open-source implementation:
- Unauthorized recovery state machine chooses `ExternalRefresh` in external-token mode

Anchors:
- `codex/codex-rs/core/src/auth.rs:820` (`UnauthorizedRecovery` comment + ExternalRefresh step)
- `codex/codex-rs/app-server/src/message_processor.rs:62` (maps reason + sends the server request)

## What Codex Desktop (This DMG) Appears To Do

Codex Desktop uses the embedded `codex app-server`, but the shipped renderer bundle:
- implements login flows for `type: "chatgpt"` and `type: "apiKey"` (see `docs/39-...`)
- **does not implement** the server request `account/chatgptAuthTokens/refresh`

Evidence: the renderer’s server-request mapping explicitly ignores it:
- `case "account/chatgptAuthTokens/refresh": ... break;`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:157`

Implication:
- This desktop build is designed around **Codex-managed ChatGPT auth** (or API key), not an
  external-token host model.

## Quick Repro Commands

```bash
# Show that the renderer sees (and ignores) the refresh request type
rg -n 'account/chatgptAuthTokens/refresh' codex_app_asar/webview/assets/index-*.js

# Protocol schemas for external auth + refresh request
sed -n '1,120p' docs/_generated/app-server-schema/v2/LoginAccountParams.json
sed -n '1,120p' docs/_generated/app-server-schema/ChatgptAuthTokensRefreshParams.json

# Open-source implementation anchors
rg -n 'login_with_chatgpt_auth_tokens|UnauthorizedRecovery|ExternalAuthRefresher' codex/codex-rs/core/src/auth.rs
rg -n 'ChatgptAuthTokensRefresh' codex/codex-rs/app-server/src/message_processor.rs
```

