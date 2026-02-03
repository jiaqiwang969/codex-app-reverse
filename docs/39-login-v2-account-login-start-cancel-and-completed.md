# Login (v2): `account/login/start` + `account/login/cancel` + `account/login/completed`

Codex Desktop onboarding implements login via the v2 account APIs exposed by `codex app-server`.

Two login modes are supported:
- ChatGPT OAuth (interactive browser-based flow)
- API key (direct)

The desktop UI (renderer) initiates login, the Rust backend runs/validates the flow and persists
credentials under `CODEX_HOME` (or keyring, depending on config), and the desktop reacts to an
`account/login/completed` notification to finish the UX.

## Renderer Flow (Desktop UI)

### API key login

Renderer calls:
- `sendRequest("account/login/start", { type: "apiKey", apiKey })`
- expects response `{ type: "apiKey" }`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`async loginWithApiKey(...) { ... account/login/start ... }`)

### ChatGPT login

Renderer calls:
- `sendRequest("account/login/start", { type: "chatgpt" })`
- expects response `{ type: "chatgpt", loginId, authUrl }`
- opens the auth URL in the system browser by sending a desktop message:
  - `messageBus.dispatchMessage("open-in-browser", { url: authUrl })`
- waits for an `account/login/completed` notification and resolves/rejects a Deferred:
  - supports cancellation via `AbortController`:
    - on abort: `sendRequest("account/login/cancel", { loginId })`

Anchors:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`async loginWithChatGpt(...) { ... account/login/start ... account/login/cancel ... }`)
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`OnboardingLoginPage ... dispatchMessage("open-in-browser", ...)`)

## Open-Source Backend (`codex app-server`)

### `account/login/start` implementation

In the Rust backend, v2 login entrypoints are implemented by:

- `login_api_key_v2(...)`
  - persists API key (via `login_api_key_common`)
  - responds with `LoginAccountResponse::ApiKey {}`
  - emits `account/login/completed` (success, no loginId)
  - emits `account/updated` with the current auth mode

Anchor:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:733`

- `login_chatgpt_v2(...)`
  - starts a local login server (`run_login_server`)
  - responds immediately with `LoginAccountResponse::Chatgpt { login_id, auth_url }`
  - spawns a background task that waits for completion (with timeout)
  - emits `account/login/completed` (includes the loginId, success/error)
  - on success, reloads auth and emits `account/updated`

Anchor:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:890`

Important detail: `login_chatgpt_common` sets `open_browser: false`, meaning the host app (Desktop)
is responsible for opening `auth_url` in a browser.

Anchor:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:768`

### `account/login/cancel` implementation

Cancellation is handled by `cancel_login_v2(...)`:
- parses the `login_id`
- attempts to cancel the currently active login attempt
- responds with a status enum (canceled / notFound)

Anchor:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:1011`

## Coupling To On-Disk Auth Storage

After a successful login, `codex` persists credentials according to `AuthCredentialsStoreMode`
and the `CODEX_HOME` directory. For file-based storage the default location is:
- `CODEX_HOME/auth.json`

Anchor:
- `codex/codex-rs/core/src/auth/storage.rs:59`

See also:
- `docs/38-auth-status-token-cache-and-account-info.md` (desktop token cache + JWT claim extraction)
