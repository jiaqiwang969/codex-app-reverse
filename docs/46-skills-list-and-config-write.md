# Skills API (`skills/list`, `skills/config/write`)

Codex Desktop discovers and toggles skills through the `codex app-server` API. This ties the
desktop UI to:
- the open-source skills loader (skill roots from config layers + agents directories),
- the user-layer skill disable list persisted into `config.toml`,
- the skill cache and `forceReload` behavior.

## Renderer: `skills/list` Wrapper (Logging + Fallback)

The renderer app-server manager implements:

- `listSkills(cwds, { forceReload? })` -> JSON-RPC `skills/list`

It constructs params like:
- if `cwds` empty: omit `cwds` (server defaults to session cwd)
- if `forceReload`: set `forceReload: true`

Then it logs basic health metrics:
- request: `cwdsCount`, `forceReload`
- response: counts skills missing `shortDescription` (or legacy `short_description`)

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`async listSkills(Ye, lt){ ... sendRequest(\"skills/list\", ct) ... }`)

## Renderer: `skills/config/write` Wrapper

The renderer app-server manager exposes:

- `writeSkillConfig(params)` -> JSON-RPC `skills/config/write`

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:181` (`writeSkillConfig`)

## Protocol Shapes (Generated JSON Schema)

### `skills/list`

Params:
- `docs/_generated/app-server-schema/v2/SkillsListParams.json`
  - `cwds: string[]` (empty means "use session cwd")
  - `forceReload: boolean`

Response:
- `docs/_generated/app-server-schema/v2/SkillsListResponse.json`
  - `data: SkillsListEntry[]` where each entry has `cwd`, `skills[]`, `errors[]`
  - `SkillMetadata` includes `scope` and optional `dependencies` (tool dependencies)

### `skills/config/write`

Params:
- `docs/_generated/app-server-schema/v2/SkillsConfigWriteParams.json`
  - `path: string`
  - `enabled: boolean`

Response:
- `docs/_generated/app-server-schema/v2/SkillsConfigWriteResponse.json`
  - `effectiveEnabled: boolean`

## Open-Source Implementation (`codex`)

### `skills/list` handler and caching

App-server dispatch:
- `skills/list` -> `skills_list(...)`

The handler:
- defaults cwds to the session cwd when request cwds are empty
- calls `SkillsManager::skills_for_cwd(cwd, force_reload)`
- returns `disabled_paths` information by marking each skill as enabled/disabled

Anchors:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:4031` (`skills_list`)
- `codex/codex-rs/core/src/skills/manager.rs:65` (`skills_for_cwd(..., force_reload)`)

The `SkillsManager` maintains an in-memory per-cwd cache:
- returns cached results when `force_reload` is false
- rebuilds config layer stack for the cwd and reloads skills when `force_reload` is true

Anchor:
- `codex/codex-rs/core/src/skills/manager.rs:65` (cache check + reload behavior)

### `skills/config/write` persistence semantics

App-server dispatch:
- `skills/config/write` -> `skills_config_write(...)`

This uses the config persistence engine to update the user config and then clears the skills
cache so subsequent `skills/list` reflects the change.

Anchors:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:4056` (`skills_config_write`)
- `codex/codex-rs/core/src/config/edit.rs:45` (`ConfigEdit::SetSkillConfig`)
- `codex/codex-rs/core/src/config/edit.rs:409` (`set_skill_config`)

Key behavior (denylist-style):
- `enabled: false` writes/updates an entry under `skills.config` with `enabled = false`
- `enabled: true` removes the matching entry (no entry means enabled by default)

Anchor:
- `codex/codex-rs/core/src/config/edit.rs:478` (enabled removes entry; disabled inserts/updates entry)

### System skills installation (embedded in the CLI)

On startup, open-source `codex` installs embedded "system skills" into:
- `CODEX_HOME/skills/.system`

This is a CLI packaging detail that affects what the desktop sees via `skills/list`.

Anchors:
- `codex/codex-rs/core/src/skills/system.rs:24` (`SYSTEM_SKILLS_DIR_NAME = ".system"`)
- `codex/codex-rs/core/src/skills/system.rs:51` (`install_system_skills`)

