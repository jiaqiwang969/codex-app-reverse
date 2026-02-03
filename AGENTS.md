# Codex Desktop 复刻项目

## 项目目标

**通过逆向分析 + 开源代码，从零搭建出与 Codex.dmg 功能等价的桌面应用。**

这不是破解，而是学习顶级工程团队的设计智慧，并通过正向实现来验证我们的理解。

## 核心洞察

```
Codex.dmg 只是"壳"，codex-rs 才是"本质"。

codex-rs (开源)
├── codex-core ────── 本质：Agent 引擎
├── codex-protocol ── 本质：Op/Event 契约
└── app-server ────── 衍生：服务前端
        │
        └── Codex Desktop (Electron) ── 衍生：GUI 壳
                │
                └── Codex.dmg ────────── 衍生：分发包（我们要复刻的）
```

## 项目素材

### 1. 逆向分析素材（已完成）

| 目录/文件 | 来源 | 用途 |
|-----------|------|------|
| `Codex.dmg` | OpenAI 官方发布 | 原始分发包，用于对比验证 |
| `codex_app_asar/` | 从 Codex.app 提取 | Electron 应用源码（混淆后），**有疑问可直接查看** |
| `docs/NN-*.md` | 逆向分析产出 | 原始发现：文件路径、常量、协议（持续贡献中...） |
| `docs/M-*.md` | DDD 重构产出 | 领域模型：边界、契约、策略（持续贡献中...） |
| `docs/I-*.md` | 意图推导产出 | 设计意图：为什么这样设计 |
| `docs/O-*.md` | 哲学提炼产出 | 核心哲学：本质与衍生 |

### 2. 开源代码素材

| 目录 | 来源 | 用途 |
|------|------|------|
| `codex/` | https://github.com/openai/codex | 官方开源的 codex-rs 核心引擎 |

### 3. 源码层（可直接查阅）

当文档不够详细或有疑问时，可以直接查看源码：

| 目录 | 描述 | 用途 |
|------|------|------|
| `codex_app_asar/.vite/build/main.js` | Electron Main Process 源码（混淆） | 查看 IPC、spawn、窗口管理实现 |
| `codex_app_asar/.vite/build/preload.js` | Preload Bridge 源码（混淆） | 查看 contextBridge 暴露的 API |
| `codex_app_asar/.vite/build/worker.js` | Worker 线程源码（混淆） | 查看 git worker 实现 |
| `codex_app_asar/webview/assets/index-*.js` | Renderer UI 源码（混淆） | 查看 React UI 和 JSON-RPC 客户端 |
| `codex/codex-rs/` | 开源 Rust 核心引擎 | **权威参考**，清晰可读 |

**源码查阅技巧**：
```bash
# 在混淆代码中搜索关键字符串
grep -n "app-server" codex_app_asar/.vite/build/main.js
grep -n "contextBridge" codex_app_asar/.vite/build/preload.js

# 在开源代码中搜索
grep -rn "ExecApprovalRequest" codex/codex-rs/
```

### 4. 文档层次（盗梦空间七层模型）

```
┌─────────────────────────────────────────────────────────────────┐
│ 第0层: O-*.md — Origin Layer (源头)                              │
│        "codex-rs 是核心引擎，Desktop 只是壳"                      │
├─────────────────────────────────────────────────────────────────┤
│ 第6层: I-*.md — Intent Layer (为什么)                            │
│        "设计决策的动机和权衡"                                      │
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

## 正向搭建路线图

### Phase 1: 核心引擎集成

**目标**：让 codex-rs 的 app-server 能够运行

```bash
# 构建 codex CLI（包含 app-server 模式）
cd codex/codex-rs
cargo build --release

# 验证 app-server 可以启动
./target/release/codex app-server
```

**关键文件**：
- `codex/codex-rs/app-server/` — app-server 入口
- `codex/codex-rs/core/` — Agent 引擎核心
- `codex/codex-rs/protocol/` — Op/Event 协议定义

### Phase 2: Electron 壳搭建

**目标**：创建 Electron 应用框架，能够 spawn app-server

**参考文档**：
- `docs/M-04-main-process.md` — Main Process 职责
- `docs/M-05-preload-ipc.md` — Preload 桥接机制
- `docs/M-15-codex-cli-bridge.md` — CLI 桥接架构
- `docs/I-01-jsonl-over-stdio.md` — 为什么用 JSONL over stdio

**关键实现**：
```
electron-app/
├── src/
│   ├── main/           # Main Process
│   │   ├── index.ts    # 入口
│   │   ├── backend.ts  # spawn codex app-server
│   │   └── ipc.ts      # IPC 处理
│   ├── preload/        # Preload Bridge
│   │   └── index.ts    # contextBridge 暴露 API
│   └── renderer/       # Renderer UI
│       └── index.tsx   # React UI
├── package.json
└── electron-builder.yml
```

### Phase 3: 协议实现

**目标**：实现 Desktop ↔ app-server 的 JSONL 通信

**参考文档**：
- `docs/M-10-app-server-protocol.md` — 协议详情
- `docs/O-02-protocol-contract.md` — Op/Event 契约
- `docs/I-07-server-initiated-approvals.md` — 审批流程

**关键协议**：
```typescript
// 发送 Op 到 app-server
function sendOp(op: Op): void {
  const json = JSON.stringify(op);
  appServerProcess.stdin.write(json + '\n');
}

// 接收 Event 从 app-server
appServerProcess.stdout.on('line', (line) => {
  const event: EventMsg = JSON.parse(line);
  handleEvent(event);
});
```

### Phase 4: UI 实现

**目标**：实现聊天界面、审批对话框、设置页面

**参考文档**：
- `docs/M-06-webview-renderer.md` — Renderer 约束
- `docs/M-17-approvals-and-server-requests.md` — 审批 UI
- `docs/I-03-renderer-isolation.md` — 安全隔离

### Phase 5: 本地状态

**目标**：实现 sqlite 投影、配置管理

**参考文档**：
- `docs/M-08-storage-config.md` — 存储布局
- `docs/I-02-desktop-sqlite-projection.md` — 为什么需要 sqlite
- `docs/I-05-config-layering.md` — 配置分层

### Phase 6: 高级功能

**目标**：SSH 远程、MCP 集成、Skills 系统

**参考文档**：
- `docs/M-13-hosts-and-ssh.md` — SSH 远程模式
- `docs/I-14-host-abstraction.md` — Host 抽象
- `docs/M-24-recommended-skills.md` — Skills 系统

### Phase 7: 打包发布

**目标**：生成 Codex.dmg

```bash
# 使用 electron-builder 打包
npm run build
npm run pack:mac
```

## 关键设计决策（来自 I 层）

| 决策 | 选择 | 原因 | 参考 |
|------|------|------|------|
| 进程通信 | JSONL over stdio | SSH 透明性、生命周期绑定 | I-01 |
| 本地状态 | sqlite 投影 | UI 响应性、CQRS 模式 | I-02 |
| Renderer 安全 | contextIsolation | AI 输出不可信 | I-03 |
| 沙箱策略 | 多层防护 | 防御深度 | I-04 |
| 配置管理 | 分层优先级 | 企业就绪 | I-05 |
| 审批流程 | Server-Initiated | 人在回路 | I-07 |
| 远程执行 | Host 抽象 | 零配置 SSH | I-14 |

## 核心哲学（来自 O 层）

1. **引擎与壳分离** — codex-core 是库，Desktop 是消费者
2. **协议优先** — Op/Event 定义边界，传输可替换
3. **传输无关** — stdio/TCP/channel 都可以
4. **状态机思维** — Session/Task/Turn 可预测
5. **审批一等公民** — 人在回路，不信任 AI
6. **沙箱默认** — 默认安全，显式放宽
7. **可组合工具** — ToolHandler trait 统一接口

## 验证标准

复刻成功的标准：

1. **功能等价** — 能完成与原版相同的任务
2. **协议兼容** — 使用相同的 app-server 协议
3. **安全等价** — 相同的沙箱和审批机制
4. **可独立运行** — 不依赖原版任何组件

## 非目标

- ❌ 绕过认证或安全机制
- ❌ 复制原版的 UI 设计（版权）
- ❌ 使用原版的混淆代码
- ✅ 学习设计智慧
- ✅ 从开源代码正向构建
- ✅ 验证逆向分析的正确性

## 快速开始

```bash
# 1. 克隆项目
git clone <this-repo>
cd 186-codex-破解

# 2. 阅读文档（推荐顺序）
# O-00 → O-01 → I-00 → I-01 → M-00 → M-15

# 3. 构建 codex-rs
cd codex/codex-rs
cargo build --release

# 4. 验证 app-server
./target/release/codex app-server

# 5. 开始搭建 Electron 壳
# (待创建 electron-app/ 目录)
```

## 贡献指南

1. **阅读文档** — 先理解设计意图再动手
2. **遵循哲学** — 引擎与壳分离，协议优先
3. **安全第一** — 保持沙箱和审批机制
4. **测试验证** — 与原版行为对比

## 完整文档索引（114 个文档）

### 总览文档

| 文件 | 描述 |
|------|------|
| `docs/README.md` | 文档总索引，盗梦空间七层模型 |

---

### O 层：Origin Layer — 源头（4 个）

理解 codex-rs 的核心设计哲学，区分本质与衍生。

| 文件 | 描述 |
|------|------|
| `docs/O-00-README.md` | 源头层方法论：本质与衍生 |
| `docs/O-01-core-philosophy.md` | 7 个核心设计哲学 |
| `docs/O-02-protocol-contract.md` | Op/Event 协议契约分析 |
| `docs/O-03-extensibility-model.md` | 可扩展性模型分析 |

---

### I 层：Intent Layer — 设计意图（8 个）

理解"为什么"这样设计，学习设计智慧。

| 文件 | 描述 |
|------|------|
| `docs/I-00-README.md` | 意图推导方法论，M→I 转化关系 |
| `docs/I-01-jsonl-over-stdio.md` | 为什么选择 JSONL over stdio（SSH 透明性） |
| `docs/I-02-desktop-sqlite-projection.md` | 为什么 Desktop 维护自己的 sqlite（CQRS） |
| `docs/I-03-renderer-isolation.md` | 为什么采用严格的 Renderer 隔离（AI 输出不可信） |
| `docs/I-04-multi-layer-sandbox.md` | 为什么采用多层沙箱策略（防御深度） |
| `docs/I-05-config-layering.md` | 为什么采用分层配置优先级（企业就绪） |
| `docs/I-07-server-initiated-approvals.md` | 为什么采用 Server-Initiated 审批（人在回路） |
| `docs/I-14-host-abstraction.md` | 为什么采用 Host 抽象（零配置 SSH） |

---

### M 层：DDD Mirror — 领域模型（30+ 个，持续贡献中...）

以 DDD 视角重新组织逆向发现。

| 文件 | 描述 |
|------|------|
| `docs/M-README.md` | DDD Mirror 文档指南 |
| `docs/M-00-context-map.md` | 限界上下文地图 |
| `docs/M-00-ubiquitous-language.md` | 统一语言词汇表 |
| `docs/M-01-dmg.md` | DMG 分发包领域模型 |
| `docs/M-02-app-bundle.md` | App Bundle 领域模型 |
| `docs/M-03-asar-and-entrypoints.md` | ASAR 和入口点领域模型 |
| `docs/M-04-main-process.md` | Main Process 领域模型 |
| `docs/M-05-preload-ipc.md` | Preload IPC 领域模型 |
| `docs/M-06-webview-renderer.md` | Webview Renderer 领域模型 |
| `docs/M-07-cli-app-server.md` | CLI App-Server 领域模型 |
| `docs/M-08-storage-config.md` | 存储和配置领域模型 |
| `docs/M-09-updates-telemetry.md` | 更新和遥测领域模型 |
| `docs/M-10-app-server-protocol.md` | App-Server 协议领域模型 |
| `docs/M-11-native-components.md` | 原生组件领域模型 |
| `docs/M-12-terminal-subsystem.md` | 终端子系统领域模型 |
| `docs/M-13-hosts-and-ssh.md` | Hosts 和 SSH 领域模型 |
| `docs/M-14-electron-message-protocol.md` | Electron 消息协议领域模型 |
| `docs/M-15-codex-cli-bridge.md` | Codex CLI 桥接领域模型 |
| `docs/M-16-worker-subsystem.md` | Worker 子系统领域模型 |
| `docs/M-17-approvals-and-server-requests.md` | 审批和服务器请求领域模型 |
| `docs/M-18-app-server-connection-internals.md` | App-Server 连接内部领域模型 |
| `docs/M-19-git-worker-api.md` | Git Worker API 领域模型 |
| `docs/M-20-renderer-app-server-client.md` | Renderer App-Server 客户端领域模型 |
| `docs/M-21-codex-app-server-runtime-dispatch.md` | App-Server 运行时分发领域模型 |
| `docs/M-22-desktop-method-to-codex-source-map.md` | Desktop 方法到 Codex 源码映射 |
| `docs/M-23-shared-objects-and-feature-overrides.md` | 共享对象和功能覆盖领域模型 |
| `docs/M-24-recommended-skills-installation.md` | 推荐技能安装领域模型 |
| `docs/M-25-vscode-protocol-rpc-bridge.md` | VSCode 协议 RPC 桥接领域模型 |
| `docs/M-26-workspace-roots-and-cwd.md` | 工作区根目录和 CWD 领域模型 |
| `docs/M-27-apply-patch-and-diff-application.md` | 应用补丁和 Diff 领域模型 |
| `docs/M-28-worktree-snapshot-tarball-upload.md` | 工作树快照上传领域模型 |
| ... | *更多 M 层文档持续贡献中* |

---

### NN 层：Reverse Engineering — 原始逆向发现（70+ 个，持续贡献中...）

原始的逆向工程发现，按主题编号。

| 文件 | 描述 |
|------|------|
| `docs/01-dmg.md` | Disk image 布局 + 挂载元数据 |
| `docs/02-app-bundle.md` | Codex.app bundle 结构、签名、关键资源 |
| `docs/03-asar-and-entrypoints.md` | app.asar 内容和 JS 入口点 |
| `docs/04-main-process.md` | Electron main process 职责 + 关键常量 |
| `docs/05-preload-ipc.md` | Preload bridge + IPC 接口 |
| `docs/06-webview-renderer.md` | Renderer 资源 + CSP + 主要 UI bundle |
| `docs/07-cli-app-server.md` | 嵌入的 codex (codex-cli) 和 app-server 协议 |
| `docs/08-storage-config.md` | 磁盘状态 (CODEX_HOME, sqlite, automation TOML, logs) |
| `docs/09-updates-telemetry.md` | Sparkle feed, Sentry, Datadog, feature flags |
| `docs/10-app-server-protocol.md` | 生成的 JSON Schema 摘要 (methods + notifications) |
| ... | |
| `docs/20-renderer-app-server-client.md` | Renderer 端 JSON-RPC 客户端 |
| `docs/21-codex-app-server-runtime-dispatch.md` | 开源 codex app-server 运行时分发 |
| `docs/22-desktop-method-to-codex-source-map.md` | Desktop 方法到 Codex 源码映射 |
| ... | |
| `docs/30-developer-instructions-assembly.md` | Desktop app "developer instructions" 注入 |
| `docs/31-remark-directives-and-ui-actions.md` | Remark 指令解析 |
| `docs/32-codex-cli-executable-resolution.md` | Desktop 如何选择 codex 二进制文件 |
| `docs/33-host-configs-and-ssh-remote-mode.md` | Host 配置和 SSH 远程后端 |
| ... | |
| `docs/40-config-write-merge-and-versioning.md` | config/value/write + config/batchWrite |
| `docs/41-mcp-server-oauth-login-flow.md` | MCP server OAuth 登录流程 |
| `docs/42-mcp-server-status-list-and-snapshot.md` | MCP server 状态快照 |
| `docs/43-mcp-settings-partner-templates-and-custom-server-crud.md` | MCP 设置模板 |
| ... | |
| `docs/50-embedded-codex-cli-binary-macos.md` | 嵌入的 codex 二进制 macOS 表面 |
| `docs/51-electron-launcher-and-helper-apps-macos.md` | macOS launcher + helper apps |
| `docs/52-originator-and-first-party-gating.md` | CODEX_INTERNAL_ORIGINATOR_OVERRIDE |
| ... | |
| `docs/60-code-review-structured-output-and-diff-comments.md` | 代码审查结构化输出 |
| `docs/61-review-start-and-review-mode-items.md` | review/start 协议表面 |
| ... | |
| `docs/66-agent-modes-permissions-and-turn-start-overrides.md` | Agent modes 映射 |
| `docs/67-custom-mode-config-toml-dialog-and-open-config-hook.md` | 自定义模式对话框 |
| `docs/68-collaboration-modes-list-and-turn-start-wiring.md` | Collaboration modes |
| `docs/69-personality-selection-and-persistence.md` | Personality 设置 |
| `docs/70-turn-start-userinput-types-skill-and-mention.md` | turn/start userInput 类型 |
| ... | *更多 NN 层文档持续贡献中* |

> **提示**：完整列表请查看 `docs/README.md` 或直接 `ls docs/*.md`

---

### 文档统计

| 层次 | 数量 | 描述 |
|------|------|------|
| O 层 | 4 | 源头：设计哲学 |
| I 层 | 8 | 意图：设计决策 |
| M 层 | 30+ | DDD：领域模型（持续贡献中...） |
| NN 层 | 70+ | 逆向：原始发现（持续贡献中...） |
| 源码层 | — | `codex_app_asar/` + `codex/`（可直接查阅） |
| 总览 | 1 | README |
| **总计** | **114+** | |

---

### 按主题分类索引

#### 核心架构

| 主题 | O 层 | I 层 | M 层 | NN 层 |
|------|------|------|------|-------|
| 设计哲学 | O-01 | — | — | — |
| 协议契约 | O-02 | I-01, I-07 | M-10, M-15 | 07, 10, 15, 21 |
| 可扩展性 | O-03 | I-14 | M-13, M-24 | 13, 24, 33 |

#### 进程架构

| 主题 | I 层 | M 层 | NN 层 |
|------|------|------|-------|
| Main Process | — | M-04 | 04, 51 |
| Preload/IPC | I-03 | M-05 | 05, 14 |
| Renderer | I-03 | M-06 | 06, 20 |
| Worker | — | M-16, M-19 | 16, 19 |

#### 后端通信

| 主题 | I 层 | M 层 | NN 层 |
|------|------|------|-------|
| App-Server 协议 | I-01 | M-07, M-10 | 07, 10, 21 |
| CLI 桥接 | I-01 | M-15 | 15, 32 |
| 连接内部 | — | M-18 | 18 |

#### 安全机制

| 主题 | I 层 | M 层 | NN 层 |
|------|------|------|-------|
| Renderer 隔离 | I-03 | M-05, M-06 | 05, 06 |
| 多层沙箱 | I-04 | — | — |
| 审批流程 | I-07 | M-17 | 17, 57, 59 |

#### 存储和配置

| 主题 | I 层 | M 层 | NN 层 |
|------|------|------|-------|
| CODEX_HOME | I-02 | M-08 | 08, 35 |
| 配置分层 | I-05 | M-08 | 37, 40 |
| SQLite 投影 | I-02 | M-08 | 08, 36 |

#### 远程执行

| 主题 | I 层 | M 层 | NN 层 |
|------|------|------|-------|
| Host 抽象 | I-14 | M-13 | 13, 33, 34 |
| SSH 模式 | I-14 | M-13 | 13, 33 |

#### MCP 和 Skills

| 主题 | M 层 | NN 层 |
|------|------|-------|
| MCP 服务器 | — | 41, 42, 43, 44 |
| Skills 系统 | M-24 | 24, 46 |

#### 认证

| 主题 | M 层 | NN 层 |
|------|------|-------|
| 登录流程 | — | 38, 39, 56 |
| Token 缓存 | — | 38, 56 |

#### UI 功能

| 主题 | NN 层 |
|------|-------|
| 终端子系统 | 12 |
| 文件操作 | 27, 28, 29 |
| 深度链接 | 54, 55 |
| Agent 模式 | 66, 67, 68, 69 |
