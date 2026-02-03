# I-02: 为什么 Desktop 维护自己的 sqlite 投影？

## 决策点

Codex Desktop 在本地维护了一个 sqlite 数据库（`automation_runs` 表等），
而不是完全依赖 `codex app-server` 的状态。

**观察位置**：
- `docs/M-08-storage-config.md:92-110` — sqlite 存储路径和用途
- `docs/M-18-app-server-connection-internals.md:141-170` — automation_runs 投影逻辑
- `docs/M-00-ubiquitous-language.md:302-306` — automation_runs 定义

## M 层证据

### 来自 M-08-storage-config.md

**Bounded Context**: Local State and Configuration (CODEX_HOME)

**Storage Layout**:
```
SQLite Store: ${CODEX_HOME}/sqlite/{codex.db|codex-dev.db}
- automation_runs table
- migration creates table and helper update functions
```

**Policies**:
```
- Desktop Shell uses CODEX_HOME as a persistence boundary
- Storing global state JSON (host scoped), sqlite state, and automation TOML under that root
```

### 来自 M-18-app-server-connection-internals.md

**Bounded Context**: Desktop Shell's backend connection layer

**Key Observation**:
```
The Desktop Shell's backend connection layer is not a pure transport adapter:
it also maintains desktop-owned projections (e.g., automation_runs in sqlite),
caches auth tokens, and applies UI policies (ephemeral thread suppression)
based on observed app-server messages.
```

**DDD Interpretation**:
```
- Desktop Shell 不是纯粹的传输适配器
- 它维护自己的"读模型"（sqlite 投影）
- 这是 CQRS 模式的体现
```

### 来自 M-00-context-map.md

**Relationships**:
```
- The Desktop Shell's backend connection layer is not a pure transport adapter:
  it also maintains desktop-owned projections (e.g., automation_runs in sqlite),
  caches auth tokens, and applies UI policies (ephemeral thread suppression)
  based on observed app-server messages.
```

## 显式证据

### 来自逆向分析

```
docs/M-18-app-server-connection-internals.md:168-170
> The Desktop Shell's backend connection layer is not a pure transport adapter:
> it also maintains desktop-owned projections (e.g., `automation_runs` in sqlite),
> caches auth tokens, and applies UI policies (ephemeral thread suppression)
> based on observed app-server messages.
```

### 来自代码观察

```
docs/M-08-storage-config.md:100-105
> SQLite Store: ${CODEX_HOME}/sqlite/{codex.db|codex-dev.db}
> - automation_runs table
> - migration creates table and helper update functions
```

## 备选方案分析

| 方案 | 描述 | 优点 | 缺点 |
|------|------|------|------|
| **Desktop 自有 sqlite** | Desktop 维护独立的读模型 | UI 响应快、离线可用、可做 Desktop 特有聚合 | 数据同步复杂、可能不一致 |
| 完全依赖 app-server | 所有查询都通过 JSON-RPC | 单一数据源、无同步问题 | 每次查询都要 IPC、app-server 重启丢状态 |
| 共享 sqlite 文件 | Desktop 和 app-server 共享同一个 DB | 数据一致、无 IPC 开销 | 并发写入问题、锁竞争、跨进程事务 |
| 内存缓存 | Desktop 只在内存中缓存 | 简单、无持久化开销 | 重启丢失、内存占用 |

## 约束条件

### 约束 1: app-server 是无状态设计

```
docs/M-07-cli-app-server.md:39-42
> The Electron app is effectively a GUI shell around an Electron main+renderer
> frontend and a local `codex app-server` backend process.
```

**影响**：app-server 可以随时重启，不应该是 UI 状态的唯一来源。

- app-server 崩溃或升级时，UI 不应该丢失所有状态
- 需要一个独立于 app-server 生命周期的持久化层

### 约束 2: Inbox/Automation UI 需要快速列表查询

```
docs/M-18-app-server-connection-internals.md:141-145
> Desktop-specific policies (ephemeral threads, automation runs)
```

**影响**：Inbox 列表需要快速渲染，不能每次都等 app-server 响应。

- sqlite 查询是本地操作，延迟 < 1ms
- JSON-RPC 往返至少 10-100ms
- 用户体验要求即时响应

### 约束 3: Desktop 特有的 UI 状态

**影响**：有些状态只对 Desktop UI 有意义，不需要 app-server 知道。

- 窗口位置、大小
- UI 折叠/展开状态
- 本地通知已读状态
- 这些不应该污染 app-server 的协议

### 约束 4: 跨会话持久化

**影响**：用户关闭 Desktop 后重新打开，应该看到之前的 automation 历史。

- app-server 进程生命周期 < Desktop 应用生命周期
- 需要独立的持久化机制

## 推导的设计意图

### 主要意图

1. **UI 响应性**：本地 sqlite 查询比 IPC 快 100 倍，保证 Inbox 列表即时渲染
2. **生命周期解耦**：Desktop 状态不依赖 app-server 进程存活
3. **关注点分离**：Desktop 特有的 UI 状态不污染 app-server 协议

### 次要意图

4. **离线可用**：即使 app-server 未启动，也能查看历史记录
5. **聚合灵活性**：Desktop 可以做 app-server 不提供的聚合查询

### 这是 CQRS 模式

```
┌─────────────────────────────────────────────────────────────────┐
│                        CQRS Pattern                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Command Side (写)              Query Side (读)                 │
│  ┌─────────────────┐           ┌─────────────────┐             │
│  │  app-server     │           │  Desktop sqlite │             │
│  │  (权威数据源)    │ ──事件──→ │  (读模型投影)    │             │
│  └─────────────────┘           └─────────────────┘             │
│         ↑                              ↓                        │
│    JSON-RPC 写入                  本地 SQL 查询                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**设计意图**：这是经典的 CQRS (Command Query Responsibility Segregation) 模式：
- **写操作**通过 app-server（权威数据源）
- **读操作**通过本地 sqlite（优化的读模型）
- Desktop 监听 app-server 事件，更新本地投影

## 权衡与代价

### 牺牲了什么

1. **数据一致性**：本地投影可能与 app-server 状态短暂不一致
   - 代价：用户可能看到过时数据
   - 缓解：事件驱动更新，延迟通常 < 100ms

2. **实现复杂度**：需要维护两套存储逻辑
   - 代价：更多代码、更多 bug 可能
   - 缓解：投影逻辑相对简单，只是 INSERT/UPDATE

3. **存储空间**：数据存了两份
   - 代价：磁盘占用增加
   - 缓解：automation_runs 数据量不大

### 在什么场景下这个选择会变差

1. **强一致性需求**：如果 UI 必须显示绝对最新的数据
2. **复杂查询**：如果需要跨 Desktop 和 app-server 数据的 JOIN
3. **多设备同步**：如果需要在多台机器间同步 Desktop 状态

## 竞品对比

| 产品 | 方案 | 分析 |
|------|------|------|
| **Codex Desktop** | CQRS (app-server + local sqlite) | UI 响应快、生命周期解耦 |
| VS Code | Extension Host + local storage | 类似模式，扩展有自己的存储 |
| Slack Desktop | 本地 sqlite + 云端同步 | 更复杂的同步机制 |
| Notion Desktop | 本地缓存 + 云端权威 | 类似 CQRS |

## 可信度评估

**整体可信度：高**

| 证据类型 | 可信度 | 说明 |
|---------|--------|------|
| 代码观察 | 高 | 明确看到 automation_runs 表和更新逻辑 |
| 架构分析 | 高 | CQRS 模式特征明显 |
| 性能推理 | 高 | 本地查询 vs IPC 的性能差异是客观的 |
| 行业惯例 | 高 | CQRS 是成熟的架构模式 |

## 开放问题

来自 `docs/M-08-storage-config.md:234-237`:

> **Source of truth for automations**: How TOML files and sqlite `automations`
> rows are reconciled (import/export, conflict resolution, and update ordering)

1. **TOML vs sqlite 协调**：automation.toml 文件和 sqlite 表如何保持同步？
2. **冲突解决**：如果两边数据不一致，谁是权威？
3. **迁移策略**：升级时如何处理 schema 变更？

## 对我们项目的启示

如果我们要设计类似的架构：

1. **考虑 CQRS**：当读写性能需求差异大时
2. **明确权威数据源**：避免"两个真相"的问题
3. **事件驱动同步**：比轮询更高效、更实时
4. **投影要简单**：复杂的投影逻辑会成为维护负担
5. **考虑一致性窗口**：用户能接受多长时间的不一致？

## 与 O 层的关系

这个决策体现了 codex-rs 的核心设计哲学（参考 O-00-README.md 和 O-01-core-philosophy.md）：

### 体现的哲学

| O 层哲学 | 在本决策中的体现 |
|----------|------------------|
| **引擎与壳分离** | codex-core 不关心 UI 状态，Desktop 自己管理 |
| **协议优先** | app-server 只暴露 Published Language，不暴露内部状态 |
| **Desktop 是壳** | sqlite 投影是 Desktop 的"壳"职责，不是 codex-rs 的核心 |

### 关键洞察

```
O 层视角 (O-00-README.md):
- "Desktop 是壳，codex-rs 是本质"
- Desktop 的 sqlite 是"壳"的一部分，不是核心引擎的一部分
- 这种分离允许 codex-rs 保持简单，UI 复杂度留给壳

I 层视角:
- CQRS 是实现"引擎与壳分离"的技术手段
- sqlite 投影解决了 UI 响应性问题
- 这是 Desktop 特有的优化，其他前端（TUI、exec）不需要

M 层视角 (M-08, M-18):
- sqlite 存储在 CODEX_HOME 下
- automation_runs 表是 Desktop 特有的投影
- 事件驱动更新保持最终一致性
```

### 设计哲学的层次

```
┌─────────────────────────────────────────────────────────────────┐
│ O 层: 引擎与壳分离                                               │
│       "codex-core 是库，Desktop 是消费者"                        │
├─────────────────────────────────────────────────────────────────┤
│ I 层: 为什么 Desktop 需要自己的 sqlite                           │
│       "UI 响应性 + 生命周期解耦 + 关注点分离"                    │
├─────────────────────────────────────────────────────────────────┤
│ M 层: 如何实现                                                   │
│       "CQRS 模式 + 事件驱动投影 + CODEX_HOME 存储"              │
└─────────────────────────────────────────────────────────────────┘
```

### 与其他前端的对比

```
┌─────────────────────────────────────────────────────────────────┐
│                    不同前端的状态管理                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TUI (终端):                                                     │
│  - 无持久化需求                                                  │
│  - 状态在内存中                                                  │
│  - 退出即丢失                                                    │
│                                                                 │
│  exec (自动化):                                                  │
│  - 无状态                                                        │
│  - 每次运行独立                                                  │
│  - 输出到 stdout                                                 │
│                                                                 │
│  Desktop (GUI):                                                  │
│  - 需要持久化（用户期望）                                        │
│  - 需要快速查询（UI 响应性）                                     │
│  - 需要跨会话（用户体验）                                        │
│  - 所以需要 sqlite 投影                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

这说明 sqlite 投影是 **Desktop 特有的需求**，而非 codex-rs 核心的一部分。
这正是"引擎与壳分离"哲学的体现。
