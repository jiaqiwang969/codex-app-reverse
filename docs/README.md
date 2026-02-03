# Codex.dmg Architecture Notes (Clean-Room)

This folder documents a *static* ("layer-by-layer") decomposition of `Codex.dmg` as found in this
workspace. The goal is to understand the packaging layout and runtime architecture (processes,
entrypoints, IPC, storage, update/telemetry surfaces), and to keep a running set of file/line
references that make the analysis reproducible.

**核心动机**：通过逆向工程一个成熟的 AI Agent 桌面应用，学习顶级工程团队的设计智慧，
这本质上是一种 **逆向设计评审 (Reverse Design Review)**。

Non-goals:
- Circumventing licensing/authentication, code-signing, integrity checks, or security controls.
- Shipping patched binaries. (This repo is for documentation/understanding.)

## 盗梦空间七层模型 (Inception Layer Model)

```
┌─────────────────────────────────────────────────────────────────┐
│ 第0层: O-*.md — Origin Layer (源头)                              │
│        "codex-rs 是核心引擎，Desktop 只是壳"                      │
│        Limbo — 理解什么是本质，什么是衍生                         │
├─────────────────────────────────────────────────────────────────┤
│ 第6层: I-*.md — Intent Layer (为什么)                            │
│        "设计决策的动机和权衡"                                      │
│        Inception — 理解最深层的设计意图                           │
├─────────────────────────────────────────────────────────────────┤
│ 第5层: M-*.md — DDD Mirror (如何组织)                            │
│        "领域模型、边界、契约"                                      │
├─────────────────────────────────────────────────────────────────┤
│ 第4层: NN-*.md — Reverse Engineering (是什么)                    │
│        "原始发现、文件路径、常量值"                                 │
├─────────────────────────────────────────────────────────────────┤
│ 第3层: codex_app_asar/ — 代码层                                  │
│        "混淆的 Electron JS 源码"                                  │
├─────────────────────────────────────────────────────────────────┤
│ 第2层: Codex.app — 应用包层                                      │
│        "macOS 应用包结构"                                         │
├─────────────────────────────────────────────────────────────────┤
│ 第1层: Codex.dmg — 分发层                                        │
│        "用户看到的表面"                                           │
└─────────────────────────────────────────────────────────────────┘
```

### 核心洞察：本质与衍生

```
codex-rs (开源核心引擎)
    │
    ├── codex-core ────────── 本质：Agent 循环、工具、沙箱
    ├── codex-protocol ────── 本质：Op/Event 契约
    │
    ├── tui ───────────────── 衍生：终端前端
    ├── exec ──────────────── 衍生：自动化前端
    └── app-server ────────── 衍生：服务前端
            │
            └── Codex Desktop (Electron) ── 衍生：GUI 壳
                    │
                    └── Codex.dmg ────────── 衍生：分发包
```

**我们分析的 Codex.dmg 是最外层的"壳"，真正的智慧在 codex-rs 中。**

## Where The Data Comes From
- Disk image: `Codex.dmg` (mounted read-only)
- Extracted Electron asar: `codex_app_asar/` (from `Codex.app/Contents/Resources/app.asar`)
- Generated app-server schema: `docs/_generated/app-server-schema/`
- Open-source `codex` sources (for clean-room mapping): `codex/`

## Architecture Sketch
```mermaid
flowchart LR
  subgraph DMG["Codex.dmg"]
    APP["Codex.app"]
  end

  subgraph Electron["Electron Desktop App"]
    MAIN["Main process<br/>.vite/build/main.js"]
    PRELOAD["Preload<br/>.vite/build/preload.js"]
    UI["Renderer UI<br/>webview/assets/index-*.js"]
    WORKER["Node worker<br/>.vite/build/worker.js"]
    MAIN --> WORKER
    MAIN --> PRELOAD --> UI
    UI --> PRELOAD --> MAIN
  end

  subgraph Backend["Local/Remote Backend"]
    AS["codex app-server<br/>JSONL over stdio"]
  end

  APP --> MAIN
  MAIN -->|"spawn stdio"| AS
  MAIN -->|"spawn over ssh"| AS
  AS -->|"https"| OPENAI[("chatgpt.com/api")]
  UI -->|"https"| AB[("ab.chatgpt.com")]
```

## Reading Order

### 第0层: Origin Layer (O-*.md) — 理解源头

理解 codex-rs 的核心设计哲学，区分本质与衍生：

- `docs/O-00-README.md` - 源头层方法论：本质与衍生
- `docs/O-01-core-philosophy.md` - codex-rs 核心设计哲学
- `docs/O-02-protocol-contract.md` - Op/Event 协议契约分析
- `docs/O-03-extensibility-model.md` - 可扩展性模型分析

### 第6层: Intent Layer (I-*.md) — 设计意图推导

理解"为什么"这样设计，学习设计智慧：

- `docs/I-00-README.md` - 意图推导方法论
- `docs/I-01-jsonl-over-stdio.md` - 为什么选择 JSONL over stdio
- `docs/I-02-desktop-sqlite-projection.md` - 为什么 Desktop 维护自己的 sqlite
- `docs/I-03-renderer-isolation.md` - 为什么采用严格的 Renderer 隔离
- `docs/I-04-multi-layer-sandbox.md` - 为什么采用多层沙箱策略
- `docs/I-05-config-layering.md` - 为什么采用分层配置优先级
- `docs/I-07-server-initiated-approvals.md` - 为什么采用 Server-Initiated 审批
- `docs/I-14-host-abstraction.md` - 为什么采用 Host 抽象 (Local vs SSH)

### 第5层: DDD Mirror (M-*.md) — 领域驱动设计视角

以 DDD 视角重新组织逆向发现：

- `docs/M-README.md` - DDD Mirror 文档指南
- `docs/M-00-context-map.md` - 限界上下文地图
- `docs/M-00-ubiquitous-language.md` - 统一语言词汇表
- `docs/M-04-main-process.md` - Main Process 领域模型
- `docs/M-05-preload-ipc.md` - Preload IPC 领域模型
- ... (更多 M-*.md 文档)

### 第4层: Reverse Engineering (NN-*.md) — 原始逆向发现

原始的逆向工程发现，按主题编号：

1. `docs/01-dmg.md` - Disk image layout + mount metadata
2. `docs/02-app-bundle.md` - `Codex.app` bundle structure, signing, key resources
3. `docs/03-asar-and-entrypoints.md` - `app.asar` contents and JS entrypoints
4. `docs/04-main-process.md` - Electron main process responsibilities + key constants
5. `docs/05-preload-ipc.md` - Preload bridge + IPC surfaces
6. `docs/06-webview-renderer.md` - Renderer assets + CSP + major UI bundle
7. `docs/07-cli-app-server.md` - Embedded `codex` (codex-cli) and the `app-server` protocol
8. `docs/08-storage-config.md` - On-disk state (`CODEX_HOME`, sqlite, automation TOML, logs)
9. `docs/09-updates-telemetry.md` - Sparkle feed, Sentry, Datadog, feature flags
10. `docs/10-app-server-protocol.md` - Generated JSON Schema summary (methods + notifications)
11. `docs/11-native-components.md` - Bundled frameworks + native Node addons
12. `docs/12-terminal-subsystem.md` - Integrated terminal (node-pty) message surface
13. `docs/13-hosts-and-ssh.md` - Local vs SSH hosts; remote `codex app-server` over SSH stdio
14. `docs/14-electron-message-protocol.md` - Desktop-internal IPC message types (renderer <-> main)
15. `docs/15-codex-cli-bridge.md` - How the desktop app spawns and speaks to `codex app-server`
16. `docs/16-worker-subsystem.md` - Worker threads (e.g., `git`) and worker message protocol
17. `docs/17-approvals-and-server-requests.md` - Approval flows and server-initiated JSON-RPC requests
18. `docs/18-app-server-connection-internals.md` - Deeper look at the main-process app-server connection
19. `docs/19-git-worker-api.md` - Concrete `git` worker request methods and emitted events
20. `docs/20-renderer-app-server-client.md` - Renderer-side JSON-RPC client (method coverage + request handling)
21. `docs/21-codex-app-server-runtime-dispatch.md` - Open-source `codex app-server` JSONL runtime + request dispatch mapping
22. `docs/22-desktop-method-to-codex-source-map.md` - Renderer-referenced JSON-RPC `method` strings mapped to open-source `codex` handlers
23. `docs/23-shared-objects-and-feature-overrides.md` - Desktop shared-object KV store + `features.*` injection into `thread/start`
24. `docs/24-recommended-skills-installation.md` - Recommended skills repo + install/remove flows into `.codex/skills` / `$CODEX_HOME/skills`
25. `docs/25-vscode-protocol-rpc-bridge.md` - `vscode://codex/*` internal RPC over the `fetch*` message bridge
26. `docs/26-workspace-roots-and-cwd.md` - Workspace roots storage + RPC + cache invalidation; how it influences `cwd`/config layers in `codex`
27. `docs/27-apply-patch-and-diff-application.md` - `vscode://codex/apply-patch` patch application (stage/unstage/revert) via `git apply`
28. `docs/28-worktree-snapshot-tarball-upload.md` - `prepare-worktree-snapshot` + `upload-worktree-snapshot` (tarball creation + upload)
29. `docs/29-file-io-and-open-file-endpoints.md` - `read-file*`, `read-git-file-binary`, `open-file`, `find-files` (UI filesystem helpers)
30. `docs/30-developer-instructions-assembly.md` - Desktop app “developer instructions” injection (`developer-instructions` endpoint) and coupling to `thread/start`
31. `docs/31-remark-directives-and-ui-actions.md` - Remark directives (`::inbox-item`, `::archive-thread`, `::code-comment`, `::automation-update`) parsed by renderer to drive UI actions
32. `docs/32-codex-cli-executable-resolution.md` - How the desktop picks the `codex` binary (bundled vs `CODEX_CLI_PATH`/`CUSTOM_CLI_PATH`/host override) and spawns `codex app-server`
33. `docs/33-host-configs-and-ssh-remote-mode.md` - Host configs and SSH remote backend (`ssh ... bash -lc \"codex app-server\"`) as an abstraction over `codex-cli`
34. `docs/34-multi-host-contexts-and-windows.md` - Multi-host window/context routing (one app-server connection per host)
35. `docs/35-codex-home-agents-md-and-custom-instructions.md` - `$CODEX_HOME/AGENTS.md` (“Custom instructions”) UI + coupling to open-source `codex` user-instructions pipeline
36. `docs/36-automations-storage-and-scheduler.md` - Automations persistence (sqlite + `$CODEX_HOME/automations/*/automation.toml`) and the scheduler tick/run pipeline
37. `docs/37-config-read-and-requirements-bridge.md` - `config/read` + `configRequirements/read`: desktop uses `codex app-server` to resolve effective config layers and enforced policy constraints
38. `docs/38-auth-status-token-cache-and-account-info.md` - `getAuthStatus` token caching and `vscode://codex/account-info` JWT claim extraction; ties to `CODEX_HOME/auth.json`
39. `docs/39-login-v2-account-login-start-cancel-and-completed.md` - v2 login flow (`account/login/start`, `account/login/cancel`, `account/login/completed`) and its mapping to open-source `codex` login server + auth persistence
40. `docs/40-config-write-merge-and-versioning.md` - `config/value/write` + `config/batchWrite`: how the desktop persists user config.toml via `codex app-server` (merge/versioning/override semantics)
41. `docs/41-mcp-server-oauth-login-flow.md` - MCP server OAuth login (`mcpServer/oauth/login`) browser flow and completion notification (`mcpServer/oauthLogin/completed`)
42. `docs/42-mcp-server-status-list-and-snapshot.md` - MCP server status snapshot (`mcpServerStatus/list`) and how the backend enumerates tools/resources/auth status (including the synthetic `codex_apps` server)
43. `docs/43-mcp-settings-partner-templates-and-custom-server-crud.md` - MCP settings UI templates (Linear/Notion/Figma/Playwright) and custom server CRUD via writes to `mcp_servers.*`
44. `docs/44-mcp-server-refresh-api-config-mcpserver-reload.md` - MCP server refresh API (`config/mcpServer/reload`) and how it queues per-thread refresh to rebuild `McpConnectionManager` on the next turn
45. `docs/45-fuzzy-file-search-api-and-cancellation.md` - Fuzzy file search (`fuzzyFileSearch`) request/response, cancellation-token semantics, and mapping to `codex_file_search`
46. `docs/46-skills-list-and-config-write.md` - Skills discovery (`skills/list`) and enable/disable persistence (`skills/config/write`) mapped to `SkillsManager` + config edits
47. `docs/47-apps-list-connectors-and-codex-apps-mcp.md` - `app/list` connectors enumeration (ChatGPT directory + MCP-derived accessibility) and its dependency on desktop-managed auth (`CODEX_HOME/auth.json`)
48. `docs/48-codex-cli-desktop-installer.md` - Bidirectional coupling: Desktop embeds `codex` CLI; open-source CLI sources include a macOS `codex app` DMG installer flow (may be newer than the embedded binary)
49. `docs/49-artifact-version-matrix.md` - Version/hash matrix to align DMG/App/asar/CLI artifacts and map embedded `codex-cli` to the open-source tag
50. `docs/50-embedded-codex-cli-binary-macos.md` - Binary-level macOS surface of the embedded `codex` (dynamic links, entitlements, imported Keychain/proxy/clipboard symbols) mapped back to `codex/` sources
51. `docs/51-electron-launcher-and-helper-apps-macos.md` - macOS launcher (`Contents/MacOS/Codex`) + helper apps (`Codex Helper*.app`) binary surface (signing/entitlements/dylib links) and how they host the JS entrypoints + spawn `codex app-server`
52. `docs/52-originator-and-first-party-gating.md` - Desktop injects `CODEX_INTERNAL_ORIGINATOR_OVERRIDE`; CLI uses it for User-Agent/headers and to gate “first-party-only” behaviors (e.g., skill MCP dependency install)
53. `docs/53-initialize-handshake-user-agent.md` - `initialize` request wires client identity -> originator and `userAgent` string; includes open-source handler anchors and a reproducible example response
54. `docs/54-app-protocol-file-serving.md` - `app://` custom protocol: packaged renderer file serving with traversal protection + `/@fs` image-only bridge; provides stable origin for CSP
55. `docs/55-codex-deep-links.md` - `codex://` deep links: Info.plist registration + main-process parsing/queueing + route navigation; renderer can copy thread deep links
56. `docs/56-chatgpt-external-auth-tokens.md` - `chatgptAuthTokens` external-token auth mode and `account/chatgptAuthTokens/refresh` server request; open-source behavior vs desktop renderer ignoring the refresh request
57. `docs/57-command-exec-approvals-and-execpolicy.md` - `item/commandExecution/requestApproval` UI + decision mapping and how execpolicy amendments flow from `codex` -> desktop -> `codex`
58. `docs/58-dynamic-tool-call-server-request.md` - `item/tool/call` (dynamic tool call) server request shape + open-source flow; desktop renderer ignores the request in this DMG build
59. `docs/59-file-change-approvals-and-patch-item-lifecycle.md` - `item/fileChange/requestApproval` and `fileChange` item lifecycle: how diffs/approvals map from `codex` -> desktop UI -> `codex` patch apply completion
60. `docs/60-code-review-structured-output-and-diff-comments.md` - Code review findings parsing: structured JSON output + merge into `diff_comments_from_model` (and coupling to `turn/start` / `outputSchema`)
61. `docs/61-review-start-and-review-mode-items.md` - `review/start` protocol surface + open-source implementation, and confirmation that this renderer bundle doesn’t reference review mode items
62. `docs/62-command-execution-output-delta-buffering-and-truncation.md` - `item/commandExecution/outputDelta` buffering + truncation marker; plus gaps for `fileChange/outputDelta` and `terminalInteraction`
63. `docs/63-desktop-logs-file-logger-and-export.md` - Desktop file logger: OS log root, rotation/retention, and `export-logs` UI flow
64. `docs/64-fatal-error-and-cli-restart-loop.md` - End-to-end fatal error -> UI error page -> `codex app-server` restart wiring
65. `docs/65-vscode-editor-actions-not-implemented-in-electron.md` - VSCode/editor actions present in the UI but explicitly unimplemented in this Electron build
66. `docs/66-agent-modes-permissions-and-turn-start-overrides.md` - How agent modes map to `approvalPolicy`/`sandboxPolicy` and flow into `thread/start` + `turn/start`
67. `docs/67-custom-mode-config-toml-dialog-and-open-config-hook.md` - Custom mode dialog, config docs link, and the `open-config-toml` hook (unimplemented in Electron)
68. `docs/68-collaboration-modes-list-and-turn-start-wiring.md` - Collaboration modes (`plan`/`code`) list call and how `collaborationMode` affects `turn/start`
69. `docs/69-personality-selection-and-persistence.md` - Personality setting plumbing: persisted atom + config write + propagation to `thread/start`/`turn/start`
70. `docs/70-turn-start-userinput-types-skill-and-mention.md` - v2 `turn/start` input model (`UserInput` variants including `skill` and `mention`)
