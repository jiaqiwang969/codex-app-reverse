# I-14: 为什么采用 Host 抽象 (Local vs SSH)？

## 决策点

Codex 实现了 **Host 抽象层**，将"在哪里执行"与"执行什么"分离：
- Local Host：在本地机器执行
- SSH Host：在远程机器执行
- 两者使用相同的协议和 UI

**观察位置**：
- `docs/13-hosts-and-ssh.md` — SSH 配置
- `docs/33-host-configs-and-ssh-remote-mode.md` — Host 配置详情
- `docs/M-13-hosts-and-ssh.md` — DDD 分析

## M 层证据

### 来自 M-13-hosts-and-ssh.md

**Bounded Context**: Host Management and Remote Execution (SSH)

**Purpose**:
```
- Allow the Desktop Shell to operate against multiple execution environments ("hosts"):
  - a local host, and
  - SSH hosts that run a backend remotely.
- Preserve a stable client contract: the renderer still talks to the Desktop Shell, and the
  Desktop Shell talks to a codex app-server over a stdio stream.
```

**DDD Framing**:
```
- Treat "Host" as an entity describing an execution environment, and "HostConfig" as the published
  configuration contract used by the Desktop Shell to choose transport and terminal adapters.
```

**Ports and Adapters**:
```
Ports (capabilities required by the Desktop Shell):
- BackendTransportPort: obtain a stdio stream that speaks the app-server protocol.
- RemoteExecutionPort (SSH): optionally provide backend transport via an SSH session.
- InteractiveShellPort: provide an interactive shell for the integrated terminal.
- HostCatalogPort: list and select available hosts.

Adapters (observed):
- Local backend adapter: spawn embedded codex app-server
- SSH backend adapter: spawn ssh with codex_cli_command (host config kind:"ssh")
- SSH terminal adapter: use terminal_command: ["ssh", host] for interactive shells
```

**Invariants**:
```
- SSH host ids are namespaced with ssh: (host id prefix).
- SSH backend launch uses a non-interactive, timeout-bounded SSH invocation
  (BatchMode=yes, ConnectTimeout=10).
- Remote backend launch is expressed as bash -lc "codex app-server" with environment overrides.
```

**Constraints**:
```
- The remote host must have codex available on PATH for codex app-server to start successfully.
- The app-server transport requirements apply equally to local and remote hosts because the
  backend protocol is JSONL over stdio.
```

### 来自 M-15-codex-cli-bridge.md

**Transport Abstraction**:
```
Adapters (observed):
- Local process adapter: spawn(executablePath, args, { env, stdio }) + JSONL parser.
- Host override adapter: hostConfig.codex_cli_command provides an alternate spawn command,
  including SSH-based transports.
```

**DDD Interpretation**:
```
- codex_cli_command 是适配器规范
- 它告诉 Desktop Shell 如何获取一个双向 stdio 流
- 对于 SSH hosts，适配器是 ssh (传输) + bash -lc "codex app-server" (远程后端)
```

## 显式证据

### 来自逆向分析

```
docs/33-host-configs-and-ssh-remote-mode.md
> Host configs and SSH remote backend (ssh ... bash -lc "codex app-server")
> as an abstraction over codex-cli
```

### SSH 执行模式

```
┌─────────────────────────────────────────────────────────────────┐
│                    Host Abstraction Model                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Local Host:                                                     │
│  ┌─────────────┐     ┌─────────────────┐                       │
│  │   Desktop   │────▶│ codex app-server│ (本地进程)             │
│  └─────────────┘     └─────────────────┘                       │
│        │                     │                                  │
│        └─────── stdio ───────┘                                  │
│                                                                 │
│  SSH Host:                                                       │
│  ┌─────────────┐     ┌─────────────────┐     ┌──────────────┐  │
│  │   Desktop   │────▶│      SSH        │────▶│codex app-server│ │
│  └─────────────┘     └─────────────────┘     └──────────────┘  │
│        │                     │                      │           │
│        └─────── stdio ───────┴────── stdio ─────────┘           │
│                      (SSH 隧道透传)                              │
│                                                                 │
│  关键洞察: 两种模式使用完全相同的协议！                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 备选方案分析

| 方案 | 描述 | 优点 | 缺点 |
|------|------|------|------|
| **Host 抽象 (当前)** | Local/SSH 统一接口 | 代码复用、用户体验一致 | 抽象开销、SSH 特有问题难处理 |
| 仅本地 | 不支持远程 | 简单 | 无法在远程服务器工作 |
| 独立远程客户端 | 远程用单独的应用 | 可针对性优化 | 两套代码、体验不一致 |
| Web 远程 | 通过 Web 界面访问远程 | 无需 SSH | 需要服务器部署、安全复杂 |
| VS Code Remote 模式 | 类似 VS Code Remote SSH | 成熟方案 | 需要在远程安装扩展 |

## 约束条件

### 约束 1: 开发者工作流

```
真实场景:
- 代码在远程服务器（GPU 机器、生产环境）
- 开发者在本地笔记本
- 需要在远程环境运行 AI Agent
```

**影响**：必须支持远程执行。

### 约束 2: SSH 是标准

```
企业环境:
- SSH 是访问远程服务器的标准方式
- 已有 SSH 密钥和配置
- 不需要额外的认证系统
```

**影响**：必须基于 SSH，不能发明新协议。

### 约束 3: 零配置远程

```
用户期望:
- 不需要在远程服务器安装额外软件
- 不需要开放额外端口
- 使用现有 SSH 配置
```

**影响**：远程只需要 `codex` 二进制，通过 SSH stdio 通信。

### 约束 4: 一致的用户体验

```
用户体验:
- 本地和远程应该看起来一样
- 相同的审批流程
- 相同的工具集
```

**影响**：需要抽象层隐藏 Local/SSH 差异。

## 推导的设计意图

### 主要意图

1. **工作流支持**：开发者经常需要在远程服务器工作
2. **零配置**：利用现有 SSH 基础设施，无需额外部署
3. **体验一致**：本地和远程使用相同的 UI 和协议

### 次要意图

4. **安全复用**：SSH 提供加密和认证，无需重新实现
5. **代码复用**：Desktop 代码不需要区分 Local/SSH

### 为什么 stdio 是关键

```
┌─────────────────────────────────────────────────────────────────┐
│                    Why stdio Enables SSH                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  如果用 WebSocket/HTTP:                                          │
│  ┌─────────────┐     ┌─────────────────┐     ┌──────────────┐  │
│  │   Desktop   │────▶│   SSH Tunnel    │────▶│  WebSocket   │  │
│  └─────────────┘     │   (-L 8080:...) │     │   Server     │  │
│                      └─────────────────┘     └──────────────┘  │
│                                                                 │
│  问题:                                                           │
│  - 需要配置端口转发                                              │
│  - 需要处理端口冲突                                              │
│  - 需要管理隧道生命周期                                          │
│                                                                 │
│  用 stdio:                                                       │
│  ┌─────────────┐     ┌─────────────────┐     ┌──────────────┐  │
│  │   Desktop   │────▶│ ssh host "cmd"  │────▶│    stdout    │  │
│  └─────────────┘     └─────────────────┘     └──────────────┘  │
│                                                                 │
│  优点:                                                           │
│  - 零配置：SSH 自动处理 stdio 转发                               │
│  - 无端口：不需要开放任何端口                                    │
│  - 生命周期绑定：SSH 断开 = 进程结束                             │
│                                                                 │
│  这就是 I-01 选择 JSONL over stdio 的核心原因！                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Host 配置模型

```
┌─────────────────────────────────────────────────────────────────┐
│                    Host Configuration                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Local Host (默认):                                              │
│  {                                                              │
│    "type": "local",                                             │
│    "codex_cli_command": ["/path/to/codex", "app-server"]        │
│  }                                                              │
│                                                                 │
│  SSH Host:                                                       │
│  {                                                              │
│    "type": "ssh",                                               │
│    "hostname": "dev-server",                                    │
│    "codex_cli_command": [                                       │
│      "ssh", "-o", "BatchMode=yes",                              │
│      "-o", "ConnectTimeout=10",                                 │
│      "dev-server",                                              │
│      "bash", "-lc", "codex app-server"                          │
│    ]                                                            │
│  }                                                              │
│                                                                 │
│  关键: codex_cli_command 抽象了执行方式                          │
│  Desktop 只需要 spawn(codex_cli_command) + stdio 通信            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 多 Host 窗口管理

```
┌─────────────────────────────────────────────────────────────────┐
│                    Multi-Host Window Management                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  来自 docs/34-multi-host-contexts-and-windows.md:               │
│  > One app-server connection per host                           │
│                                                                 │
│  Desktop                                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Window 1 (Local)      Window 2 (SSH: dev)              │   │
│  │  ┌─────────────┐       ┌─────────────┐                  │   │
│  │  │ app-server  │       │ app-server  │                  │   │
│  │  │ (local)     │       │ (via SSH)   │                  │   │
│  │  └─────────────┘       └─────────────┘                  │   │
│  │        │                     │                          │   │
│  │        ▼                     ▼                          │   │
│  │  Local filesystem      Remote filesystem                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  每个 Host 有独立的:                                             │
│  - app-server 进程                                              │
│  - 工作目录                                                     │
│  - 配置上下文                                                   │
│  - 会话状态                                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 权衡与代价

### 牺牲了什么

1. **SSH 依赖**：用户必须有 SSH 访问权限
   - 代价：不支持非 SSH 的远程访问
   - 缓解：SSH 是开发者的标准工具

2. **远程 codex 安装**：远程机器需要安装 codex
   - 代价：需要在远程部署二进制
   - 缓解：单一二进制，无依赖

3. **网络延迟**：SSH 增加延迟
   - 代价：远程操作比本地慢
   - 缓解：流式输出减少感知延迟

4. **SSH 特有问题**：连接断开、超时等
   - 代价：需要处理 SSH 错误
   - 缓解：重连逻辑、错误提示

### 在什么场景下这个选择会变差

1. **无 SSH 环境**：如果远程服务器不支持 SSH
2. **高延迟网络**：跨洋连接可能体验差
3. **频繁切换**：在多个 Host 间频繁切换有开销
4. **共享会话**：多人协作同一个远程会话不支持

## 竞品对比

| 产品 | 远程支持 | 分析 |
|------|----------|------|
| **Codex** | SSH Host 抽象 | 零配置、stdio 透传 |
| VS Code | Remote SSH 扩展 | 需要在远程安装扩展 |
| JetBrains | Gateway | 需要在远程运行 IDE 后端 |
| Cursor | 类似 VS Code | 继承 VS Code Remote |
| GitHub Codespaces | 云端容器 | 完全托管，非 SSH |

**观察**：Codex 的 SSH 方案是最轻量的，只需要远程有 codex 二进制。

## 可信度评估

**整体可信度：高**

| 证据类型 | 可信度 | 说明 |
|---------|--------|------|
| 代码观察 | 高 | Host 配置和 SSH 命令清晰 |
| 架构分析 | 高 | stdio 透传是关键设计 |
| 用户场景 | 高 | 远程开发是真实需求 |
| 行业对比 | 高 | 比 VS Code Remote 更轻量 |

## 开放问题

1. **SSH 密钥管理**：如何处理需要密码的 SSH？
2. **远程 codex 版本**：本地和远程版本不一致怎么办？
3. **文件同步**：如何处理本地编辑远程文件？
4. **断线恢复**：SSH 断开后如何恢复会话？

## 与 O 层的关系

这个决策体现了 codex-rs 的核心设计哲学（参考 O-01-core-philosophy.md）：

### 体现的哲学

| O 层哲学 | 在本决策中的体现 |
|----------|------------------|
| **传输无关** | stdio 协议使 SSH 透传成为可能 |
| **引擎与壳分离** | Host 抽象是壳的职责，codex-core 不关心执行位置 |
| **协议优先** | 本地和远程使用完全相同的 Published Language |

### 关键洞察

```
O 层视角 (O-01-core-philosophy.md):
- "传输无关" — codex-rs 不关心 stdio 来自本地进程还是 SSH 隧道
- "协议优先" — app-server 协议是稳定的，传输是可替换的
- Host 抽象是 Desktop Shell 的职责，不是 codex-core 的职责

I 层视角:
- SSH 支持是产品需求（开发者在远程服务器工作）
- stdio 选择使 SSH 支持成为"免费"功能
- Host 抽象隐藏了 Local/SSH 的差异

M 层视角 (M-13, M-15):
- HostConfig 是 Published Language 的一部分
- codex_cli_command 是适配器规范
- BackendTransportPort 抽象了传输细节
```

### 设计哲学的层次

```
┌─────────────────────────────────────────────────────────────────┐
│ O 层: 传输无关 + 协议优先                                         │
│       "任何双向流都可以，协议是稳定的"                             │
├─────────────────────────────────────────────────────────────────┤
│ I 层: 为什么 Host 抽象                                            │
│       "远程开发需求 + stdio 透传 + 体验一致"                      │
├─────────────────────────────────────────────────────────────────┤
│ M 层: 如何实现                                                   │
│       "HostConfig + codex_cli_command + ssh ... bash -lc"       │
└─────────────────────────────────────────────────────────────────┘
```

### 与 I-01 的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                    I-01 和 I-14 的关系                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  I-01: 为什么选择 JSONL over stdio？                             │
│  ├── 主要原因之一: SSH 透明性                                    │
│  └── stdio 天然通过 SSH 管道传输                                 │
│                                                                 │
│  I-14: 为什么采用 Host 抽象？                                    │
│  ├── 利用 I-01 的 stdio 选择                                     │
│  └── 实现零配置远程执行                                          │
│                                                                 │
│  因果关系:                                                       │
│  I-01 的 stdio 选择 ──使得──▶ I-14 的 SSH 支持成为可能           │
│                                                                 │
│  这是设计决策的连锁效应:                                         │
│  一个好的底层选择（stdio）使上层功能（SSH）变得简单               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Host 抽象与引擎/壳分离

```
┌─────────────────────────────────────────────────────────────────┐
│                    Host Abstraction Architecture                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Desktop Shell (壳):                                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  HostCatalog                                             │   │
│  │  ├── LocalHost { codex_cli_command: ["codex", "app-server"] } │
│  │  └── SSHHost { codex_cli_command: ["ssh", host, "..."] }│   │
│  │                                                          │   │
│  │  BackendTransportPort                                    │   │
│  │  └── spawn(hostConfig.codex_cli_command) + stdio         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                         stdio stream                            │
│                              │                                  │
│  codex-rs (引擎):                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  codex app-server                                        │   │
│  │  └── 不关心 stdio 来自哪里                               │   │
│  │      - 本地进程？                                        │   │
│  │      - SSH 隧道？                                        │   │
│  │      - 其他传输？                                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  设计意图: 引擎专注于协议，壳负责传输适配                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 对我们项目的启示

如果我们要设计远程执行支持：

1. **stdio 是关键**：选择 stdio 协议就自动获得 SSH 支持
2. **抽象执行位置**：让上层代码不关心 Local/Remote
3. **零配置优先**：利用现有 SSH 基础设施
4. **单一二进制**：远程只需要一个可执行文件
5. **每 Host 独立**：不要试图共享跨 Host 的状态
