# Auth: `getAuthStatus` Token Cache + `account-info` (Desktop <-> `codex`)

Codex Desktop delegates authentication state (ChatGPT OAuth tokens / API key) to the
embedded `codex app-server`. The Electron main process:

1) queries auth state via the v1 JSON-RPC method `getAuthStatus`
2) caches the returned token (when in ChatGPT auth mode)
3) exposes a lightweight UI-facing endpoint `vscode://codex/account-info` that decodes
   the JWT payload to show account/user/plan/email in settings.

This is a direct coupling point between the desktop shell and the open-source `codex` auth
implementation (which persists credentials under `CODEX_HOME`).

## Main Process: `getAuthStatus` Request + Token Cache

The app-server connection wrapper implements:

- `getAuthToken({ refreshToken })`
  - ensures the CLI/app-server is ready
  - returns a cached token unless `refreshToken=true`
  - otherwise calls `requestAuthStatus(refreshToken)`

- `requestAuthStatus(refreshToken)`
  - sends an internal JSON-RPC request:
    - `id: "electron-auth:<uuid>"`
    - `method: "getAuthStatus"`
    - `params: { includeToken: true, refreshToken }`

- `fetchAuthToken(refreshToken)`
  - calls `requestAuthStatus(...)`
  - only caches/returns the token when `authMethod === "chatgpt"`
  - clears cache on errors

Anchor:
- `codex_app_asar/.vite/build/main.js:527` (`getAuthToken`, `requestAuthStatus`, `fetchAuthToken`)

Protocol schema (v1):
- `docs/_generated/app-server-schema/v1/GetAuthStatusParams.json`
- `docs/_generated/app-server-schema/v1/GetAuthStatusResponse.json`

## VSCode Bridge: `account-info` (JWT Decode)

The renderer calls `vscode://codex/account-info` to display user/account metadata.

Main process handler:
- calls `this.mcpConnection.getAuthToken({ refreshToken: false })`
- treats the token as a JWT and decodes the payload (`token.split(".")[1]`, base64url)
- extracts claims:
  - `https://api.openai.com/auth`:
    - `chatgpt_account_id`
    - `chatgpt_user_id`
    - `chatgpt_plan_type`
  - `https://api.openai.com/profile`:
    - `email`

Returns:
- `{ accountId, userId, plan, email }` (or nulls on failure)

Anchor:
- `codex_app_asar/.vite/build/main.js:531` (`"account-info": async () => { ... }`)

## Open-Source Implementation (`codex`)

### `getAuthStatus` (v1)

`codex app-server` implements `getAuthStatus` by:
- optionally refreshing the token (`refresh_token`) when not in external auth mode
- returning `{ auth_method, auth_token }` (token only when `include_token=true`)
- honoring whether the active model provider requires OpenAI auth (`requires_openai_auth`)

Anchor:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:1207` (`async fn get_auth_status(...)`)

### Credential storage (`CODEX_HOME/auth.json` and/or keyring)

Open-source `codex` persists credentials based on `AuthCredentialsStoreMode`:
- `File` -> `CODEX_HOME/auth.json`
- `Keyring` / `Auto` -> OS keyring (with file fallback for `Auto`)
- `Ephemeral` -> memory-only

Anchors:
- `codex/codex-rs/core/src/auth/storage.rs:31` (`enum AuthCredentialsStoreMode`)
- `codex/codex-rs/core/src/auth/storage.rs:43` (`struct AuthDotJson`)
- `codex/codex-rs/core/src/auth/storage.rs:59` (`get_auth_file(...)=codex_home.join(\"auth.json\")`)

## Notes

- Desktop's `account-info` relies on a JWT-like token being available. In API-key auth mode
  (`authMethod === "apikey"`), the desktop `getAuthToken` helper returns `null`, so account-info
  will not populate ChatGPT account metadata.
