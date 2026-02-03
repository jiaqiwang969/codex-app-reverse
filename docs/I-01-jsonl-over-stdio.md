# I-01: 为什么选择 JSONL over stdio 而不是 WebSocket/HTTP？

## 决策点

Codex Desktop 与 `codex app-server` 之间的通信选择了 **JSONL over stdio** 方案，
而不是更常见的 WebSocket 或 HTTP REST。

**观察位置**：
- `docs/15-codex-cli-bridge.md:34-37` — spawn + readline 实现
- `docs/M-15-codex-cli-bridge.md:33-46` — 桥接架构描述
- `docs/M-07-cli-app-server.md:39-42` — 协议边界说明

## M 层证据

### 来自 M-15-codex-cli-bridge.md

**Bounded Context**: Desktop Shell <-> Local Backend 桥接层

**Published Language**:
```
Backend Published Language:
- JSONL over stdio, JSON-RPC 2.0 semantics with omitted "jsonrpc":"2.0".
  (codex/codex-rs/app-server/README.md:22)
```

**Ports and Adapters**:
```
Ports (capabilities the Desktop Shell requires):
- BackendTransportPort: obtain a bidirectional stdio stream speaking the app-server protocol.
- BackendSessionPort: manage lifecycle (start/stop), enforce initialize-first invariant.

Adapters (observed):
- Local process adapter: spawn(executablePath, args, { env, stdio }) + JSONL parser.
- Host override adapter: hostConfig.codex_cli_command provides an alternate spawn command,
  including SSH-based transports.
```

**Policies**:
```
Transport framing invariant (JSONL):
- Outbound messages are written as JSON.stringify(msg) + "\n" to stdin.
- Inbound messages are read line-by-line from stdout and parsed as JSON objects.
```

### 来自 M-07-cli-app-server.md

**Bounded Context**: Local Backend (codex-cli in app-server mode)

**Purpose**:
```
- Provide a local backend capability to the Desktop Shell by running the embedded codex CLI
  as a long-lived "app-server" process.
- Publish a stable, tool-generated contract (the app-server protocol) that first-party clients
  can target (Desktop app, VSCode integration, etc.).
```

### 来自 M-13-hosts-and-ssh.md

**Host Management Context**:
```
- SSH HostConfigs provide codex_cli_command (e.g., ["ssh", host, "codex app-server"])
- Backend spawn decision uses hostConfig.codex_cli_command when present
```

## 显式证据

### 来自 codex-rs 源码

```
codex/codex-rs/app-server/README.md:22
> Similar to MCP, `codex app-server` supports bidirectional communication,
> streaming JSONL over stdio. The protocol is JSON-RPC 2.0, though the
> "jsonrpc":"2.0" header is omitted.
```

**关键词**："Similar to MCP" — 这表明设计者有意识地参考了 Model Context Protocol 的设计。

### 来自 MCP 规范

MCP (Model Context Protocol) 同样选择了 stdio 作为主要传输层，这不是巧合。

## 备选方案分析

| 方案 | 描述 | 优点 | 缺点 |
|------|------|------|------|
| **JSONL over stdio** | 父子进程通过管道通信 | 零配置、SSH 穿透、生命周期绑定、无端口暴露 | 单客户端、调试需要 tee |
| WebSocket | 本地 WebSocket 服务器 | 多客户端、浏览器兼容、成熟工具链 | 需要端口管理、SSH 需要隧道、需要心跳 |
| HTTP REST | 本地 HTTP 服务器 | 无状态、易调试、curl 友好 | 无推送能力、需要轮询、需要端口管理 |
| Unix Domain Socket | 文件系统套接字 | 无端口冲突、权限控制 | 不跨平台、SSH 需要转发、需要清理 |
| gRPC | Protocol Buffers over HTTP/2 | 强类型、高性能、流式支持 | 复杂、需要代码生成、调试困难 |

## 约束条件

### 约束 1: SSH 远程执行

```
docs/13-hosts-and-ssh.md
> SSH host 配置使用 codex_cli_command: ["ssh", "-o", "BatchMode=yes",
> "-o", "ConnectTimeout=10", hostname, <remoteCommand>]
```

**影响**：需要支持 `ssh host "codex app-server"` 这种模式，stdio 是唯一能**零配置穿透 SSH** 的方案。

- WebSocket/HTTP 需要 SSH 端口转发 (`ssh -L`)
- Unix Socket 需要 `ssh -R` 或 socat 桥接
- stdio 天然通过 SSH 管道传输

### 约束 2: 进程生命周期绑定

```
docs/M-15-codex-cli-bridge.md:33-46
> spawn(executablePath, args, { stdio: ["pipe","pipe","pipe"], env })
```

**影响**：当 Desktop 进程退出时，`codex app-server` 应该自动终止。

- stdio 管道断开 → 子进程收到 SIGPIPE/EOF → 自然退出
- WebSocket/HTTP 需要显式的心跳检测和清理逻辑
- 避免了僵尸进程问题

### 约束 3: 安全边界

```
docs/M-04-main-process.md:87-94
> Trust gate: only trusted IPC senders may access shell handlers
```

**影响**：减少攻击面是设计目标之一。

- stdio 不暴露网络端口，无法被外部进程连接
- WebSocket/HTTP 即使绑定 localhost 也可能被本地恶意进程访问
- 符合最小权限原则

### 约束 4: 简单性

**影响**：减少配置和故障点。

- 无需端口分配逻辑（避免端口冲突）
- 无需服务发现机制
- 无需连接重试逻辑（进程要么活着要么死了）

## 推导的设计意图

综合以上证据，推导出的设计动机：

### 主要意图

1. **SSH 透明性**：支持远程执行是核心需求，stdio 是唯一不需要额外配置的方案
2. **生命周期简化**：利用操作系统的进程管理，避免复杂的连接状态管理
3. **安全最小化**：不暴露网络端口，减少攻击面

### 次要意图

4. **MCP 兼容性**：与 Model Context Protocol 保持一致，便于生态整合
5. **调试友好**：JSONL 是人类可读的，可以用 `tee` 或日志捕获

### 优化的指标

| 指标 | 优先级 | 说明 |
|------|--------|------|
| 安全性 | 高 | 无网络暴露 |
| 可部署性 | 高 | SSH 零配置 |
| 简单性 | 高 | 无端口管理 |
| 可调试性 | 中 | JSONL 可读 |
| 性能 | 低 | 管道有一定开销 |
| 多客户端 | 不需要 | 1:1 模型 |

## 权衡与代价

### 牺牲了什么

1. **多客户端支持**：一个 app-server 进程只能服务一个 Desktop 窗口
   - 代价：每个窗口/host 需要独立的 app-server 进程
   - 缓解：Desktop 已经是多进程架构，这不是问题

2. **浏览器兼容性**：无法直接从 Web 页面连接
   - 代价：Web 版本需要不同的架构
   - 缓解：Desktop 是 Electron 应用，不需要纯 Web 支持

3. **调试工具链**：不能用 Chrome DevTools 的 WebSocket 面板
   - 代价：需要自定义日志/调试方案
   - 缓解：JSONL 可以用 `tee` 捕获，或者内置日志

### 在什么场景下这个选择会变差

1. **需要多客户端共享状态**：如果多个 UI 需要连接同一个 agent 会话
2. **需要跨机器访问**：如果 Desktop 和 app-server 不在同一台机器（非 SSH 场景）
3. **需要 Web 版本**：如果要做纯浏览器版本的 Codex

## 竞品对比

| 产品 | 通信方案 | 分析 |
|------|----------|------|
| **Codex** | JSONL over stdio | SSH 友好、安全、简单 |
| VS Code | 多种（LSP over stdio, Extension Host IPC） | LSP 也用 stdio，验证了这个选择 |
| Cursor | 未知（闭源） | - |
| GitHub Copilot | HTTP/WebSocket to cloud | 云端架构，不需要本地进程 |
| Cline (VS Code) | stdio to local LLM | 同样选择了 stdio |

**观察**：LSP (Language Server Protocol) 也选择了 stdio 作为主要传输层，这是一个被广泛验证的模式。

## 可信度评估

**整体可信度：高**

| 证据类型 | 可信度 | 说明 |
|---------|--------|------|
| 显式声明 | 高 | README 明确说明 "Similar to MCP" |
| 架构约束 | 高 | SSH 需求是硬约束 |
| 行业惯例 | 高 | LSP/MCP 都选择了 stdio |
| 代码实现 | 高 | spawn + readline 实现清晰 |

## 开放问题

1. **性能边界**：在高吞吐场景（如大量文件变更通知）下，stdio 管道是否会成为瓶颈？
2. **错误恢复**：如果 app-server 崩溃，Desktop 的重启策略是什么？
3. **日志分离**：stderr 是否用于日志？如何与 JSONL 消息分离？

## 对我们项目的启示

如果我们要设计类似的 Agent 架构：

1. **优先考虑 stdio**：如果需要支持 SSH 远程执行或嵌入式场景
2. **考虑 WebSocket**：如果需要多客户端或 Web 兼容
3. **避免 HTTP REST**：对于需要服务端推送的场景不合适
4. **参考 MCP/LSP**：这些协议已经验证了 stdio 的可行性

## 与 O 层的关系

这个决策体现了 codex-rs 的多个核心设计哲学（参考 O-01-core-philosophy.md）：

### 体现的哲学

| O 层哲学 | 在本决策中的体现 |
|----------|------------------|
| **传输无关** | stdio 只是传输层之一，协议本身不依赖传输 |
| **协议优先** | JSONL/JSON-RPC 是 Published Language，与传输分离 |
| **引擎与壳分离** | codex-core 不关心传输，app-server 适配 stdio |

### 关键洞察

```
O 层视角:
- codex-rs 的设计允许任何双向流作为传输
- stdio 是最简单的双向流实现
- SSH 透明性是 stdio 的"意外收获"，而非设计目标

I 层视角:
- SSH 支持是产品需求
- stdio 恰好满足这个需求
- 这是约束驱动的设计，而非纯粹的技术选择
```

### 设计哲学的层次

```
┌─────────────────────────────────────────────────────────────────┐
│ O 层: 传输无关原则                                               │
│       "任何双向流都可以"                                         │
├─────────────────────────────────────────────────────────────────┤
│ I 层: 选择 stdio 的原因                                          │
│       "SSH 透明性 + 生命周期绑定 + 安全最小化"                   │
├─────────────────────────────────────────────────────────────────┤
│ M 层: 如何实现                                                   │
│       "spawn + JSONL parser + mcp-* envelopes"                  │
└─────────────────────────────────────────────────────────────────┘
```
