# Recommended Skills + Installation Path Coupling

This document covers the **recommended skills** subsystem found in the Codex Desktop Electron app,
and how it installs skills into locations that the open-source `codex` backend will discover via
its skills loader.

## Desktop Side: Data Source + Cache

The Electron main bundle contains a “recommended skills” loader that:
- pulls from a Git repo: `https://github.com/openai/skills.git` (branch `main`)
- maintains a vendor cache under `CODEX_HOME/vendor_imports/`
- reads a curated directory (join of `["skills", ".curated"]`)
- writes a cache file: `CODEX_HOME/vendor_imports/skills-curated-cache.json`

Anchors:
- repo + branch + loader: `codex_app_asar/.vite/build/main.js:422` (look for `o9="https://github.com/openai/skills.git"`, `s9="main"`, `async function av({refresh...})`)
- renderer fetch API name: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2520` (`useFetchFromVSCode("recommended-skills"...)`)
- main RPC handler: `codex_app_asar/.vite/build/main.js:531` (`"recommended-skills": async({refresh}) => av(...)`)

## Desktop Side: Install Flow

Renderer:
- invokes `useMutationFromVSCode("install-recommended-skill")`
- after success it:
  - invalidates the `recommended-skills` query cache
  - triggers a skills refresh by bumping the shared object `skills_refresh_nonce`
  - re-fetches `skills/list` from the app-server via `useSkills(...)`

Anchors:
- renderer install mutation + refresh logic: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2853` (look for `useMutationFromVSCode("install-recommended-skill"` and `useSharedObject("skills_refresh_nonce")`)
- shared object transport: `docs/23-shared-objects-and-feature-overrides.md`

Main:
- implements `install-recommended-skill` via an internal RPC map
- validates `repoPath` is inside the repo root (`lR(...)` path-traversal guard)
- ensures the recommended skills repo exists (calls `av({refresh:true,...})` if needed)
- copies either a directory (recursive) or a single `SKILL.md` into the destination

Anchors:
- install RPC entry: `codex_app_asar/.vite/build/main.js:531` (`"install-recommended-skill": async({skillId, repoPath, installRoot}) => ...`)
- installer implementation: `codex_app_asar/.vite/build/main.js:422` (`async function x9({skillId, repoPath, installRoot, ...})`)
- repoPath validation: `codex_app_asar/.vite/build/main.js:422` (`function lR(...)` throws `Invalid skill repo path`)

### Install Destinations (Key Coupling Point)

The installer chooses between two destinations:
1) If `installRoot` is provided (project install): `installRoot/.codex/skills/<skillId>`
2) Otherwise (user install): `CODEX_HOME/skills/<skillId>` (deprecated-but-supported user skills root)

Anchor:
- `const d = n ? join(installRoot, ".codex", "skills") : join(CODEX_HOME, "skills")`:
  `codex_app_asar/.vite/build/main.js:422` (inside `x9`)

## Open-Source Side: Why These Paths Work

In open-source `codex`, the skills loader builds skill roots from the config layer stack:
- **Project layer** contributes `<project>/.codex/skills` as `SkillScope::Repo`
- **User layer** contributes `$CODEX_HOME/skills` (deprecated) and `$HOME/.agents/skills`

Anchor:
- skill roots from config layers: `codex/codex-rs/core/src/skills/loader.rs:182` (Project/User cases)

Also, the config loader creates a project layer for any directory that has a `.codex/` folder
*even if `.codex/config.toml` is missing* (empty config entry), so installing into
`<project>/.codex/skills` is sufficient to make that root discoverable.

Anchor:
- `.codex/` folder implies a project layer entry (empty config when config.toml not found):
  `codex/codex-rs/core/src/config_loader/mod.rs:700`

## Remove Skill (Desktop-Side)

The renderer also calls `useMutationFromVSCode("remove-skill")`, which the main bundle implements
as a safe delete that resolves candidate paths and removes only if the target is considered
removable.

Anchors:
- renderer mutation name: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2520`
- main RPC entry: `codex_app_asar/.vite/build/main.js:531` (`"remove-skill": async({skillPath}) => y9(...)`)
- delete implementation + candidate path logic: `codex_app_asar/.vite/build/main.js:422` (`async function y9(...)`, `function w9(...)`)

