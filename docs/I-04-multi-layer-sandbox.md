# I-04: 为什么采用多层沙箱策略？

## 决策点

Codex 实现了**多层沙箱**架构，而不是依赖单一的安全机制：
- 操作系统级：macOS Seatbelt / Linux Landlock
- 网络级：本地代理 (network-proxy)
- 策略级：execpolicy (Starlark 规则引擎)
- 进程级：process-hardening (禁用 core dump、ptrace)

**观察位置**：
- `codex/codex-rs/core/README.md:11-23` — 平台沙箱依赖
- `codex/codex-rs/network-proxy/README.md` — 网络策略代理
- `codex/codex-rs/execpolicy/README.md` — 执行策略引擎
- `codex/codex-rs/process-hardening/` — 进程加固
- `docs/M-05-preload-ipc.md` — Renderer 隔离（Desktop Shell 层）

## M 层证据

### 来自 M-05-preload-ipc.md

**Bounded Context**: Renderer Bridge (Preload / ACL)

**Policies**:
```
- contextIsolation: true — Renderer 代码与 preload 代码在不同的 JavaScript 上下文中运行
- nodeIntegration: false — Renderer 无法直接访问 Node.js API
- 所有能力通过 contextBridge 显式暴露
```

**DDD Interpretation**:
```
- Preload 是 Anti-Corruption Layer (ACL)
- 它保护 Desktop Shell 不被 Renderer 的潜在恶意代码影响
- 这是 Desktop Shell 层的沙箱，与 codex-rs 的沙箱形成互补
```

### 来自 M-04-main-process.md

**Trust Gate**:
```
- isTrustedIpcSender 验证
- 只有受信任的 IPC 发送者才能访问 shell handlers
- 这是 Main Process 层的访问控制
```

### 来自 codex-rs 源码

**多层沙箱架构**:
```
codex-rs/
├── core/           — OS 沙箱 (Seatbelt/Landlock)
├── network-proxy/  — 网络沙箱 (Allowlist-first)
├── execpolicy/     — 策略沙箱 (Starlark 规则)
└── process-hardening/ — 进程沙箱 (禁用调试)
```

## 显式证据

### 来自 codex-rs 源码

```
codex/codex-rs/core/README.md:11-15
> macOS: Expects `/usr/bin/sandbox-exec` to be present.
> When using the workspace-write sandbox policy, the Seatbelt profile allows
> writes under the configured writable roots while keeping `.git`, the resolved
> `gitdir:` target, and `.codex` read-only.
```

```
codex/codex-rs/network-proxy/README.md:3-9
> `codex-network-proxy` is Codex's local network policy enforcement proxy.
> It enforces an allow/deny policy and a "limited" mode intended for
> read-only network access.
```

```
codex/codex-rs/network-proxy/README.md:159-160
> Allowlist-first policy: if `allowed_domains` is empty, requests are blocked
> until an allowlist is configured.
```

## 备选方案分析

| 方案 | 描述 | 优点 | 缺点 |
|------|------|------|------|
| **多层沙箱 (当前)** | OS + 网络 + 策略 + 进程 | 防御深度、单点失效不致命 | 复杂、性能开销、维护成本 |
| 仅 OS 沙箱 | 只用 Seatbelt/Landlock | 简单、原生支持 | 网络控制弱、跨平台差异大 |
| 仅容器化 | Docker/VM 隔离 | 强隔离、成熟方案 | 部署复杂、资源开销大、用户体验差 |
| 仅策略引擎 | 只用 execpolicy 规则 | 灵活、可配置 | 依赖规则完整性、可能被绕过 |
| 无沙箱 | 信任 AI 输出 | 简单、无开销 | 灾难性风险 |

## 约束条件

### 约束 1: AI Agent 执行任意命令

```
Codex 的核心能力是让 AI 执行 shell 命令和修改文件。
这意味着 AI 的输出会直接影响用户系统。
```

**影响**：必须限制 AI 能做什么，即使 AI "想"做危险的事情。

### 约束 2: 跨平台支持

```
codex/codex-rs/core/README.md:11-23
> macOS: sandbox-exec
> Linux: Landlock (with optional bwrap)
> Windows: ACL-based restrictions
```

**影响**：不同平台有不同的沙箱机制，需要抽象层。

### 约束 3: 用户体验 vs 安全

**影响**：过于严格的沙箱会阻碍正常工作流。

- 用户需要 AI 能访问项目文件
- 用户需要 AI 能运行构建命令
- 但不希望 AI 访问 `~/.ssh` 或 `~/.aws`

### 约束 4: 网络是独立攻击面

```
codex/codex-rs/network-proxy/README.md:176-180
> DNS rebinding is hard to fully prevent without pinning the resolved IP(s)
> all the way down to the transport layer.
```

**影响**：OS 沙箱通常不控制网络，需要独立的网络策略层。

## 推导的设计意图

### 主要意图

1. **防御深度 (Defense in Depth)**：任何单一层被绕过，其他层仍然有效
2. **最小权限**：默认拒绝，显式允许
3. **平台适配**：抽象不同 OS 的沙箱机制

### 次要意图

4. **可审计性**：每层都有独立的日志和策略配置
5. **渐进式放宽**：用户可以根据需要放宽特定限制

### 多层防御模型

```
┌─────────────────────────────────────────────────────────────────┐
│                    Multi-Layer Sandbox Model                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Layer 4: Process Hardening (最内层)                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  - 禁用 core dump (防止内存泄露)                          │   │
│  │  - 禁用 ptrace (防止调试注入)                             │   │
│  │  - API key mlock/zeroize (防止密钥泄露)                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  Layer 3: Execution Policy (策略层)                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  - Starlark 规则引擎                                      │   │
│  │  - 前缀匹配 (prefix-rule based)                          │   │
│  │  - 用户可配置的 allow/deny 规则                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  Layer 2: Network Policy (网络层)                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  - HTTP/SOCKS5 代理                                       │   │
│  │  - Allowlist-first 域名策略                               │   │
│  │  - Limited mode (只读网络)                                │   │
│  │  - 本地网络保护                                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  Layer 1: OS Sandbox (系统层)                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  - macOS: Seatbelt (sandbox-exec)                        │   │
│  │  - Linux: Landlock + optional bwrap                      │   │
│  │  - Windows: ACL restrictions                             │   │
│  │  - 文件系统访问控制                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 各层职责

| 层 | 职责 | 防御目标 |
|----|------|----------|
| OS Sandbox | 文件系统隔离 | 防止访问敏感目录 |
| Network Policy | 网络出口控制 | 防止数据外泄、C2 通信 |
| Execution Policy | 命令白名单 | 防止危险命令执行 |
| Process Hardening | 运行时保护 | 防止内存攻击、调试注入 |

### 为什么需要每一层

| 如果只有... | 会被绕过的场景 |
|-------------|---------------|
| 只有 OS Sandbox | 恶意命令通过网络外泄数据 |
| 只有 Network Policy | 恶意命令删除本地文件 |
| 只有 Execution Policy | 允许的命令被滥用（如 curl 外泄） |
| 只有 Process Hardening | 无法阻止文件/网络访问 |

## 权衡与代价

### 牺牲了什么

1. **复杂度**：四层沙箱意味着四套配置、四套调试
   - 代价：开发和维护成本高
   - 缓解：良好的默认配置，大多数用户不需要调整

2. **性能开销**：每层都有检查开销
   - 代价：命令执行延迟增加
   - 缓解：热路径优化，策略缓存

3. **用户摩擦**：合法操作可能被阻止
   - 代价：用户需要理解和配置策略
   - 缓解：Approval 流程，渐进式放宽

4. **跨平台一致性**：不同 OS 的沙箱能力不同
   - 代价：某些平台保护更弱
   - 缓解：多层补偿，网络层跨平台一致

### 在什么场景下这个选择会变差

1. **完全可信环境**：如果 AI 输出完全可信，沙箱是过度设计
2. **性能关键场景**：高频命令执行会受沙箱影响
3. **复杂工作流**：需要访问多个目录/网络的工作流配置复杂

## 竞品对比

| 产品 | 沙箱策略 | 分析 |
|------|----------|------|
| **Codex** | 多层 (OS + 网络 + 策略 + 进程) | 最全面的防御 |
| GitHub Copilot | 云端执行 | 不在用户机器执行，无需本地沙箱 |
| Cursor | 未知（闭源） | - |
| Cline | 用户确认 | 依赖用户判断，无自动沙箱 |
| Aider | 无沙箱 | 完全信任 AI 输出 |

**观察**：Codex 的多层沙箱是目前 AI Agent 领域最全面的安全方案。

## 可信度评估

**整体可信度：高**

| 证据类型 | 可信度 | 说明 |
|---------|--------|------|
| 显式文档 | 高 | README 详细说明了每层的设计 |
| 代码实现 | 高 | 四个独立的 crate 实现四层 |
| 安全推理 | 高 | 防御深度是公认的安全原则 |
| 行业趋势 | 高 | AI Agent 安全是热门话题 |

## 开放问题

1. **性能基准**：四层沙箱的实际性能开销是多少？
2. **绕过测试**：是否有系统性的渗透测试？
3. **用户配置**：普通用户能否正确配置策略？
4. **Windows 支持**：Windows 的 ACL 方案是否足够强？

## 与 O 层的关系

这个决策体现了 codex-rs 的核心设计哲学（参考 O-01-core-philosophy.md）：

### 体现的哲学

| O 层哲学 | 在本决策中的体现 |
|----------|------------------|
| **沙箱默认** | 所有层默认拒绝，显式允许 |
| **防御深度** | 四层独立防护，无单点失效 |
| **引擎与壳分离** | codex-rs 沙箱是引擎职责，Renderer 隔离是壳职责 |

### 关键洞察

```
O 层视角 (O-01-core-philosophy.md):
- "沙箱默认" — AI 输出不可信，必须限制
- "防御深度" — 任何单一层被绕过，其他层仍然有效
- codex-rs 的沙箱是核心引擎的一部分，不是可选功能

I 层视角:
- 多层沙箱是实现"沙箱默认"的技术手段
- 每层针对不同攻击面：文件、网络、命令、进程
- 这是 AI Agent 安全的行业最佳实践

M 层视角 (M-05, codex-rs):
- Renderer 隔离是 Desktop Shell 的第一道防线
- codex-rs 沙箱是核心引擎的防线
- 两者形成互补的防御体系
```

### 设计哲学的层次

```
┌─────────────────────────────────────────────────────────────────┐
│ O 层: 沙箱默认 + 防御深度                                         │
│       "不信任 AI 输出，多层防护"                                   │
├─────────────────────────────────────────────────────────────────┤
│ I 层: 为什么多层沙箱                                              │
│       "每层针对不同攻击面，无单点失效"                             │
├─────────────────────────────────────────────────────────────────┤
│ M 层: 如何实现                                                   │
│       "OS Sandbox + Network Proxy + ExecPolicy + Process Hardening" │
└─────────────────────────────────────────────────────────────────┘
```

### 完整的沙箱层次

```
┌─────────────────────────────────────────────────────────────────┐
│                    Complete Sandbox Architecture                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Desktop Shell 层 (壳的职责):                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Layer 0: Renderer Isolation                             │   │
│  │  - contextIsolation: true                                │   │
│  │  - nodeIntegration: false                                │   │
│  │  - Preload ACL                                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  codex-rs 层 (引擎的职责):                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Layer 1: OS Sandbox (Seatbelt/Landlock)                 │   │
│  │  Layer 2: Network Proxy (Allowlist-first)                │   │
│  │  Layer 3: Execution Policy (Starlark)                    │   │
│  │  Layer 4: Process Hardening (mlock/zeroize)              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  设计意图: 壳和引擎各自负责自己的安全边界                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 对我们项目的启示

如果我们要设计 AI Agent 的安全架构：

1. **防御深度是必须的**：不要依赖单一安全机制
2. **默认拒绝**：Allowlist-first 比 Denylist 更安全
3. **网络是独立攻击面**：OS 沙箱通常不控制网络
4. **用户体验很重要**：过于严格会导致用户绕过安全机制
5. **Approval 流程**：让用户参与决策，而不是完全自动化
6. **跨平台抽象**：不同 OS 需要不同实现，但策略应该一致
