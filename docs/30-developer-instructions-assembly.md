# Developer Instructions Assembly (`developer-instructions` endpoint)

Codex Desktop injects a desktop-specific “developer instructions” block into every new thread.
This is done via the internal `vscode://codex/developer-instructions` endpoint, which merges:

1. renderer-provided `baseInstructions` (existing developer instructions)
2. a desktop app context block wrapped in `<app-context>...</app-context>`
3. user-configured Git preferences stored in the Electron global state

This is a key coupling point between the **Electron desktop shell** and the open-source
`codex app-server`: the final `developerInstructions` string is passed into `thread/start`
and therefore influences prompt construction and tool usage.

## Main Process: String Composition

### Core helper: `<app-context>` wrapper

Main process wraps an instruction blob with XML-like tags:
- `function aF(e) { return \`<app-context> ... </app-context>\` }`

Anchor:
- `codex_app_asar/.vite/build/main.js:288` (`function aF(e){return\`<app-context> ...\`}`)

### Base desktop instruction template: `oF`

`oF` is a long Markdown instruction string starting with:
- `# Codex desktop context`

It documents app-only behaviors such as:
- image rendering expectations (absolute filesystem paths in Markdown image tags)
- automation directives (`::automation-update{...}`), scheduling constraints, storage rules
- review findings directive (`::code-comment{...}`)
- archiving directive (`::archive{...}`)

Anchor:
- `codex_app_asar/.vite/build/main.js:288` (`const oF=\`# Codex desktop context ...\``)

### Git preferences injected from global state (`v8`)

Main reads three Git-related keys from global state and, if any are non-empty, emits a `### Git`
section:
- branch prefix
- commit instructions
- pull request instructions

Anchor:
- `codex_app_asar/.vite/build/main.js:361` (`function v8(e){... return i.length===0?"":\`### Git ...\`}`)

The key names and defaults are defined in the main bundle:
- keys: `git-branch-prefix`, `git-commit-instructions`, `git-pr-instructions`
- default branch prefix: `"codex/"`

Anchor:
- `codex_app_asar/.vite/build/main.js:31` (`const rt={GIT_BRANCH_PREFIX:"git-branch-prefix",...}; pG={... [rt.GIT_BRANCH_PREFIX]:"codex/", ...}`)

### Final merge function: `_8`

Main endpoint returns:

`developerInstructions = joinNonEmpty(baseInstructions, appContextWrapped(oF + gitSection))`

Concrete implementation:
- `function VD(...parts)` trims and joins non-empty parts with blank lines
- `function _8({baseInstructions, globalState})` computes:
  - `n = aF(VD(oF, v8(globalState)))`
  - `return VD(baseInstructions ?? "", n)`

Anchor:
- `codex_app_asar/.vite/build/main.js:359` (`function VD(...) { ... }`)
- `codex_app_asar/.vite/build/main.js:363` (`function _8({baseInstructions:e,globalState:t}){...}`)

## Endpoint Wiring (Renderer -> Main)

Main handler map exposes:
- `developer-instructions: async ({ baseInstructions }) => ({ instructions: _8({ baseInstructions, globalState }) })`

Anchor:
- `codex_app_asar/.vite/build/main.js:531` (`"developer-instructions": async ({baseInstructions}) => ({instructions:_8(...)})`)

Renderer uses it when building thread start params:
- it calls `fetchFromVSCode("developer-instructions", { params: { baseInstructions: existingDeveloperInstructions }})`
- replaces `developerInstructions` in the outgoing `thread/start` params with the returned value

Anchor:
- `codex_app_asar/webview/assets/index-C4i7VkvA.js:182` (`buildNewConversationParams(...){ ... fetchFromVSCode("developer-instructions", ...) ... }`)

## Coupling To Open-Source `codex app-server`

The `developerInstructions` string produced by the desktop app flows into open-source Rust code
via the `thread/start` request.

In `codex app-server`, `ThreadStartParams` includes `developer_instructions`, which is threaded
into config overrides:

Anchor:
- `codex/codex-rs/app-server/src/codex_message_processor.rs:1603` (`async fn thread_start(...){ ... developer_instructions ... build_thread_config_overrides(...) ... }`)

Practical effect:
- Desktop-owned UX/state (Git branch prefix, PR/commit guidance, directive grammar) becomes part
  of the model’s prompt context, while execution still happens through `codex app-server` tools
  and the desktop’s own local git/file helpers (VSCode bridge endpoints).

