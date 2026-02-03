# `CODEX_INTERNAL_ORIGINATOR_OVERRIDE` (Desktop -> CLI) and First-Party Gating

Codex Desktop (Electron app inside `Codex.dmg`) sets an environment variable when spawning the
embedded `codex` CLI:
- `CODEX_INTERNAL_ORIGINATOR_OVERRIDE="Codex Desktop"`

This note documents:
1) where the desktop sets it,
2) how the Rust `codex` implementation consumes it (User-Agent + headers), and
3) how it gates certain behaviors to “first-party” clients.

Non-goals: licensing/auth bypass; this is purely runtime wiring and policy observation.

## Desktop sets the originator env var

When the Electron main process spawns `codex app-server`, it sets:
- `CODEX_INTERNAL_ORIGINATOR_OVERRIDE = "Codex Desktop"`

Anchor:
- `codex_app_asar/.vite/build/main.js:527` (spawn env; see also `docs/15-codex-cli-bridge.md`)

## CLI consumes originator to build headers + User-Agent

Open-source implementation (in this workspace) defines:
- `CODEX_INTERNAL_ORIGINATOR_OVERRIDE_ENV_VAR = "CODEX_INTERNAL_ORIGINATOR_OVERRIDE"`
  - `codex/codex-rs/core/src/default_client.rs:28`

Behavior:
- If the env var is set, it overrides the default originator (`codex_cli_rs`) and is converted into
  an HTTP header value.
  - `codex/codex-rs/core/src/default_client.rs:47`
- The originator becomes part of the client User-Agent string returned from `get_codex_user_agent()`
  (and also returned in the `initialize` response’s `userAgent` field).
  - `codex/codex-rs/core/src/default_client.rs:122`

## “First-party” originator policy (gates features)

The open-source code defines a predicate:
- first-party originators include:
  - `codex_cli_rs` (default)
  - `codex_vscode`
  - any originator starting with `"Codex "` (note the trailing space)
  - `codex/codex-rs/core/src/default_client.rs:111`

Implication:
- The desktop originator value `"Codex Desktop"` is treated as **first-party**.

One concrete gating example:
- MCP dependency install prompting is **only enabled for first-party clients**:
  - `codex/codex-rs/core/src/mcp/skill_dependencies.rs:142`

This means some “desktop-only” behaviors are not purely a UI choice; they are enforced in the
backend based on the originator value injected by the desktop.

## Reproduction commands

```bash
# Desktop side: confirm the env var string exists in the main bundle
rg -n 'CODEX_INTERNAL_ORIGINATOR_OVERRIDE' codex_app_asar/.vite/build/main.js

# CLI side: originator + first-party predicate
rg -n 'CODEX_INTERNAL_ORIGINATOR_OVERRIDE' codex/codex-rs/core/src/default_client.rs
rg -n 'is_first_party_originator' codex/codex-rs/core/src/default_client.rs

# Example gating site (skill MCP dependency install)
rg -n 'maybe_prompt_and_install_mcp_dependencies' codex/codex-rs/core/src/mcp/skill_dependencies.rs
```

