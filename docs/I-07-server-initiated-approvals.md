# I-07: 为什么采用 Server-Initiated Requests (审批流程)？

## 决策点

codex-rs 的审批流程采用了**反向请求**模式：
- 不是 UI 轮询 Core 的状态
- 而是 Core 主动向 UI 发起请求，等待 UI 响应

**观察位置**：
- `codex/codex-rs/docs/protocol_v1.md` — 协议定义
- `docs/17-approvals-and-server-requests.md` — Desktop 实现
- `docs/M-17-approvals-and-server-requests.md` — DDD 分析

## M 层证据

### 来自 M-17-approvals-and-server-requests.md

**Bounded Context**: Approvals and Server-Initiated Requests (Human-in-the-loop)

**Purpose**:
```
- Allow the Local Backend (codex app-server) to pause side effects and request an explicit
  decision from the user interface before proceeding.
- Reuse the same Published Language transport (JSONL/JSON-RPC-like messages over stdio) for:
  - approvals (commands, file changes, legacy exec/patch), and
  - other client-resolved requests (e.g., token refresh, dynamic tool calls, user input elicitation).
```

**Published Language** (ServerRequest method surface):
```
Observed method values in this build (7):
- item/commandExecution/requestApproval (turn/start flow approvals)
- item/fileChange/requestApproval (turn/start flow approvals)
- applyPatchApproval (deprecated, legacy APIs)
- execCommandApproval (deprecated, legacy APIs)
- item/tool/requestUserInput (experimental elicitation)
- item/tool/call (dynamic tool call)
- account/chatgptAuthTokens/refresh (credential refresh)
```

**Policies**:
```
DDD interpretation:
- Approvals are policies that gate side effects. The policy is enforced in the backend, but the
  decision is delegated to the client UI via a server-initiated request.
- The Desktop Shell is an adapter/ACL that forwards server requests to renderer windows and
  forwards renderer responses back to the backend transport.
```

**Invariants**:
```
Contract invariants (Published Language):
- ServerRequest messages always contain id, method, params and are limited to the method set
  enumerated by ServerRequest.json for this build.

Bridge invariants (Desktop Shell implementation):
- Server requests are forwarded to windows via mcp-request.
- Client responses are forwarded to the backend as { id, result }.
```

**Open Questions** (from M-17):
```
- The codex-cli docs describe responding with { decision: "accept" | "decline" } plus optional
  settings, but the generated schema defines richer decision unions (including acceptForSession,
  cancel, and execpolicy amendment objects). Treat the schema as authoritative.
```

### 来自 M-15-codex-cli-bridge.md

**Message Routing**:
```
- Backend server requests are broadcast to renderer windows as mcp-request.
- Backend notifications are broadcast as mcp-notification with method and params.
- Renderer -> backend forwarding: The Desktop Shell message handler forwards renderer-sent
  mcp-request and mcp-notification payloads into the app-server connection.
```

## 显式证据

### 来自 protocol_v1.md

```
EventMsg::ExecApprovalRequest — Request approval from user to execute a command
EventMsg::RequestUserInput — Request user input for a tool call

Op::ExecApproval — Approve or deny code execution
Op::UserInputAnswer — Provide answers for a request_user_input tool call
```

### 审批流程时序

```
┌─────────────────────────────────────────────────────────────────┐
│                    Server-Initiated Request Flow                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  codex-core                              UI                      │
│      │                                    │                      │
│      │  EventMsg::ExecApprovalRequest     │                      │
│      │ ─────────────────────────────────▶ │                      │
│      │  (Core 请求 UI 审批)               │                      │
│      │                                    │                      │
│      │         [Core 阻塞等待]            │ [UI 显示审批对话框]  │
│      │                                    │                      │
│      │  Op::ExecApproval                  │                      │
│      │ ◀───────────────────────────────── │                      │
│      │  (UI 返回审批决策)                 │                      │
│      │                                    │                      │
│      ▼                                    │                      │
│  [继续执行或中止]                         │                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 备选方案分析

| 方案 | 描述 | 优点 | 缺点 |
|------|------|------|------|
| **Server-Initiated (当前)** | Core 发请求，UI 响应 | 精确控制、无轮询、阻塞语义清晰 | 协议复杂、需要双向通信 |
| UI 轮询 | UI 定期查询是否需要审批 | 简单、单向通信 | 延迟高、浪费资源、时机不精确 |
| 回调注册 | UI 注册回调，Core 调用 | 灵活 | 跨进程回调复杂 |
| 预先授权 | 用户预先批准所有操作 | 无中断 | 安全风险高 |

## 约束条件

### 约束 1: 人在回路 (Human-in-the-Loop)

```
AI Agent 的核心安全原则:
- AI 不能独自执行危险操作
- 用户必须有机会审查和拒绝
- 审批必须在执行前发生，不是执行后
```

**影响**：需要阻塞式的审批机制。

### 约束 2: 实时性要求

```
用户体验要求:
- 审批请求必须立即显示
- 不能有轮询延迟
- 用户决策后立即继续
```

**影响**：轮询方案不可接受，必须是推送模式。

### 约束 3: 多种审批类型

```
需要审批的操作:
- 命令执行 (ExecApprovalRequest)
- 补丁应用 (ApplyPatchApprovalRequest)
- 用户输入 (RequestUserInput)
- 未来可能更多...
```

**影响**：需要可扩展的审批协议。

### 约束 4: 审批决策的丰富性

```
审批不只是 Yes/No:
- Allow (允许这次)
- Deny (拒绝这次)
- AllowForSession (本次会话都允许)
- AllowForever (永久允许)
- 修改后允许 (编辑命令后执行)
```

**影响**：需要结构化的审批响应。

## 推导的设计意图

### 主要意图

1. **精确控制**：Core 在需要审批时精确阻塞，不是近似等待
2. **零延迟**：审批请求立即到达 UI，无轮询开销
3. **语义清晰**：请求-响应模式，状态转换明确

### 次要意图

4. **可扩展**：新的审批类型只需添加新的 EventMsg/Op 对
5. **可审计**：每个审批决策都有明确的请求和响应

### 为什么是"Server-Initiated"

```
┌─────────────────────────────────────────────────────────────────┐
│                    Why "Server-Initiated"?                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  传统 Client-Server:                                             │
│  Client (UI) ──request──▶ Server (Core)                         │
│  Client (UI) ◀──response── Server (Core)                        │
│                                                                 │
│  codex-rs 审批:                                                  │
│  Server (Core) ──request──▶ Client (UI)   ← 反向！              │
│  Server (Core) ◀──response── Client (UI)                        │
│                                                                 │
│  为什么反向？                                                    │
│  - Core 知道什么时候需要审批                                     │
│  - UI 不知道什么时候会有审批请求                                 │
│  - 所以必须是 Core 发起请求                                      │
│                                                                 │
│  这就是 JSON-RPC 的 "Server Request" 概念                        │
│  (虽然 codex-rs 省略了 jsonrpc 字段)                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 审批策略 (ApprovalPolicy)

```
┌─────────────────────────────────────────────────────────────────┐
│                    Approval Policy Spectrum                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  最安全 ◀─────────────────────────────────────▶ 最自动          │
│                                                                 │
│  OnRequest        OnFailure       UnlessTrusted      Never      │
│  (每次都问)       (失败时问)      (除非信任)         (不问)     │
│      │                │                │                │       │
│      ▼                ▼                ▼                ▼       │
│  用户完全          失败时           信任列表          完全      │
│  控制              人工介入         内自动             自动     │
│                                                                 │
│  适用场景:                                                       │
│  - 敏感环境        - 开发调试       - 日常使用        - CI/CD   │
│  - 学习阶段        - 不确定时       - 熟悉后          - 容器内  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 权衡与代价

### 牺牲了什么

1. **协议复杂度**：需要双向请求能力
   - 代价：实现更复杂
   - 缓解：JSON-RPC 2.0 原生支持 server requests

2. **用户中断**：频繁的审批会打断工作流
   - 代价：用户体验受影响
   - 缓解：AllowForSession、信任列表

3. **自动化困难**：CI/CD 场景需要特殊处理
   - 代价：需要 --approval-policy=never 或预授权
   - 缓解：exec 模式支持非交互式运行

### 在什么场景下这个选择会变差

1. **完全自动化**：如果不需要人工审批，这套机制是开销
2. **高频操作**：如果每秒需要审批多次，用户会崩溃
3. **批量操作**：如果需要批量审批，逐个确认很痛苦

## 竞品对比

| 产品 | 审批策略 | 分析 |
|------|----------|------|
| **Codex** | Server-Initiated + 多级策略 | 最完整的审批系统 |
| GitHub Copilot | 无审批（只生成代码） | 不执行，无需审批 |
| Cursor | 用户确认 diff | 只审批代码变更 |
| Cline | 每次操作确认 | 类似 OnRequest |
| Aider | 无审批 | 完全信任 AI |

**观察**：Codex 的审批系统是目前 AI Agent 中最精细的。

## 可信度评估

**整体可信度：高**

| 证据类型 | 可信度 | 说明 |
|---------|--------|------|
| 协议定义 | 高 | protocol_v1.md 明确定义 |
| 代码实现 | 高 | ExecApprovalRequest/ExecApproval 配对 |
| 安全推理 | 高 | Human-in-the-Loop 是公认原则 |
| 用户体验 | 高 | 审批策略提供灵活性 |

## 开放问题

1. **批量审批**：如何高效处理多个相似操作的审批？
2. **审批超时**：用户长时间不响应怎么办？
3. **审批撤销**：已批准的操作能否撤销？

## 对我们项目的启示

如果我们要设计 AI Agent 的审批系统：

1. **Server-Initiated 是正确模式**：Core 知道什么时候需要审批
2. **提供多级策略**：不同场景需要不同的审批严格度
3. **支持信任列表**：让用户可以"记住"决策
4. **考虑自动化场景**：CI/CD 需要非交互式模式
5. **审批决策要丰富**：不只是 Yes/No

## 与 O 层的关系

这个决策体现了 codex-rs 的多个核心设计哲学（参考 O-01-core-philosophy.md）：

### 体现的哲学

| O 层哲学 | 在本决策中的体现 |
|----------|------------------|
| **审批是一等公民** | 审批不是附加功能，而是核心协议的一部分 |
| **协议优先** | ExecApprovalRequest/ExecApproval 是 Published Language |
| **状态机思维** | Turn 在等待审批时明确阻塞，状态转换清晰 |

### 关键洞察

```
O 层视角 (O-01-core-philosophy.md):
- "审批是一等公民" — 不是 UI 层的 hack，而是协议层的设计
- "状态机思维" — Turn 有明确的 "等待审批" 状态

I 层视角:
- Server-Initiated 是实现"审批一等公民"的技术手段
- 多级策略是平衡安全与便利的产品决策

M 层视角 (M-17):
- ServerRequest 是 Published Language 的一部分
- Desktop Shell 是 ACL，负责转发而非决策
```

### 设计哲学的层次

```
┌─────────────────────────────────────────────────────────────────┐
│ O 层: 审批是一等公民                                             │
│       "AI 不能独自执行危险操作"                                  │
├─────────────────────────────────────────────────────────────────┤
│ I 层: 为什么 Server-Initiated                                    │
│       "Core 知道什么时候需要审批，UI 不知道"                     │
├─────────────────────────────────────────────────────────────────┤
│ M 层: 如何实现                                                   │
│       "ServerRequest + mcp-request envelope + decision union"   │
└─────────────────────────────────────────────────────────────────┘
```

### 与 O-02-protocol-contract.md 的关系

```
O-02 定义了 Op/Event 的请求-响应配对原则:
- Op::ExecApproval 是对 EventMsg::ExecApprovalRequest 的响应
- 这是 Server-Initiated Request 模式的协议层体现

I-07 解释了为什么需要这种模式:
- 人在回路的安全需求
- 精确控制的实时性需求
- 可扩展的审批类型需求
```
