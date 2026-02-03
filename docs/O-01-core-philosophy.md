# O-01: codex-rs 核心设计哲学

## 一句话总结

**codex-rs 是一个"可嵌入的 AI Agent 引擎"，而不是一个应用程序。**

## 哲学 1: 引擎与壳分离

```
┌─────────────────────────────────────────────────────────────────┐
│                    Engine vs Shell Separation                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  传统应用架构:                                                   │
│  ┌─────────────────────────────────────────┐                   │
│  │              Monolithic App              │                   │
│  │  UI + Business Logic + Data + Platform   │                   │
│  └─────────────────────────────────────────┘                   │
│                                                                 │
│  codex-rs 架构:                                                  │
│  ┌─────────────────────────────────────────┐                   │
│  │           codex-core (Engine)            │                   │
│  │  Agent Loop + Tools + Sandbox + Auth     │                   │
│  └─────────────────────────────────────────┘                   │
│                        ▲                                        │
│                   Op / Event                                    │
│                        │                                        │
│  ┌──────────┬──────────┼──────────┬──────────┐                 │
│  │   TUI    │   exec   │app-server│  未来... │  ← Shells       │
│  └──────────┴──────────┴──────────┴──────────┘                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**为什么这样设计？**

来自 `codex-rs/core/README.md`:
> Ultimately, we hope this to be a library crate that is generally useful
> for building other Rust/native applications that use Codex.

**设计意图**：codex-core 不是为某个特定 UI 设计的，而是为**所有可能的 UI** 设计的。

## 哲学 2: 协议优先 (Protocol-First)

```
┌─────────────────────────────────────────────────────────────────┐
│                    Protocol-First Design                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  codex-protocol crate:                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Op (操作)              EventMsg (事件)                   │   │
│  │  ├─ UserTurn            ├─ SessionConfigured             │   │
│  │  ├─ Interrupt           ├─ TurnStarted                   │   │
│  │  ├─ ExecApproval        ├─ TurnComplete                  │   │
│  │  ├─ ConfigureSession    ├─ AgentMessage                  │   │
│  │  └─ ...                 ├─ ExecApprovalRequest           │   │
│  │                         └─ ...                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  来自 protocol/README.md:                                       │
│  > This crate should have minimal dependencies.                 │
│  > Ideally, we should avoid "material business logic"           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**关键原则**：

1. **协议是契约** — Op/Event 定义了 Core 与 UI 的边界
2. **协议是稳定的** — `non_exhaustive` 允许添加，但不破坏兼容
3. **协议是最小的** — 只有类型定义，没有业务逻辑

**为什么协议优先？**

- 允许独立演进：Core 可以改实现，只要协议不变
- 允许多语言：协议可以被任何语言实现
- 允许远程：协议可以跨进程、跨网络传输

## 哲学 3: 传输无关 (Transport-Agnostic)

来自 `docs/protocol_v1.md`:
> Can operate over any transport that supports bi-directional streaming.
> - cross-thread channels
> - IPC channels
> - stdin/stdout
> - TCP
> - HTTP2
> - gRPC

```
┌─────────────────────────────────────────────────────────────────┐
│                    Transport Agnosticism                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  同一个 codex-core，不同的传输:                                   │
│                                                                 │
│  TUI:        [codex-core] ←channel→ [tui]     (同进程)          │
│  exec:       [codex-core] ←channel→ [exec]    (同进程)          │
│  app-server: [codex-core] ←stdio→ [Desktop]   (跨进程)          │
│  未来:       [codex-core] ←TCP→ [远程客户端]   (跨网络)          │
│                                                                 │
│  传输层只负责:                                                   │
│  1. 序列化/反序列化 Op/Event                                     │
│  2. 可靠传递                                                     │
│  3. 流控制                                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**设计意图**：让 codex-core 可以在任何环境中运行。

## 哲学 4: 状态机思维

```
┌─────────────────────────────────────────────────────────────────┐
│                    State Machine Thinking                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Session 状态机:                                                 │
│                                                                 │
│  [Unconfigured] ──ConfigureSession──▶ [Configured]             │
│        ▲                                    │                   │
│        │                              UserTurn                  │
│        │                                    ▼                   │
│        │                              [Running Task]            │
│        │                                    │                   │
│        │              ┌─────────────────────┼─────────────────┐ │
│        │              │                     │                 │ │
│        │         Interrupt            TurnComplete        Error │
│        │              │                     │                 │ │
│        │              ▼                     ▼                 ▼ │
│        └────────[Configured]◀──────────────┴─────────────────┘ │
│                                                                 │
│  Turn 状态机:                                                    │
│                                                                 │
│  [Started] ──▶ [Calling Model] ──▶ [Executing Tools]           │
│                      │                     │                    │
│                      │              [Waiting Approval]          │
│                      │                     │                    │
│                      └─────────▶ [Complete] ◀──────────────────┘│
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**为什么状态机？**

1. **可预测** — 每个状态只能转换到特定状态
2. **可恢复** — 状态可以被序列化和恢复（response_id）
3. **可测试** — 状态转换可以被单元测试

## 哲学 5: 审批是一等公民

```
┌─────────────────────────────────────────────────────────────────┐
│                    Approval as First-Class                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  传统 AI 助手:                                                   │
│  User ──▶ AI ──▶ Execute ──▶ Result                            │
│           (无审批，完全信任 AI)                                   │
│                                                                 │
│  codex-rs:                                                       │
│  User ──▶ AI ──▶ [Approval Gate] ──▶ Execute ──▶ Result        │
│                        │                                        │
│                        ▼                                        │
│                 ExecApprovalRequest                             │
│                        │                                        │
│                        ▼                                        │
│                   User Decision                                 │
│                   ├─ Allow                                      │
│                   ├─ Deny                                       │
│                   └─ AllowForSession                            │
│                                                                 │
│  审批策略 (ApprovalPolicy):                                      │
│  - OnRequest: 每次都问                                          │
│  - OnFailure: 失败时问                                          │
│  - UnlessTrusted: 除非在信任列表                                 │
│  - Never: 自动批准（危险）                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**设计意图**：

1. **人在回路 (Human-in-the-Loop)** — AI 不能独自做危险操作
2. **渐进信任** — 用户可以逐步放宽审批
3. **可审计** — 所有审批决策都有记录

## 哲学 6: 沙箱是默认的

```
┌─────────────────────────────────────────────────────────────────┐
│                    Sandbox by Default                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SandboxPolicy 枚举:                                             │
│                                                                 │
│  ReadOnly (默认)                                                 │
│  ├─ 只能读取文件系统                                             │
│  ├─ 不能写入任何文件                                             │
│  └─ 不能访问网络                                                 │
│                                                                 │
│  WorkspaceWrite                                                  │
│  ├─ 可以写入工作区                                               │
│  ├─ 不能写入工作区外                                             │
│  └─ .git 和 .codex 仍然只读                                     │
│                                                                 │
│  DangerFullAccess                                                │
│  ├─ 完全访问（危险！）                                           │
│  └─ 只在已有隔离环境中使用                                       │
│                                                                 │
│  来自 README.md:                                                 │
│  > Danger! Disable sandboxing entirely (only do this if you     │
│  > are already running in a container or other isolated env)    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**设计意图**：

1. **默认安全** — 不配置 = 最安全
2. **显式放宽** — 用户必须主动选择更危险的模式
3. **分层防御** — 沙箱 + 审批 + 网络策略

## 哲学 7: 可组合的工具系统

```
┌─────────────────────────────────────────────────────────────────┐
│                    Composable Tool System                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ToolHandler trait:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  trait ToolHandler {                                     │   │
│  │      fn is_mutating(&self) -> bool;  // 是否需要审批     │   │
│  │      async fn handle(...) -> ToolOutput;                 │   │
│  │  }                                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  内置工具:                                                       │
│  ├─ shell (执行命令)                                            │
│  ├─ apply_patch (应用补丁)                                      │
│  ├─ read_file (读取文件)                                        │
│  ├─ grep_files (搜索文件)                                       │
│  ├─ list_dir (列出目录)                                         │
│  └─ ...                                                         │
│                                                                 │
│  扩展工具:                                                       │
│  ├─ MCP 工具 (通过 McpConnectionManager)                        │
│  ├─ Skills (用户定义的工具)                                     │
│  └─ 自定义 ToolHandler 实现                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**设计意图**：

1. **核心工具内置** — 常用操作开箱即用
2. **扩展工具可插拔** — MCP/Skills 动态加载
3. **统一接口** — 所有工具通过 ToolHandler trait

## 总结：codex-rs 的设计哲学

| 哲学 | 核心思想 | 实现方式 | I 层文档 |
|------|----------|----------|----------|
| 引擎与壳分离 | Core 是库，不是应用 | codex-core crate | I-02, I-14 |
| 协议优先 | 契约定义边界 | codex-protocol crate | I-01, I-07 |
| 传输无关 | 任何双向流都可以 | Op/Event over channel/stdio/TCP | I-01, I-14 |
| 状态机思维 | 可预测、可恢复 | Session/Task/Turn 状态机 | I-07 |
| 审批一等公民 | 人在回路 | ExecApprovalRequest/ExecApproval | I-07 |
| 沙箱默认 | 默认安全 | SandboxPolicy::ReadOnly | I-03, I-04 |
| 可组合工具 | 内置 + 扩展 | ToolHandler trait | — |

## 哲学与 I 层的映射

```
┌─────────────────────────────────────────────────────────────────┐
│                    O 层哲学 → I 层决策 映射                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  引擎与壳分离                                                    │
│  ├── I-02: Desktop sqlite 投影 (壳的职责)                        │
│  ├── I-03: Renderer 隔离 (壳的安全边界)                          │
│  └── I-14: Host 抽象 (壳的传输适配)                              │
│                                                                 │
│  协议优先 + 传输无关                                             │
│  ├── I-01: JSONL over stdio (传输选择)                          │
│  ├── I-05: 配置分层 (配置协议)                                   │
│  └── I-14: Host 抽象 (协议不变，传输可变)                        │
│                                                                 │
│  审批一等公民 + 状态机思维                                        │
│  └── I-07: Server-initiated approvals (审批协议)                │
│                                                                 │
│  沙箱默认 + 防御深度                                             │
│  ├── I-03: Renderer 隔离 (壳层沙箱)                              │
│  └── I-04: 多层沙箱 (引擎层沙箱)                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 对 Desktop 的启示

理解了这些哲学后，Desktop 的角色就清晰了：

**Desktop 是 codex-rs 的一个"壳"**，它的职责是：

1. 提供 GUI（codex-rs 不关心 UI）
2. 管理 app-server 进程（codex-rs 不关心生命周期）
3. 本地状态缓存（codex-rs 不关心 UI 性能）
4. 平台集成（codex-rs 不关心操作系统）

**Desktop 不应该做的**：

1. 实现 Agent 逻辑（那是 codex-core 的事）
2. 实现工具执行（那是 ToolHandler 的事）
3. 实现沙箱（那是 SandboxManager 的事）
4. 实现审批逻辑（那是 Core 的事，Desktop 只是 UI）
