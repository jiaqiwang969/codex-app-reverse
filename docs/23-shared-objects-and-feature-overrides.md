# Shared Objects + Feature Override Injection (`features.*`)

This document describes a **desktop-internal shared object** key/value mechanism (renderer <-> main),
and how one key (`statsig_default_enable_features`) is used to inject `features.*` config overrides
into `codex app-server` `thread/start` requests.

This is an important coupling point between:
- the **Codex Desktop** Electron app (from `Codex.dmg`), and
- the open-source **`codex app-server`** configuration system (in `codex/`).

## Shared Object Repository (Main Process)

The main process maintains an in-memory KV store with a subscriber list:
- Implementation: `class i9` (store + `addSubscriber()` + `get()`/`set()`).
  - Anchor: `codex_app_asar/.vite/build/main.js:422`

The per-host runtime wiring creates a new repository and pre-seeds `host_config`:
- Anchor: `codex_app_asar/.vite/build/main.js:534` (constructs `this.sharedObjectRepository=new i9` and `set("host_config", host)`).

## Message Flow (Renderer <-> Main)

The shared object mechanism is implemented on top of the desktop-internal message bus
(`type`-discriminated messages; see `docs/14-electron-message-protocol.md`).

### Renderer API: `useSharedObject(key)`

Renderer-side hook:
- Subscribes on mount via `shared-object-subscribe`
- Unsubscribes on unmount via `shared-object-unsubscribe`
- Updates local state on `shared-object-updated`
- Writes via `shared-object-set`

Anchor: `codex_app_asar/webview/assets/index-C4i7VkvA.js:264` (`function useSharedObject`)

### Main Process Handling

Main process message handler cases:
- `shared-object-subscribe`: registers sender webContents as a subscriber for a key, and immediately replies with the current value
- `shared-object-unsubscribe`: removes the sender from the subscriber set
- `shared-object-set`: updates the repository and fan-outs `shared-object-updated` to subscribers

Anchor: `codex_app_asar/.vite/build/main.js:533` (`case"shared-object-subscribe"`, etc.)

### Shared Object Keys Observed In Renderer Bundle

From a static scan of `useSharedObject("...")` call sites (renderer bundle):
- `composer_prefill`
- `diff_comment_drafts`
- `diff_comments`
- `diff_comments_from_model`
- `host_config`
- `skills_refresh_nonce`
- `statsig_default_enable_features`

## Feature Override Injection: `features.*`

Both renderer and main implement the same concept:
- Maintain an object of “default feature overrides” (key -> JSON value, typically booleans).
- When starting a thread, merge these overrides into `ThreadStartParams.config` under dotted keys
  prefixed with `features.`.
- Explicit per-request `params.config` entries win over defaults.

### Renderer Implementation (Webview Bundle)

Helpers:
- Prefix constant: `FEATURE_CONFIG_PREFIX="features."`
- Merge helper: `applyFeatureOverridesToThreadStartParams(params, overrides)`

Anchor: `codex_app_asar/webview/assets/index-C4i7VkvA.js:88` (`FEATURE_CONFIG_PREFIX`, `applyFeatureOverridesToThreadStartParams`)

Thread start request path:
- `AppServerManager` maintains `defaultFeatureOverrides` (`setDefaultFeatureOverrides`)
  - Anchor: `codex_app_asar/webview/assets/index-C4i7VkvA.js:180`
- When building `thread/start` params, it calls `applyFeatureOverridesToThreadStartParams(...)`
  - Anchor: `codex_app_asar/webview/assets/index-C4i7VkvA.js:182`

Binding shared object -> manager default overrides:
- `UseDefaultFeatureOverrides` reads `useSharedObject("statsig_default_enable_features")` and calls
  `appServerManager.setDefaultFeatureOverrides(value ?? null)`.
  - Anchor: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2858`

### Main Implementation (Electron Main Bundle)

Main-side helpers (parallel to renderer):
- Prefix constant: `Nw="features."`
- Merge helper: `cG(params, overrides)` (merges `uG(overrides)` into `params.config`)

Anchor: `codex_app_asar/.vite/build/main.js:31`

Main-side thread start path:
- The main-process app-server connection reads the shared object value and injects it into
  `thread/start` params during `startThread(...)`.
  - Anchor: `codex_app_asar/.vite/build/main.js:527`

## How This Reaches Open-Source `codex app-server`

At the JSON-RPC layer, `thread/start` accepts a free-form config bag:
- `ThreadStartParams.config`: object with `additionalProperties: true`
  - Anchor: `docs/_generated/app-server-schema/v2/ThreadStartParams.json:22`

On the server side, request `params.config` is treated as dotted-path config overrides:
- `derive_config_from_params(...)` merges `request_overrides` (from `params.config`) into the
  effective `Config` via `ConfigBuilder::cli_overrides(...)`.
  - Anchor: `codex/codex-rs/app-server/src/codex_message_processor.rs:4859`

This means any `features.<feature_key>` entries injected by the desktop app can toggle runtime
feature gates in the open-source backend.

