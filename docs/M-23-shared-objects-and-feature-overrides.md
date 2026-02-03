# M-23 Shared Objects + Feature Override Injection (`features.*`) - DDD Requirements Mirror

This document mirrors `docs/23-shared-objects-and-feature-overrides.md` by re-walking the desktop
artifacts (renderer bundle + Electron main bundle) and translating the shared-object mechanism and
`features.*` override injection into DDD-oriented integration requirements.

## Sources and traceability

Primary source notes:
- `docs/23-shared-objects-and-feature-overrides.md`

Desktop artifacts (extracted asar):
- Main process shared object store: `codex_app_asar/.vite/build/main.js:422` (`class i9`)
- Per-host shared object repository wiring: `codex_app_asar/.vite/build/main.js:534`
  (`this.sharedObjectRepository=new i9` + `set("host_config", host)`)
- Desktop message handler cases: `codex_app_asar/.vite/build/main.js:533`
  (`case"shared-object-subscribe"`, `case"shared-object-unsubscribe"`, `case"shared-object-set"`)
- Main-side feature override merge helper: `codex_app_asar/.vite/build/main.js:31` (`Nw="features."`, `cG(...)`)
- Main-side thread start injection: `codex_app_asar/.vite/build/main.js:527` (`startThread(...)` reads `statsig_default_enable_features`)

- Renderer hook: `codex_app_asar/webview/assets/index-C4i7VkvA.js:264` (`useSharedObject`)
- Renderer write path uses `shared-object-set`: `codex_app_asar/webview/assets/index-C4i7VkvA.js:224`
- Renderer-side feature override merge helper: `codex_app_asar/webview/assets/index-C4i7VkvA.js:88`
  (`FEATURE_CONFIG_PREFIX="features."`, `applyFeatureOverridesToThreadStartParams(...)`)
- Renderer-side thread/start param construction uses overrides: `codex_app_asar/webview/assets/index-C4i7VkvA.js:182`
  (`applyFeatureOverridesToThreadStartParams(...)`)
- Binding shared object -> default feature overrides: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2858`
  (`UseDefaultFeatureOverrides`)

Published language contract:
- `thread/start` accepts a free-form config bag:
  `docs/_generated/app-server-schema/v2/ThreadStartParams.json:22` (`config.additionalProperties: true`)

Open-source backend config merge behavior:
- Per-request dotted-path overrides (`params.config`) are merged into ConfigBuilder CLI overrides:
  `codex/codex-rs/app-server/src/codex_message_processor.rs:4859` (`derive_config_from_params`)

## Bounded contexts and purpose

Primary bounded contexts involved:
- Desktop Shell (Electron main process)
- Renderer UI (Webview Client)
- App-Server (Local Backend, `codex app-server`)

Purpose (this layer):
- Provide a desktop-internal shared state mechanism (a key/value repository) to coordinate values
  across renderer and main.
- Use one shared object key (`statsig_default_enable_features`) as a cross-cutting input that
  influences backend behavior by injecting `features.*` dotted-path config overrides into
  `thread/start` requests.

DDD framing:
- The shared object repository is an internal "integration state" component: it is not a domain
  model, but a coordination mechanism for cross-layer state inside the desktop bounded context.
- The `thread/start` `params.config` bag is a Published Language extension point that the desktop
  uses as a policy injection channel into the App-Server bounded context.

## Shared object repository (desktop-internal state)

### Repository (main process): in-memory KV + subscribers

Observed behavior:
- The Desktop Shell maintains an in-memory store with a subscriber set:
  - `get(key)` returns the current value (if present).
  - `set(key, value)` updates the store and notifies subscribers; `undefined` deletes the key.
  - `addSubscriber(fn)` registers a callback `(key, value)` and returns an unsubscribe function.
  (`codex_app_asar/.vite/build/main.js:422`)

Per-host wiring:
- A per-host runtime context constructs a fresh repository and pre-seeds `host_config`:
  `this.sharedObjectRepository=new i9` and `this.sharedObjectRepository.set("host_config", host)`.
  (`codex_app_asar/.vite/build/main.js:534`)

Requirements interpretation:
- Shared objects are host-scoped in the desktop runtime (each host context owns its repository).
- The repository is memory-resident and intended for coordination (not as durable storage).

### Transport (renderer <-> main): desktop-internal message types

Renderer API:
- The renderer exposes `useSharedObject(key)` which:
  - subscribes via `shared-object-subscribe`
  - unsubscribes via `shared-object-unsubscribe`
  - receives updates via `shared-object-updated`
  - writes via `shared-object-set`
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:264`, `codex_app_asar/webview/assets/index-C4i7VkvA.js:224`)

Main handling:
- The Desktop Shell message handler supports:
  - `shared-object-subscribe`: register the sender as a subscriber for a key and reply immediately
    with the current value
  - `shared-object-unsubscribe`: remove sender from the subscriber set
  - `shared-object-set`: update the repository and fan out `shared-object-updated`
  (`codex_app_asar/.vite/build/main.js:533`)

Requirements interpretation:
- The desktop-internal message protocol provides a small, explicit "shared object port" with:
  - subscribe/unsubscribe semantics
  - last-value snapshot on subscribe
  - update fan-out to interested renderers

### Observed shared object keys (renderer call sites)

The renderer bundle references exactly these `useSharedObject("...")` keys:
- `composer_prefill`
- `diff_comment_drafts`
- `diff_comments`
- `diff_comments_from_model`
- `host_config`
- `skills_refresh_nonce`
- `statsig_default_enable_features`
(`codex_app_asar/webview/assets/index-C4i7VkvA.js:2858`, plus static scan described in `docs/23-*.md`)

## Feature override injection (`features.*`)

This section models the feature override merge as an explicit policy: a default feature override
object is translated into dotted-path config entries under `features.*` and merged into
`ThreadStartParams.config`.

### Policy: merge defaults into thread/start config

Observed policy (both renderer and main):
- Maintain a default feature override object (key -> JSON value, typically booleans).
- When building `thread/start` params:
  - normalize keys to `features.<key>` (if missing prefix)
  - merge defaults into `params.config`
  - explicit per-request `params.config` entries win over defaults

Renderer implementation:
- Prefix constant `FEATURE_CONFIG_PREFIX="features."` and merge helper
  `applyFeatureOverridesToThreadStartParams(params, overrides)`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:88`)
- Thread start param construction applies the merge helper.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:182`)
- `UseDefaultFeatureOverrides` reads `useSharedObject("statsig_default_enable_features")` and
  sets the manager defaults via `setDefaultFeatureOverrides(value ?? null)`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2858`)

Main implementation:
- Prefix constant `Nw="features."` and merge helper `cG(params, overrides)`.
  (`codex_app_asar/.vite/build/main.js:31`)
- The main-side app-server connection injects shared-object-derived overrides during
  `startThread(...)`:
  - reads `sharedObjectRepository.get("statsig_default_enable_features")`
  - merges via `cG(...)`
  - sends `thread/start` with the merged params
  (`codex_app_asar/.vite/build/main.js:527`)

Requirements interpretation:
- Feature flag defaults can be injected at multiple points in the desktop stack; both are
  functionally a policy that modifies `thread/start` params before they cross the App-Server
  boundary.

## How this reaches the open-source App-Server config system

Published language extension point:
- `ThreadStartParams.config` is a free-form object (`additionalProperties: true`), so the desktop
  can add arbitrary dotted-path keys like `features.<name>`.
  (`docs/_generated/app-server-schema/v2/ThreadStartParams.json:22`)

Backend interpretation (open-source `codex`):
- Per-request overrides from `params.config` are treated as dotted-path overrides and merged into
  the effective backend configuration by:
  - converting JSON values to TOML
  - chaining these with process-wide CLI overrides (`--config`)
  (`codex/codex-rs/app-server/src/codex_message_processor.rs:4859`)

Requirements interpretation:
- `features.*` entries injected by the desktop become first-class config overrides inside the
  backend, and can toggle backend feature gates implemented via the config system.

## Invariants and constraints

- Shared objects are keyed by string and are not type-checked at the message protocol level; any
  consumer must handle missing keys and unexpected shapes defensively.
  (`codex_app_asar/.vite/build/main.js:422`, `codex_app_asar/.vite/build/main.js:533`)
- Override precedence:
  - default `features.*` entries are applied first
  - explicit `params.config` entries win (last-write-wins merge order)
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:88`, `codex_app_asar/.vite/build/main.js:31`)
- The `thread/start` contract must continue to allow free-form config keys for this mechanism to
  function; if `additionalProperties` were restricted, desktop feature injection would fail.
  (`docs/_generated/app-server-schema/v2/ThreadStartParams.json:22`)

## Observability and reproduction (selected)

```bash
# Main: shared object repository and per-host wiring
rg -n "class i9{" codex_app_asar/.vite/build/main.js
rg -n "sharedObjectRepository=new i9" codex_app_asar/.vite/build/main.js

# Main: message handler cases and update fan-out
rg -n 'case"shared-object-subscribe"|case"shared-object-unsubscribe"|case"shared-object-set"|shared-object-updated' \
  codex_app_asar/.vite/build/main.js

# Renderer: useSharedObject hook + key inventory
rg -n "function useSharedObject" codex_app_asar/webview/assets/index-C4i7VkvA.js
python - <<'PY'
import re
from pathlib import Path
s=Path('codex_app_asar/webview/assets/index-C4i7VkvA.js').read_text('utf-8', errors='replace')
print('\\n'.join(sorted(set(re.findall(r'useSharedObject\\(\\\"([^\\\"]+)\\\"\\)', s)))))
PY

# Feature override merge helpers (renderer + main) and main-side injection into startThread
rg -n 'FEATURE_CONFIG_PREFIX="features\\."' codex_app_asar/webview/assets/index-C4i7VkvA.js
rg -n 'Nw="features\\."' codex_app_asar/.vite/build/main.js
rg -n "statsig_default_enable_features" codex_app_asar/.vite/build/main.js

# Published language: ThreadStartParams.config is an open bag
nl -ba docs/_generated/app-server-schema/v2/ThreadStartParams.json | sed -n "18,32p"

# Backend: params.config merges into ConfigBuilder cli_overrides
nl -ba codex/codex-rs/app-server/src/codex_message_processor.rs | sed -n "4848,4885p"
```

## Open questions

- Is `statsig_default_enable_features` intended to be host-scoped (per-host shared object repo) or
  logically global across all hosts/windows?
- Should this `features.*` injection be treated as a stable compatibility contract between Desktop
  and App-Server, or as an internal implementation detail that may change across versions?
