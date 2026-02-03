# Updates + Telemetry Surfaces

## Auto-Update (Sparkle)
Evidence that Sparkle is used for updates:
- `Codex.app` ships `Sparkle.framework`:
  `/Volumes/Codex Installer 1/Codex.app/Contents/Frameworks/Sparkle.framework`
- Node native binding: `/Volumes/Codex Installer 1/Codex.app/Contents/Resources/native/sparkle.node`
- Feed URL (asar package metadata):
  `codex_app_asar/package.json:81` -> `https://persistent.oaistatic.com/codex-app-prod/appcast.xml`
- Sparkle public key in `Info.plist`:
  `/Volumes/Codex Installer 1/Codex.app/Contents/Info.plist:76` (`SUPublicEDKey`)

## Error Reporting (Sentry)
The renderer can request Sentry init options via the preload bridge:
- `codex_app_asar/.vite/build/preload.js:1` (`codex_desktop:get-sentry-init-options`)

The Electron main bundle contains extensive Sentry wiring (renderer/main IPC fallback, renderer id
header, test error trigger, etc). This is visible via string references in the JS bundles.

## Logging / Analytics (Datadog)
The main bundle includes a Datadog client that POSTs logs to a Datadog intake endpoint (e.g.
`/api/v2/logs`) with an internal forwarding parameter, and disables itself on 401/403.

The desktop also writes its own local log files (rotated + retained) and supports an in-app
`export-logs` action. See:
- `docs/63-desktop-logs-file-logger-and-export.md`

The embedded `codex app-server` is spawned with `--analytics-default-enabled` in first-party
contexts (`codex_app_asar/.vite/build/main.js:530`), while CLI help indicates app-server analytics
are otherwise opt-in.

## Feature Flags (Statsig)
The renderer CSP explicitly allows connecting to:
- `https://ab.chatgpt.com` (`codex_app_asar/webview/index.html:11`)

The renderer bundle contains a Statsig network config pointing to:
- `https://ab.chatgpt.com/v1` (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2853`)
