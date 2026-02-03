# O-02: Op/Event 协议契约分析

## 核心洞察

**Op/Event 是 codex-rs 的"API"，理解它就理解了整个系统的能力边界。**

## 协议的本质

```
┌─────────────────────────────────────────────────────────────────┐
│                    Protocol as Contract                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  UI (任意实现)                    codex-core                     │
│  ┌─────────────┐              ┌─────────────────┐              │
│  │             │              │                 │              │
│  │  发送意图   │ ────Op────▶  │  处理意图       │              │
│  │             │              │                 │              │
│  │  响应事件   │ ◀──Event───  │  发出事件       │              │
│  │             │              │                 │              │
│  └─────────────┘              └─────────────────┘              │
│                                                                 │
│  Op = 用户想做什么 (Intent)                                      │
│  Event = 系统发生了什么 (Fact)                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Op 完整分类

基于 `codex-rs/docs/protocol_v1.md` 和源码分析：

### 会话管理类

| Op | 描述 | 触发时机 |
|----|------|----------|
| `ConfigureSession` | 初始化/重配置会话 | 启动时、切换模型时 |
| `OverrideTurnContext` | 覆盖当前 Turn 上下文 | 临时改变配置 |

### 用户输入类

| Op | 描述 | 触发时机 |
|----|------|----------|
| `UserTurn` | 用户输入（文本/图片/技能） | 用户发送消息 |
| `UserInput` | 旧版用户输入（兼容） | 遗留 |
| `UserInputAnswer` | 回答工具的问题 | 工具请求用户输入时 |

### 控制流类

| Op | 描述 | 触发时机 |
|----|------|----------|
| `Interrupt` | 中断当前任务 | 用户按 Ctrl+C |
| `ExecApproval` | 审批命令执行 | 收到审批请求后 |
| `ApplyPatchApproval` | 审批补丁应用 | 收到补丁审批请求后 |

### 查询类

| Op | 描述 | 触发时机 |
|----|------|----------|
| `ListSkills` | 列出可用技能 | UI 需要显示技能列表 |
| `GetConversationSummary` | 获取对话摘要 | UI 需要显示摘要 |

## Event 完整分类

### 会话生命周期

```
SessionConfigured ──▶ TurnStarted ──▶ ... ──▶ TurnComplete
                                         └──▶ TaskInterrupted
                                         └──▶ Error
```

| Event | 描述 | 包含信息 |
|-------|------|----------|
| `SessionConfigured` | 会话已配置 | 配置详情 |
| `TurnStarted` | Turn 开始 | model_context_window, collaboration_mode |
| `TurnComplete` | Turn 完成 | response_id (用于恢复) |
| `TaskInterrupted` | 任务被中断 | 中断原因 |
| `Error` | 错误发生 | 错误详情 |
| `Warning` | 警告 | 警告信息 |

### Agent 输出

```
AgentMessage (完整消息)
AgentMessageDelta (流式增量)
AgentReasoning (推理过程)
PlanDelta (计划增量)
```

| Event | 描述 | 用途 |
|-------|------|------|
| `AgentMessage` | 完整的 Agent 消息 | 最终显示 |
| `AgentMessageDelta` | 流式文本增量 | 实时显示 |
| `AgentMessageContentDelta` | 内容增量 | 细粒度流式 |
| `AgentReasoning` | 推理过程 | 显示思考过程 |
| `PlanDelta` | 计划增量 | plan mode 下的计划 |

### 工具执行

```
ExecCommandBegin ──▶ ExecCommandOutputDelta* ──▶ ExecCommandEnd
                            │
                     (实时输出流)
```

| Event | 描述 | 包含信息 |
|-------|------|----------|
| `ExecCommandBegin` | 命令开始执行 | 命令内容、call_id |
| `ExecCommandOutputDelta` | 命令输出增量 | stdout/stderr 片段 |
| `ExecCommandEnd` | 命令执行结束 | exit_code |
| `ApplyPatchBegin` | 补丁开始应用 | 补丁内容 |
| `ApplyPatchEnd` | 补丁应用结束 | 成功/失败 |

### 审批请求

```
ExecApprovalRequest ──▶ (等待 Op::ExecApproval)
ApplyPatchApprovalRequest ──▶ (等待 Op::ApplyPatchApproval)
RequestUserInput ──▶ (等待 Op::UserInputAnswer)
```

| Event | 描述 | UI 应该做什么 |
|-------|------|---------------|
| `ExecApprovalRequest` | 请求命令执行审批 | 显示审批对话框 |
| `ApplyPatchApprovalRequest` | 请求补丁审批 | 显示 diff 预览 |
| `RequestUserInput` | 请求用户输入 | 显示问题和选项 |

### MCP 相关

| Event | 描述 | 用途 |
|-------|------|------|
| `McpToolCallBegin` | MCP 工具调用开始 | 显示加载状态 |
| `McpToolCallEnd` | MCP 工具调用结束 | 显示结果 |
| `McpStartupUpdate` | MCP 服务器启动状态 | 显示连接状态 |

### 其他

| Event | 描述 | 用途 |
|-------|------|------|
| `ListSkillsResponse` | 技能列表响应 | 显示可用技能 |
| `ItemStarted` / `ItemCompleted` | Item 生命周期 | 细粒度追踪 |
| `RawResponseItem` | 原始响应 | 调试用 |

## 协议设计原则

### 原则 1: 非穷尽枚举 (non_exhaustive)

```rust
#[non_exhaustive]
pub enum Op { ... }

#[non_exhaustive]
pub enum EventMsg { ... }
```

**意义**：
- 可以添加新的 Op/Event 而不破坏现有客户端
- 客户端必须处理"未知"变体
- 向前兼容

### 原则 2: 请求-响应配对

```
Op::UserTurn ──────────────▶ EventMsg::TurnStarted
                             EventMsg::AgentMessage*
                             EventMsg::TurnComplete

Op::ExecApproval ──────────▶ EventMsg::ExecCommandBegin
                             EventMsg::ExecCommandEnd

Op::ListSkills ────────────▶ EventMsg::ListSkillsResponse
```

**意义**：
- 每个 Op 都有对应的 Event 响应
- UI 可以追踪请求状态
- 支持超时和重试

### 原则 3: 流式优先

```
传统 API:
Request ──▶ [等待...] ──▶ Response (完整)

codex-rs:
Op ──▶ Event (开始)
       Event (增量)*
       Event (增量)*
       Event (完成)
```

**意义**：
- 用户立即看到反馈
- 长任务不会阻塞 UI
- 可以随时中断

### 原则 4: ID 关联

```
Submission {
    sub_id: "user-123",  // UI 生成的 ID
    op: Op::UserTurn { ... }
}

Event {
    sub_id: "user-123",  // 关联回原始请求
    msg: EventMsg::TurnStarted { ... }
}
```

**意义**：
- UI 可以追踪哪个响应对应哪个请求
- 支持并发请求（虽然 Task 是串行的）
- 便于日志和调试

## 协议与 JSON-RPC 的关系

Desktop 使用的 `app-server` 将 Op/Event 映射到 JSON-RPC：

```
┌─────────────────────────────────────────────────────────────────┐
│                    Protocol Mapping                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Op (内部)              JSON-RPC (外部)                          │
│  ────────────────────────────────────────                       │
│  ConfigureSession  ──▶  initialize                              │
│  UserTurn          ──▶  turn/start                              │
│  Interrupt         ──▶  turn/cancel                             │
│  ExecApproval      ──▶  item/commandExecution/approvalResponse  │
│                                                                 │
│  EventMsg (内部)        JSON-RPC (外部)                          │
│  ────────────────────────────────────────                       │
│  TurnStarted       ──▶  turn/started (notification)             │
│  AgentMessage      ──▶  turn/message (notification)             │
│  ExecApprovalReq   ──▶  item/commandExecution/requestApproval   │
│                         (server-initiated request)              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**关键洞察**：
- `app-server` 是 Op/Event 到 JSON-RPC 的**适配器**
- Desktop 不直接使用 Op/Event，而是使用 JSON-RPC
- 但 JSON-RPC 的语义完全映射自 Op/Event

## response_id: 会话恢复的关键

```
┌─────────────────────────────────────────────────────────────────┐
│                    Session Recovery via response_id              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Turn 1:                                                        │
│  UserTurn ──▶ ... ──▶ TurnComplete { response_id: "resp_abc" }  │
│                                                                 │
│  (进程重启)                                                      │
│                                                                 │
│  Turn 2:                                                        │
│  UserTurn { response_id: "resp_abc" } ──▶ (从 Turn 1 继续)      │
│                                                                 │
│  来自 protocol_v1.md:                                           │
│  > The response_id returned from each turn matches the OpenAI   │
│  > response_id stored in the API's /responses endpoint.         │
│  > It can be stored and used in future Sessions to resume       │
│  > threads of work.                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**设计意图**：
- 会话状态存储在云端（OpenAI API）
- 本地只需要保存 response_id
- 可以跨进程、跨设备恢复会话

## 对 Desktop 的启示

理解了 Op/Event 协议后：

1. **Desktop 的 JSON-RPC 方法** 都可以映射回 Op/Event
2. **Desktop 的通知** 都可以映射回 EventMsg
3. **Desktop 的审批流程** 是 ExecApprovalRequest/ExecApproval 的 UI 实现
4. **Desktop 的会话恢复** 依赖 response_id

**I-*.md 应该分析**：
- 为什么选择这些 Op/Event？
- 为什么是这种粒度？
- 为什么流式优先？
