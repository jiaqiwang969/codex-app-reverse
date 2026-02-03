# `$CODEX_HOME/AGENTS.md` ("Custom Instructions")

Codex Desktop includes a "Custom instructions" editor (Settings -> Personalization). This UI
does **not** edit a repo-local `AGENTS.md`. Instead it reads/writes a *global* instructions file:

- `$CODEX_HOME/AGENTS.md` (per host; local vs SSH hosts have different `CODEX_HOME`)

This is a key coupling point to the open-source `codex` codebase: `codex` loads this file into
`Config.user_instructions`, and later merges it with repo-level project docs (`AGENTS.md` in the
git root -> cwd chain) plus the dynamic Skills section to form the `<user_instructions>...</user_instructions>`
message.

See also:
- `docs/08-storage-config.md` (how `CODEX_HOME` is derived/stored)
- `docs/30-developer-instructions-assembly.md` (separate `developerInstructions` injection)

## VSCode RPC Endpoints

These run over the `vscode://codex/*` bridge (renderer -> main):

- `vscode://codex/codex-agents-md` (read)
- `vscode://codex/codex-agents-md-save` (write)

Anchor (main handler map):
- `codex_app_asar/.vite/build/main.js:531` (`"codex-agents-md": ...`, `"codex-agents-md-save": ...`)

### Shapes (Observed)

`codex-agents-md` response:
- `{ path: string, contents: string }`

`codex-agents-md-save` request params:
- `{ contents: string }`

`codex-agents-md-save` response:
- `{ path: string }`

## Main Process: Path Resolution + Read/Write

Main process resolves the on-disk location as:

`join(codexHome, "AGENTS.md")`

and ensures the file exists (creates parent dir + writes empty file on first run).

Implementation:
- `codex_app_asar/.vite/build/main.js:37` (`async function UU(...) { ... join(codexHome,"AGENTS.md") ... }`)
- `codex_app_asar/.vite/build/main.js:37` (`async function gH(...) { ... readFile ... }`)
- `codex_app_asar/.vite/build/main.js:37` (`async function vH(...) { ... writeFile ... }`)

Host behavior:
- local host: uses local `CODEX_HOME` resolution (`zn(...)`)
- SSH host: uses remote `CODEX_HOME` resolution (`Pa(hostConfig)`) and POSIX paths (`at(hostConfig)`)

## Renderer: Personalization Settings UI

Renderer uses React Query wrappers around the VSCode bridge:
- `useFetchFromVSCode("codex-agents-md")` to load current contents
- `useMutationFromVSCode("codex-agents-md-save")` to persist edits

Anchor:
- `codex_app_asar/webview/assets/personalization-settings-DfosLEEu.js:1`

## Coupling To Open-Source `codex`

### 1) `codex` reads instructions from `$CODEX_HOME/AGENTS*.md`

`Config::load_instructions(...)` looks for, in order:
- `AGENTS.override.md`
- `AGENTS.md`

and returns the **trimmed** contents if non-empty.

Anchor:
- `codex/codex-rs/core/src/config/mod.rs:1676` (`fn load_instructions(...)`)

### 2) Those instructions become `Config.user_instructions`

During config load, `user_instructions` is set from `load_instructions(Some(&codex_home))`.

Anchor:
- `codex/codex-rs/core/src/config/mod.rs:1288` (`let user_instructions = Self::load_instructions(...)`)

### 3) `user_instructions` is merged into the `<user_instructions>` message

`get_user_instructions(...)` concatenates:
1. `config.user_instructions` (from `$CODEX_HOME/AGENTS*.md`)
2. repo-level project docs (git root -> cwd `AGENTS.md` chain)
3. Skills section (dynamic, discovered at startup)
4. optional hierarchical AGENTS guidance (feature-flagged)

Anchor:
- `codex/codex-rs/core/src/project_doc.rs:39` (`get_user_instructions(...)`)

And the resolved `user_instructions` is used when spawning a Codex session:
- `codex/codex-rs/core/src/codex.rs:305` (`let user_instructions = get_user_instructions(...).await;`)

Practical result:
- Editing `$CODEX_HOME/AGENTS.md` from the Desktop UI changes the default user-instructions
  applied by `codex` across **all** workspaces on that host.
- This does not require the renderer to pass additional `thread/start` fields; the backend reads
  the file as part of config loading.

## Notes / Edge Cases

- Empty file is treated as "no instructions" (trimmed empties return `None`).
- `AGENTS.override.md` takes precedence over `AGENTS.md`, but the desktop UI writes `AGENTS.md`.
- Repo-local `AGENTS.md` (project docs) remain separate and are discovered only within git root.
