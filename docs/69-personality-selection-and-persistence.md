# Personality (`friendly` / `pragmatic`) Selection And Persistence

Codex Desktop exposes a “personality” setting that is sent to `codex app-server` as part of
`thread/start` and `turn/start` and is persisted across sessions.

## Protocol Surface

Protocol enum:
- `Personality = "friendly" | "pragmatic"`

Used by:
- `thread/start` param: `personality?: Personality | null`
- `turn/start` param: `personality?: Personality | null` (override for this + subsequent turns)

Anchors:
- `docs/_generated/app-server-schema/codex_app_server_protocol.schemas.json:6604` (`Personality`)
- `docs/_generated/app-server-schema/codex_app_server_protocol.schemas.json:6619` (`ThreadStartParams.personality`)
- `docs/_generated/app-server-schema/codex_app_server_protocol.schemas.json:8238` (`TurnStartParams.personality`)

## Renderer: In-Memory Personality On The AppServerManager

The renderer-side app-server manager stores personality in memory:
- `setPersonality(value)` / `getPersonality()`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:180` (`setPersonality`, `getPersonality`)

`startTurn(...)` always includes `personality: this.personality` in the `turn/start` request params,
making it a “sticky” override behavior at the protocol level.

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`async startTurn(...) { ... personality:this.personality ... }`)

## Renderer: Persistence Mechanism (`usePersonality`)

The UI keeps a persisted atom:
- key: `composer-personality`
- default: `"friendly"`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:182` (`aPersonality=persistedAtom("composer-personality","friendly")`)

When personality changes, `usePersonality()` does three things:
1) updates the in-memory manager: `appServerManager.setPersonality(value)`
2) updates the persisted atom (`composer-personality`)
3) persists to `codex` config via `config/value/write`:
   - `keyPath: "model_personality"`
   - `mergeStrategy: "upsert"`
   - `filePath` + `expectedVersion` taken from `useUserConfig().configWriteTarget`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2500` (`function usePersonality() { ... writeConfigValue({ keyPath:"model_personality", ... }) ... }`)

Notes:
- The hook is gated behind a feature flag: `codex_rollout_personality`.
- After write, the UI invalidates `USER_CONFIG_QUERY_KEY` and `["user-saved-config"]` queries.

## UI Entry Point

The bundle includes a slash-command component:
- `PersonalitySlashCommand`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:2500` (`function PersonalitySlashCommand(...)`)

