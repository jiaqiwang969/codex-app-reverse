# M-09 Updates and Telemetry Surfaces - DDD Requirements Mirror

This document mirrors `docs/09-updates-telemetry.md` while re-walking the same discovery path
against the app bundle payload and the Desktop Shell bundle, then translating the findings into
DDD-style engineering language for cross-cutting "update + observability" concerns.

## Sources and traceability

Primary source notes:
- `docs/09-updates-telemetry.md`

Update framework artifacts (mounted DMG volume in this workspace):
- `/Volumes/Codex Installer 1/Codex.app/Contents/Frameworks/Sparkle.framework`
- `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/native/sparkle.node`

Update feed + build metadata (extracted asar):
- `codex_app_asar/package.json:81` (`codexSparkleFeedUrl`)

Sparkle public key (bundle metadata):
- `/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist` (`SUPublicEDKey`)

Telemetry / error reporting wiring:
- Desktop Shell: `codex_app_asar/.vite/build/main.js` (Sparkle manager, Sentry DSN, telemetry intake)
- Preload bridge: `codex_app_asar/.vite/build/preload.js` (Sentry init options IPC)
- Renderer UI: `codex_app_asar/webview/index.html` + `assets/index-C4i7VkvA.js` (CSP + Statsig)

Reproduction commands (selected):
```bash
# Sparkle artifacts (bundle-level)
ls -la "/Volumes/Codex Installer 1/Codex.app/Contents/Frameworks" | rg "Sparkle|Squirrel"
ls -la "/Volumes/Codex Installer 1/Codex.app/Contents/Resources/native/sparkle.node"

# Sparkle public key (Info.plist)
plutil -p "/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist" | rg "SUPublicEDKey"

# Sparkle feed URL (asar package metadata)
rg -n "codexSparkleFeedUrl" codex_app_asar/package.json

# Sparkle manager wiring + feed resolution (Desktop Shell bundle)
rg -n "class Dse\\{|Sparkle initializing with feed|resolveFeedUrl\\(\\)" codex_app_asar/.vite/build/main.js | head

# Telemetry intake + ddforward (Desktop Shell bundle)
rg -n "telemetry/intake|ddforward|/api/v2/logs" codex_app_asar/.vite/build/main.js | head

# Sentry wiring and renderer id header (Desktop Shell bundle)
rg -n "ingest\\.us\\.sentry\\.io|sentry-electron-renderer-id|codex_desktop:get-sentry-init-options|trigger-sentry-test" codex_app_asar/.vite/build/main.js | head

# Renderer CSP and Statsig endpoint
nl -ba codex_app_asar/webview/index.html | sed -n "1,40p"
rg -n "https://ab\\.chatgpt\\.com/v1" codex_app_asar/webview/assets/index-C4i7VkvA.js | head
```

## Bounded context and purpose

Bounded context: Updates and Observability (cross-cutting)

Purpose:
- Provide an auto-update capability for the Desktop Application Deployment Unit (macOS) using a
  platform-appropriate framework (Sparkle).
- Provide runtime observability surfaces:
  - crash/error reporting (Sentry),
  - log/telemetry shipping (Datadog-style log payloads via a first-party telemetry intake),
  - feature flagging/experimentation (Statsig endpoint allowlisted by CSP).

DDD framing:
- This is a cross-cutting support context that integrates the Desktop Shell and Renderer UI with
  external systems. It is best modeled as ports/adapters and policies, not as domain aggregates.

## Observed facts (validated)

### Auto-update (Sparkle)

Bundle-level evidence:
- Sparkle framework is shipped: `/Volumes/Codex Installer 1/Codex.app/Contents/Frameworks/Sparkle.framework`
- Sparkle native binding exists: `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/native/sparkle.node`
- Sparkle public key is configured via `SUPublicEDKey` in Info.plist
  (`/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist`)
- The packaged feed URL is declared in asar metadata:
  `codex_app_asar/package.json:81` (`codexSparkleFeedUrl = https://persistent.oaistatic.com/codex-app-prod/appcast.xml`)

Desktop Shell wiring:
- The Desktop Shell contains a Sparkle manager that:
  - disables Sparkle on non-darwin platforms and in dev builds,
  - resolves the feed URL from packaged metadata via `KE("codexSparkleFeedUrl")` (method name
    `resolveFeedUrl()` in the bundle),
  - attempts to load `sparkle.node` from multiple candidates under `process.resourcesPath`.

Source: `codex_app_asar/.vite/build/main.js:527` (Sparkle manager and `resolveFeedUrl` implementation).

Requirements interpretation:
- Auto-update is a first-party capability controlled by packaging/build flags and enforced by the
  Desktop Shell at runtime.

### Error reporting (Sentry)

Renderer -> Desktop Shell query:
- The preload bridge exposes `getSentryInitOptions()` by calling synchronous IPC
  `codex_desktop:get-sentry-init-options` and caching the result.

Source: `codex_app_asar/.vite/build/preload.js:1`.

Desktop Shell evidence:
- The Desktop Shell bundle contains a Sentry DSN constant and renderer IPC/header wiring,
  including the header key `sentry-electron-renderer-id` (`codex_app_asar/.vite/build/main.js:512`)
  and a Sentry ingest URL (`codex_app_asar/.vite/build/main.js:31`).
- A debug/test error trigger exists via IPC (`codex_desktop:trigger-sentry-test`)
  (`codex_app_asar/.vite/build/main.js:486`).

Requirements interpretation:
- Sentry is integrated as an observability port spanning both renderer and main, with preload acting
  as the safe adapter for renderer access to init config.

### Logging / telemetry shipping (Datadog-style payloads via telemetry intake)

The Desktop Shell bundle implements log batching and shipping with:
- A first-party telemetry intake base URL:
  `https://chat.openai.com/ces/v1/telemetry/intake` (`codex_app_asar/.vite/build/main.js:363`)
- A forwarded Datadog logs path encoded via `ddforward`, including `/api/v2/logs` and query params
  such as `ddsource`, `dd-api-key`, `dd-evp-origin`, `dd-request-id`
  (`codex_app_asar/.vite/build/main.js:364`).
- A failure policy that disables the logger on 401/403 ("invalid_client_token")
  (`codex_app_asar/.vite/build/main.js:364`).

Requirements interpretation:
- Telemetry shipping is mediated by a first-party intake endpoint rather than posting directly to
  a Datadog public domain; the payload format/forwarding indicates Datadog-compatible ingestion.

### Feature flags / experimentation (Statsig)

Renderer CSP allowlist:
- `connect-src 'self' https://ab.chatgpt.com` (`codex_app_asar/webview/index.html:11`)

Renderer bundle evidence:
- `https://ab.chatgpt.com/v1` appears in the main renderer bundle (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2853`).

Requirements interpretation:
- The renderer is expected to connect directly to the feature flagging endpoint, and the CSP is
  explicitly configured to permit this.

### Backend analytics default (app-server flag)

The Desktop Shell spawns the embedded local backend with `--analytics-default-enabled`
(`codex_app_asar/.vite/build/main.js:530`).

Note: the detailed backend policy for this flag is documented in `docs/M-07-cli-app-server.md`.

## Responsibilities (engineering language)

This bounded context is responsible for:
- Update capability: check/download/install updates in supported environments (macOS packaged builds).
- Error reporting: capture and forward exceptions with consistent identity across renderer/main.
- Telemetry/log shipping: batch and deliver logs to a first-party intake with backoff/disable
  policies.
- Experimentation: allow renderer access to a feature-flagging service under a constrained CSP.

## Ports and adapters (integration points)

Ports to external systems:
- Sparkle update feed (appcast) + Sparkle verification key (SUPublicEDKey).
- Sentry ingest service (DSN configured in Desktop Shell).
- Telemetry intake endpoint (`chat.openai.com/ces/v1/telemetry/intake`) with Datadog-compatible
  forwarding (`ddforward=/api/v2/logs?...`).
- Feature flagging endpoint (`https://ab.chatgpt.com/v1`).

Internal adapters:
- Desktop Shell Sparkle manager:
  - loads `sparkle.node` via `${process.resourcesPath}/native/sparkle.node`
    (packaged -> `Contents/Resources/native/sparkle.node`)
    Anchor: `codex_app_asar/.vite/build/main.js:527`
  - a second copy exists at `Contents/Resources/app.asar.unpacked/native/sparkle.node` (auto-unpack
    artifact); the two files can differ in raw SHA256 due to signature blob differences while still
    reporting the same `CDHash` under `codesign -dv`
  - resolves feed URL, exposes "check for updates"
- Preload bridge IPC for Sentry init options and debug/test error trigger.
- Renderer CSP policy and direct network client for feature flags.

## Policies, commands, and events (cross-cutting)

Update policies:
- Sparkle is disabled on non-darwin platforms and when the app is not packaged (dev builds).
- The feed URL is resolved from packaged metadata; missing feed URL skips auto-update.

Telemetry policies:
- Telemetry/logging disables itself after 401/403 responses (invalid token).

Renderer network policy:
- CSP `connect-src` restricts direct renderer egress to `self` and `ab.chatgpt.com`.

Commands/events (conceptual):
- CheckForUpdatesRequested (menu-driven; Desktop Shell delegates to Sparkle manager).
- ErrorCaptured / ErrorReported (renderer/main to Sentry).
- LogBatchFlushed / TelemetryDisabled (Desktop Shell telemetry pipeline).
- FeatureFlagsFetched (renderer to ab.chatgpt.com).

## Invariants and constraints

- Sparkle requires:
  - packaged macOS build,
  - a configured feed URL,
  - a loadable native addon (`sparkle.node`) candidate.
- Renderer direct network access is constrained by CSP; feature flagging requires the ab.chatgpt.com
  allowlist to remain present.
- Telemetry shipping must tolerate failures and enforce disable policies on authentication errors.

## Open questions

- None for this layer.
