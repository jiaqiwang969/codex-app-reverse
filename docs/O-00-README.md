# Origin Layer (O-*.md) — 源头：理解本质与衍生

## 核心洞察

**Codex Desktop 不是产品，codex-rs 才是。**

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│                    codex-rs (核心引擎)                           │
│                         │                                       │
│         ┌───────────────┼───────────────┐                       │
│         │               │               │                       │
│         ▼               ▼               ▼                       │
│    ┌─────────┐    ┌─────────┐    ┌─────────┐                   │
│    │   TUI   │    │  exec   │    │app-server│                   │
│    │ (终端)  │    │ (自动化) │    │ (服务)   │                   │
│    └─────────┘    └─────────┘    └─────────┘                   │
│                                       │                         │
│                                       ▼                         │
│                              ┌─────────────────┐               │
│                              │  Codex Desktop  │               │
│                              │   (Electron)    │               │
│                              └─────────────────┘               │
│                                       │                         │
│                                       ▼                         │
│                              ┌─────────────────┐               │
│                              │   Codex.dmg     │               │
│                              │   (我们分析的)   │               │
│                              └─────────────────┘               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 本质与衍生

| 层次 | 角色 | 本质/衍生 |
|------|------|-----------|
| **codex-rs/core** | Agent 引擎 | **本质** — 不变的核心 |
| **codex-rs/protocol** | 通信契约 | **本质** — 定义边界 |
| codex-rs/tui | 终端前端 | 衍生 — 一种呈现 |
| codex-rs/exec | 自动化前端 | 衍生 — 一种呈现 |
| codex-rs/app-server | 服务前端 | 衍生 — 一种呈现 |
| Codex Desktop | GUI 壳 | 衍生 — app-server 的消费者 |
| Codex.dmg | 分发包 | 衍生 — Desktop 的打包 |

## 设计哲学：SQ/EQ 模式

codex-rs 的核心设计哲学是 **Submission Queue / Event Queue (SQ/EQ)** 模式：

```
┌─────────────────────────────────────────────────────────────────┐
│                     SQ/EQ Architecture                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   任意 UI                    codex-core                         │
│  ┌─────────┐              ┌─────────────┐                      │
│  │   TUI   │              │             │                      │
│  │  exec   │ ──Op────────▶│   Session   │──────▶ Model API     │
│  │app-server│              │   + Task    │                      │
│  │ 未来... │ ◀──Event─────│   + Turn    │◀────── Response      │
│  └─────────┘              │             │                      │
│                           └─────────────┘                      │
│                                                                 │
│  Op (操作):                 EventMsg (事件):                    │
│  - UserTurn                - TurnStarted                       │
│  - Interrupt               - AgentMessage                      │
│  - ExecApproval            - ExecApprovalRequest               │
│  - ConfigureSession        - TurnComplete                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**关键洞察**：
- **Op** 是 UI → Core 的操作（用户意图）
- **EventMsg** 是 Core → UI 的事件（系统状态）
- 任何能发送 Op、接收 Event 的东西都可以成为 Codex 的前端
- **Desktop 只是 app-server 的一个消费者**

## 三层抽象：Session / Task / Turn

```
Session (会话)
├── 配置：model, instructions, personality
├── 状态：response_id (用于恢复)
└── Task (任务) — 一次用户请求
    ├── 由 Op::UserTurn 触发
    ├── 可被 Op::Interrupt 中断
    └── Turn (轮次) — 一次 Model 交互
        ├── 请求 Model
        ├── 执行工具调用
        ├── 等待审批（如需要）
        └── 输出作为下一 Turn 的输入
```

**为什么这样设计？**

1. **Session** 是持久的 — 可以跨进程恢复（通过 response_id）
2. **Task** 是原子的 — 一个用户请求，完整执行或中断
3. **Turn** 是可组合的 — 多个 Turn 组成一个 Task

## 可插拔组件

codex-rs 的设计允许以下组件被替换或扩展：

| 组件 | 接口 | 可替换性 |
|------|------|----------|
| **Tool Handlers** | `ToolHandler` trait | 高 — 可添加新工具 |
| **Model Providers** | `ModelProviderInfo` | 高 — 支持 OpenAI/Ollama/等 |
| **Sandbox** | `SandboxManager` | 中 — 平台特定实现 |
| **Auth** | `CodexAuth` enum | 中 — API Key 或 OAuth |
| **MCP Servers** | `McpConnectionManager` | 高 — 动态加载 |
| **Transport** | `HttpTransport` trait | 高 — 可替换传输层 |

## 为什么 Desktop 是"壳"

Desktop 的核心价值不在于它自己，而在于：

1. **提供 GUI** — 比 TUI 更友好的界面
2. **管理 app-server 生命周期** — spawn/restart/监控
3. **本地状态投影** — sqlite 缓存提升 UI 响应
4. **平台集成** — 系统托盘、通知、深度链接

但所有**智能**都在 codex-rs 中：
- Agent 循环
- 工具执行
- 沙箱隔离
- 审批流程

## 对我们分析的启示

理解了这个本质/衍生关系后：

1. **I-*.md (Intent Layer)** 应该主要分析 **codex-rs** 的设计意图
2. **M-*.md (DDD Mirror)** 描述的是 **Desktop 如何消费 codex-rs**
3. **NN-*.md (Reverse Engineering)** 是 **Desktop 的实现细节**

```
O-*.md  ─────▶  分析 codex-rs 的设计哲学（源头）
                     │
                     ▼
I-*.md  ─────▶  分析 codex-rs 的设计决策（为什么）
                     │
                     ▼
M-*.md  ─────▶  分析 Desktop 如何组织（如何）
                     │
                     ▼
NN-*.md ─────▶  记录 Desktop 的实现（是什么）
```

## O-*.md 文档索引

| ID | 主题 | 描述 |
|----|------|------|
| O-00 | README | 本文档 — 源头层方法论 |
| O-01 | Core Philosophy | codex-rs 的核心设计哲学 |
| O-02 | Protocol Contract | Op/Event 协议契约分析 |
| O-03 | Extensibility Model | 可扩展性模型分析 |
| O-04 | Multi-Frontend Strategy | 多前端策略分析 |

## 阅读顺序（更新）

```
第0层: O-*.md  — 理解源头（codex-rs 是什么）
    ↓
第6层: I-*.md  — 理解意图（为什么这样设计）
    ↓
第5层: M-*.md  — 理解组织（Desktop 如何消费）
    ↓
第4层: NN-*.md — 理解实现（Desktop 做了什么）
    ↓
第3-1层: 代码/包/DMG — 原始材料
```
