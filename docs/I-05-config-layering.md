# I-05: 为什么采用分层配置优先级？

## 决策点

codex-rs 实现了严格的配置分层优先级：
- MDM Managed Preferences (最高)
- System Managed Config
- Session Flags (CLI 参数)
- User Config (最低)

**观察位置**：
- `codex/codex-rs/core/src/config_loader/README.md`
- `codex/codex-rs/config.md`
- `docs/M-08-storage-config.md` — 存储和配置的 DDD 分析

## M 层证据

### 来自 M-08-storage-config.md

**Bounded Context**: Local State and Configuration (CODEX_HOME persistence boundary)

**Purpose**:
```
- Define the host-local persistence boundary rooted at CODEX_HOME.
- Partition desktop-owned state into distinct persistence mechanisms:
  - JSON key/value global state (host-scoped),
  - SQLite database (structured operational state),
  - File-backed automation definitions (TOML).
```

**Policies**:
```
- Partitioning policy for global state: non-local host ids map to a hashed filename variant.
- Environment policy for sqlite DB name: build flavor / NODE_ENV chooses codex.db vs codex-dev.db.
- Dual persistence policy for automations: automation definitions exist as TOML in addition to DB rows.
```

**DDD Interpretation**:
```
- CODEX_HOME 是 Desktop 持久化的边界
- 配置分层是在这个边界内实现的
- 不同层的配置有不同的持久化机制
```

### 来自 codex-rs 源码

**配置加载器设计**:
```
codex/codex-rs/core/src/config_loader/README.md
> Configuration is loaded from multiple sources with clear precedence.
> Each layer can be disabled with a reason, and the system tracks
> origins for each config key.
```

## 显式证据

### 来自 codex-rs 源码

```
codex/codex-rs/core/src/config_loader/README.md
> Configuration is loaded from multiple sources with clear precedence.
> Each layer can be disabled with a reason, and the system tracks
> origins for each config key.
```

### 配置层次

```
┌─────────────────────────────────────────────────────────────────┐
│                    Configuration Precedence                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  优先级 (高 → 低):                                               │
│                                                                 │
│  1. MDM Managed Preferences (macOS)                             │
│     └─ 来源: com.openai.codex.plist                             │
│     └─ 特点: 用户不可覆盖，企业强制                              │
│                                                                 │
│  2. System Managed Config                                        │
│     └─ 来源: /etc/codex/managed_config.toml                     │
│     └─ 特点: 系统管理员设置，用户不可覆盖                        │
│                                                                 │
│  3. Session Flags                                                │
│     └─ 来源: CLI 参数 (--sandbox, --model, etc.)                │
│     └─ 特点: 临时覆盖，仅当前会话有效                            │
│                                                                 │
│  4. User Config                                                  │
│     └─ 来源: ~/.codex/config.toml                               │
│     └─ 特点: 用户偏好，可被上层覆盖                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 备选方案分析

| 方案 | 描述 | 优点 | 缺点 |
|------|------|------|------|
| **分层优先级 (当前)** | 多层配置，高层覆盖低层 | 企业管控、灵活性、可追溯 | 复杂、调试困难 |
| 单一配置文件 | 只有 ~/.codex/config.toml | 简单、直观 | 无法企业管控 |
| 环境变量优先 | 环境变量覆盖一切 | 容器友好 | 不适合桌面应用 |
| 数据库存储 | 配置存在 sqlite 中 | 可查询、可版本化 | 不透明、难编辑 |

## 约束条件

### 约束 1: 企业部署需求

```
企业场景:
- IT 部门需要强制某些安全策略
- 用户不应该能绕过企业策略
- 需要支持 MDM (Mobile Device Management)
```

**影响**：必须有"不可覆盖"的配置层。

### 约束 2: 开发者灵活性

```
开发者场景:
- 需要临时切换模型测试
- 需要临时禁用沙箱调试
- 不想永久修改配置
```

**影响**：必须有"临时覆盖"的机制（Session Flags）。

### 约束 3: 可审计性

```
安全审计场景:
- 需要知道某个配置来自哪里
- 需要知道为什么某个用户配置被忽略
- 需要追踪配置变更历史
```

**影响**：必须追踪每个配置项的来源（origin tracking）。

### 约束 4: macOS 生态整合

```
macOS 企业管理:
- 使用 MDM 分发配置
- 使用 Managed Preferences (plist)
- 这是 macOS 的标准企业管理方式
```

**影响**：必须支持 MDM Managed Preferences。

## 推导的设计意图

### 主要意图

1. **企业就绪 (Enterprise Ready)**：支持 IT 部门强制安全策略
2. **开发者友好**：允许临时覆盖进行调试
3. **可追溯性**：每个配置项都知道来自哪里

### 次要意图

4. **平台原生**：使用 macOS 原生的 MDM 机制
5. **渐进式采用**：从个人用户到企业部署的平滑过渡

### 配置来源追踪

```
┌─────────────────────────────────────────────────────────────────┐
│                    Origin Tracking Example                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  配置项: sandbox_mode = "read-only"                              │
│                                                                 │
│  可能的来源:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ {                                                       │   │
│  │   "key": "sandbox_mode",                                │   │
│  │   "value": "read-only",                                 │   │
│  │   "origin": "mdm",                                      │   │
│  │   "reason": "Enforced by IT policy"                     │   │
│  │ }                                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  用户尝试覆盖:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ {                                                       │   │
│  │   "key": "sandbox_mode",                                │   │
│  │   "user_value": "danger-full-access",                   │   │
│  │   "effective_value": "read-only",                       │   │
│  │   "override_blocked": true,                             │   │
│  │   "blocked_by": "mdm",                                  │   │
│  │   "reason": "MDM policy prevents override"              │   │
│  │ }                                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 权衡与代价

### 牺牲了什么

1. **简单性**：四层配置比单一文件复杂得多
   - 代价：用户需要理解优先级
   - 缓解：大多数用户只用 ~/.codex/config.toml

2. **调试难度**：配置来源不直观
   - 代价：需要工具查看有效配置
   - 缓解：origin tracking 提供可追溯性

3. **跨平台一致性**：MDM 是 macOS 特有的
   - 代价：Windows/Linux 没有等效机制
   - 缓解：System Managed Config 提供跨平台方案

### 在什么场景下这个选择会变差

1. **个人开发者**：如果只是个人使用，四层配置是过度设计
2. **容器环境**：容器通常用环境变量，不用文件配置
3. **快速原型**：配置系统增加了启动复杂度

## 竞品对比

| 产品 | 配置策略 | 分析 |
|------|----------|------|
| **Codex** | 四层优先级 + origin tracking | 最完整的企业支持 |
| VS Code | settings.json + 工作区设置 | 两层，无企业管控 |
| JetBrains | IDE 设置 + 项目设置 | 两层，有企业版 |
| Cursor | 类似 VS Code | 继承 VS Code 模型 |

**观察**：Codex 的配置系统是为企业部署设计的，比大多数开发工具更完善。

## 可信度评估

**整体可信度：高**

| 证据类型 | 可信度 | 说明 |
|---------|--------|------|
| 显式文档 | 高 | config_loader README 详细说明 |
| 代码实现 | 高 | 四层加载逻辑清晰 |
| 企业需求 | 高 | MDM 支持是明确的企业功能 |
| 行业惯例 | 中 | 企业软件常见模式 |

## 开放问题

1. **Windows 企业管理**：Windows 上如何实现类似 MDM 的功能？
2. **配置冲突**：如果 MDM 和 System Managed 冲突怎么办？
3. **配置迁移**：升级时如何处理配置 schema 变更？

## 与 O 层的关系

这个决策体现了 codex-rs 的核心设计哲学（参考 O-01-core-philosophy.md）：

### 体现的哲学

| O 层哲学 | 在本决策中的体现 |
|----------|------------------|
| **引擎与壳分离** | 配置加载是引擎职责，UI 呈现是壳职责 |
| **协议优先** | 配置层次是 Published Language 的一部分 |
| **可组合工具** | 不同配置源可以组合，高层覆盖低层 |

### 关键洞察

```
O 层视角 (O-01-core-philosophy.md):
- codex-rs 的配置系统是核心引擎的一部分
- 配置优先级是"协议"的一部分，所有前端都遵守
- 企业就绪是设计目标，不是事后添加

I 层视角:
- 分层配置是实现"企业就绪"的技术手段
- Origin tracking 是实现"可审计性"的机制
- MDM 支持是 macOS 平台原生集成

M 层视角 (M-08):
- CODEX_HOME 是配置持久化的边界
- 不同层的配置有不同的存储位置
- 配置来源追踪贯穿整个系统
```

### 设计哲学的层次

```
┌─────────────────────────────────────────────────────────────────┐
│ O 层: 企业就绪 + 可审计性                                         │
│       "从个人用户到企业部署的平滑过渡"                             │
├─────────────────────────────────────────────────────────────────┤
│ I 层: 为什么分层配置                                              │
│       "企业管控 + 开发者灵活性 + 可追溯性"                        │
├─────────────────────────────────────────────────────────────────┤
│ M 层: 如何实现                                                   │
│       "MDM → System → Session → User + origin tracking"         │
└─────────────────────────────────────────────────────────────────┘
```

### 配置与安全的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                    Config and Security Relationship              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  企业安全场景:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  MDM Policy: sandbox_mode = "read-only"                  │   │
│  │  ↓                                                       │   │
│  │  用户尝试: sandbox_mode = "danger-full-access"           │   │
│  │  ↓                                                       │   │
│  │  结果: 被 MDM 层阻止，记录审计日志                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  这与 O 层的"沙箱默认"哲学一致:                                  │
│  - 企业可以强制安全策略                                         │
│  - 用户无法绕过企业策略                                         │
│  - 所有覆盖尝试都被记录                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 对我们项目的启示

如果我们要设计配置系统：

1. **考虑企业场景**：即使现在不需要，预留企业管控接口
2. **追踪来源**：每个配置项都应该知道来自哪里
3. **允许临时覆盖**：开发者需要调试的灵活性
4. **平台原生**：使用平台原生的企业管理机制
5. **文档化优先级**：让用户理解配置如何生效
