# M-24 Recommended Skills + Installation Path Coupling - DDD Requirements Mirror

This document mirrors `docs/24-recommended-skills-installation.md` by re-walking the desktop
artifacts (renderer bundle + Electron main bundle) and translating the "recommended skills" loader,
installer, and removal behavior into DDD-oriented integration requirements.

## Sources and traceability

Primary source notes:
- `docs/24-recommended-skills-installation.md`

Desktop artifacts (extracted asar):
- Recommended skills loader (repo + cache + curated root): `codex_app_asar/.vite/build/main.js:422`
  (`o9="https://github.com/openai/skills.git"`, `s9="main"`, `c9=["skills",".curated"]`,
  `async function av({refresh...})`)
- Recommended skills RPC handlers: `codex_app_asar/.vite/build/main.js:531`
  (`"recommended-skills"`, `"install-recommended-skill"`, `"remove-skill"`)
- Install implementation + path traversal guard + install destination selection:
  `codex_app_asar/.vite/build/main.js:422` (`async function x9(...)`, `function lR(...)`)
- Remove implementation + candidate resolution and removability guard:
  `codex_app_asar/.vite/build/main.js:422` (`async function y9(...)`, `function w9(...)`,
  `function D9(...)`)

Renderer artifacts:
- Recommended skills query (renderer -> main RPC): `codex_app_asar/webview/assets/index-C4i7VkvA.js:2520`
  (`useFetchFromVSCode("recommended-skills"...)`)
- Install mutation + refresh behavior: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2853`
  (`useMutationFromVSCode("install-recommended-skill"...)`, `useSharedObject("skills_refresh_nonce")`)
- Remove mutation: `codex_app_asar/webview/assets/index-C4i7VkvA.js:2520` (`useMutationFromVSCode("remove-skill"...)`)

Open-source backend coupling (skills discovery):
- Skill roots derived from config layers: `codex/codex-rs/core/src/skills/loader.rs:182`
  (Project -> `<project>/.codex/skills`, User -> `$CODEX_HOME/skills` + `$HOME/.agents/skills`)
- Project layer exists if `.codex/` directory exists (even without `.codex/config.toml`):
  `codex/codex-rs/core/src/config_loader/mod.rs:700`

Related desktop-internal mechanism:
- Shared object transport used for `skills_refresh_nonce`: `docs/23-shared-objects-and-feature-overrides.md`
  (DDD mirror: `docs/M-23-shared-objects-and-feature-overrides.md`)

## Bounded contexts and purpose

Primary bounded contexts involved:
- Desktop Shell (Electron main process)
- Renderer UI (Webview Client)
- Skills Discovery (open-source `codex` config/skills loader)
- Recommended Skills Catalog (external Git repository + curated directory layout)

Purpose (this layer):
- Provide a curated list of recommended skills in the UI, backed by a Git repository and a local
  cache under `CODEX_HOME/vendor_imports/`.
- Install a selected recommended skill into a filesystem location that the open-source backend
  will discover via its skills loader.

DDD framing:
- This is an integration workflow across contexts with multiple contracts:
  - desktop-internal RPC contracts (renderer <-> main) for list/install/remove
  - file system layout contracts (skill roots + skill package layout) for backend discovery
  - upstream repository structure contract (curated directory + `SKILL.md` conventions)

## Published language and integration contracts

### Upstream catalog contract (Git repo + curated directory)

The Desktop Shell pins an upstream catalog source:
- Repository URL: `https://github.com/openai/skills.git`
- Branch: `main`
- Curated directory path segments: `["skills", ".curated"]`
(`codex_app_asar/.vite/build/main.js:422`)

Requirements interpretation:
- The desktop treats the upstream repository structure (including the curated directory location)
  as an external contract: if the repo layout changes, recommended skills listing and install
  will break unless the desktop is updated.

### Desktop-internal RPC contract (renderer <-> main)

Observed RPC names:
- Query: `"recommended-skills"` -> list curated skills
- Command: `"install-recommended-skill"` -> materialize a skill into an install destination
- Command: `"remove-skill"` -> remove a previously installed skill directory
(`codex_app_asar/.vite/build/main.js:531`, `codex_app_asar/webview/assets/index-C4i7VkvA.js:2520`)

Requirements interpretation:
- These RPCs are a private contract inside the Desktop Shell bounded context; they are not part of
  the public App-Server Published Language (`docs/_generated/app-server-schema/**`).

### File-system integration contract (install destinations -> backend discovery)

Install destination policy (desktop):
- If `installRoot` is provided (project install), install to:
  - `<installRoot>/.codex/skills/<skillId>`
- Otherwise (user install), install to:
  - `<CODEX_HOME>/skills/<skillId>` (deprecated-but-supported user skills root)
(`codex_app_asar/.vite/build/main.js:422`)

Discovery policy (backend):
- The open-source backend constructs skill roots from config layers:
  - Project layer -> `<project>/.codex/skills` (`SkillScope::Repo`)
  - User layer -> `$CODEX_HOME/skills` (deprecated) and `$HOME/.agents/skills`
(`codex/codex-rs/core/src/skills/loader.rs:182`)

Key coupling point:
- The desktop installer writes into the same roots that the backend reads, so installation is a
  file-system-based integration between Desktop Shell and Skills Discovery.
- Because the config loader treats any directory containing `.codex/` as a project layer even when
  `.codex/config.toml` is missing, installing into `<project>/.codex/skills` is sufficient to make
  the skill root discoverable. (`codex/codex-rs/core/src/config_loader/mod.rs:700`)

## Responsibilities and orchestration

### Desktop Shell: recommended skills loader (source + cache)

Observed behavior:
- Uses a vendor cache directory under `CODEX_HOME/vendor_imports/` and a cache file
  `CODEX_HOME/vendor_imports/skills-curated-cache.json`. (`codex_app_asar/.vite/build/main.js:422`)
- Loads the curated list from the `skills/.curated` directory in the repo, parsing `SKILL.md`
  front-matter and optional `agents/openai.yaml` interface metadata to build a list of skill
  descriptors. (`codex_app_asar/.vite/build/main.js:422`)
- Caches results with a timestamp and can refresh on demand. (`codex_app_asar/.vite/build/main.js:422`)

Requirements interpretation:
- The Desktop Shell owns the "Recommended Skills projection" (a read model for the UI), derived
  from upstream repo state and persisted in a vendor cache file for resilience and startup speed.

### Renderer UI: list -> install -> refresh

Observed behavior:
- Fetches recommended skills via `useFetchFromVSCode("recommended-skills"...)`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2520`)
- Installs via `useMutationFromVSCode("install-recommended-skill"...)`.
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2853`)
- After install success:
  - invalidates the local query cache for `"recommended-skills"`
  - bumps shared object `skills_refresh_nonce` to trigger a skills refresh
  - re-fetches the installed skills list from the app-server (via `useSkills(...)` in the renderer)
  (`codex_app_asar/webview/assets/index-C4i7VkvA.js:2853`)

Requirements interpretation:
- Installation is treated as a state transition that must be reflected in two read models:
  - recommended skills list (to update "installed" UX, if any)
  - backend-discovered skills list (to expose the newly installed skill to other UI flows)

## Commands, policies, and invariants

### Query: RecommendedSkills

Policy:
- Prefer cached results when valid; refreshable on demand; fallback to cached results on errors
  (when cache exists). (`codex_app_asar/.vite/build/main.js:422`)

### Command: InstallRecommendedSkill

Inputs (observed in the RPC handler):
- `skillId` (string)
- `repoPath` (path inside the recommended skills repo)
- `installRoot` (optional; project install root)
(`codex_app_asar/.vite/build/main.js:531`)

Safety invariant (path traversal guard):
- Reject `repoPath` values that resolve outside the repo root (throws `Invalid skill repo path`).
  (`codex_app_asar/.vite/build/main.js:422`)

Materialization policy:
- Ensure the recommended skills repo is available (may refresh the repo on demand).
- Copy either a directory (recursive) or a single `SKILL.md` file into the computed destination.
  (`codex_app_asar/.vite/build/main.js:422`)

### Command: RemoveSkill (desktop-side)

Inputs (observed in the RPC handler):
- `skillPath` (string)
(`codex_app_asar/.vite/build/main.js:531`)

Removability invariant:
- The delete target must resolve to a directory that is strictly inside a `.codex/skills` path
  (including `$CODEX_HOME/skills` because CODEX_HOME is typically `~/.codex`), and it must not be
  the `.codex/skills` root itself. Otherwise, removal fails with
  `Skill path is not removable: <skillPath>`. (`codex_app_asar/.vite/build/main.js:422`)

Requirements interpretation:
- Removal is explicitly constrained to skill directories (not arbitrary filesystem paths), making
  the command safe to expose to the renderer.

## Observability and reproduction (selected)

```bash
# Desktop main: repo URL/branch/curated root + loader entrypoint
rg -n 'https://github.com/openai/skills\\.git|s9=\"main\"|c9=\\[\"skills\",\"\\.curated\"\\]|async function av' \
  codex_app_asar/.vite/build/main.js

# Desktop main: RPC names
rg -n '\"recommended-skills\"|\"install-recommended-skill\"|\"remove-skill\"' \
  codex_app_asar/.vite/build/main.js

# Desktop main: install destination policy (project vs user)
rg -n '\"\\.codex\",\"skills\"|Installing recommended skill to destination' \
  codex_app_asar/.vite/build/main.js

# Desktop main: remove-skill eligibility guard (must be under .codex/skills, not the root)
rg -n 'Skill path is not removable|function D9\\(|function I9\\(' codex_app_asar/.vite/build/main.js

# Renderer: query + mutations + shared-object refresh nonce
rg -n 'useFetchFromVSCode\\(\"recommended-skills\"|useMutationFromVSCode\\(\"install-recommended-skill\"|useMutationFromVSCode\\(\"remove-skill\"|skills_refresh_nonce' \
  codex_app_asar/webview/assets/index-C4i7VkvA.js

# Backend: skill roots include <project>/.codex/skills and $CODEX_HOME/skills
nl -ba codex/codex-rs/core/src/skills/loader.rs | sed -n '168,215p'

# Backend: presence of .codex/ implies a project layer (even if config.toml missing)
nl -ba codex/codex-rs/core/src/config_loader/mod.rs | sed -n '690,760p'
```

## Open questions

- Does the UI ever install into `$HOME/.agents/skills` (supported by the backend), or is the
  desktop policy intentionally limited to `<project>/.codex/skills` and `$CODEX_HOME/skills`?
- What is the intended lifecycle for `CODEX_HOME/vendor_imports/skills` (e.g., should the desktop
  ever garbage-collect old vendor imports)?

