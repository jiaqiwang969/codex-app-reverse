# I-03: 为什么采用严格的 Renderer 隔离？

## 决策点

Codex Desktop 采用了严格的 Electron 安全配置：
- `contextIsolation: true`
- `nodeIntegration: false`
- 所有能力通过 preload bridge 显式暴露

**观察位置**：
- `docs/M-05-preload-ipc.md:64-84` — preload 桥接机制
- `docs/M-06-webview-renderer.md:33` — Renderer 约束说明
- `docs/M-00-ubiquitous-language.md:476-484` — contextIsolation 定义

## M 层证据

### 来自 M-05-preload-ipc.md

**Bounded Context**: Renderer Bridge (Preload / ACL)

**Purpose**:
```
- The privilege boundary and translation layer between renderer UI and the Desktop Shell.
- Primary artifacts: codex_app_asar/.vite/build/preload.js and the BrowserWindow webPreferences
  that load it.
```

**Policies**:
```
- contextIsolation: true — Renderer 代码与 preload 代码在不同的 JavaScript 上下文中运行
- nodeIntegration: false — Renderer 无法直接访问 Node.js API
- 所有能力通过 contextBridge 显式暴露
```

### 来自 M-06-webview-renderer.md

**Bounded Context**: Renderer UI (Webview Client)

**Constraints**:
```
- Consume curated local platform API via Renderer Bridge (preload/ACL)
  rather than accessing Electron/Node APIs directly
- Renderer UI is further constrained by a CSP that allowlists direct connections
  to https://ab.chatgpt.com (feature flags/experimentation)
```

### 来自 M-00-context-map.md

**Relationships**:
```
- The Desktop Shell injects the Renderer Bridge (preload) into renderer contexts and relies on it
  as an anti-corruption layer to expose a narrow renderer-facing API while keeping Electron/Node
  APIs out of the renderer.
```

**DDD Interpretation**:
```
- Preload 是 Anti-Corruption Layer (ACL)
- 它保护 Desktop Shell 不被 Renderer 的潜在恶意代码影响
- 同时保护 Renderer 不需要知道 Electron/Node 的复杂性
```

## 显式证据

### 来自逆向分析

```
docs/M-05-preload-ipc.md:64-66
> contextIsolation: true in BrowserWindow webPreferences
> nodeIntegration: false in BrowserWindow webPreferences
```

```
docs/M-06-webview-renderer.md:33
> Consume curated local platform API via Renderer Bridge (preload/ACL)
> rather than accessing Electron/Node APIs directly
```

### 来自代码观察

```
codex_app_asar/.vite/build/main.js:552
> webPreferences: { contextIsolation: true, nodeIntegration: false, preload: ... }
```

## 备选方案分析

| 方案 | 描述 | 优点 | 缺点 |
|------|------|------|------|
| **严格隔离 (当前)** | Renderer 无 Node 访问，通过 bridge 调用 | 安全、可审计、最小权限 | 开发复杂、每个能力需显式桥接 |
| 开放 nodeIntegration | Renderer 直接访问 Node API | 开发简单、功能强大 | XSS = 完整系统访问、灾难性风险 |
| 部分隔离 | 某些 API 直接暴露 | 平衡安全和便利 | 边界模糊、容易出错 |
| Web Worker 隔离 | 敏感操作在 Worker 中 | 额外隔离层 | 复杂、通信开销 |

## 约束条件

### 约束 1: 处理不可信内容

```
Codex 的核心功能是处理：
- 用户代码（可能包含恶意内容）
- AI 生成的内容（可能被注入攻击）
- 外部文件预览（可能包含 XSS payload）
```

**影响**：Renderer 会渲染不可信内容，任何 XSS 漏洞都可能被利用。

### 约束 2: AI 输出的不可预测性

**影响**：AI 可能生成包含 `<script>` 或其他危险内容的输出。

- 即使有 sanitization，也可能有绕过
- 防御深度要求：即使 XSS 成功，也不能访问系统

### 约束 3: Electron 的历史教训

**影响**：Electron 应用的安全漏洞历史表明 nodeIntegration 是高风险的。

- 2018-2020 年多个 Electron 应用因 nodeIntegration 被攻破
- VS Code、Slack、Discord 都采用了严格隔离
- 这是行业最佳实践

### 约束 4: 企业合规需求

```
codex/codex-rs/app-server/README.md:57-59
> clientInfo.name is used to identify the client for the OpenAI Compliance
> Logs Platform. If you are developing a new Codex integration that is
> intended for enterprise use...
```

**影响**：企业客户对安全有更高要求。

## 推导的设计意图

### 主要意图

1. **最小权限原则**：Renderer 只能访问显式授权的能力
2. **防御深度**：即使 XSS 成功，攻击者也无法访问文件系统或执行命令
3. **可审计性**：所有跨边界调用都通过 preload bridge，便于安全审计

### 次要意图

4. **符合行业标准**：与 VS Code、Slack 等成熟应用保持一致
5. **企业就绪**：满足企业安全合规要求

### 安全边界模型

```
┌─────────────────────────────────────────────────────────────────┐
│                     Security Boundary Model                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Renderer (不可信)                      │   │
│  │  - 渲染 AI 输出                                          │   │
│  │  - 渲染用户代码                                          │   │
│  │  - 可能被 XSS 攻击                                       │   │
│  │  - 无 Node/Electron API 访问                             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                    contextBridge (审计点)                       │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Preload (受控)                         │   │
│  │  - 暴露 electronBridge API                               │   │
│  │  - 验证参数                                              │   │
│  │  - 转发到 Main Process                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                         IPC (验证点)                            │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Main Process (可信)                    │   │
│  │  - isTrustedIpcSender 验证                               │   │
│  │  - 执行特权操作                                          │   │
│  │  - 访问文件系统                                          │   │
│  │  - 生成子进程                                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 攻击场景分析

| 攻击场景 | 无隔离 | 有隔离 |
|---------|--------|--------|
| XSS 注入 | 完整系统访问 | 仅限 Renderer 沙箱 |
| AI 输出注入 | 可执行任意命令 | 无法访问 Node API |
| 恶意代码预览 | 可读取文件系统 | 仅限显式暴露的 API |
| 供应链攻击 | npm 包可访问系统 | npm 包受限于 Renderer |

## 权衡与代价

### 牺牲了什么

1. **开发便利性**：每个能力都需要显式桥接
   - 代价：更多样板代码、更长的开发周期
   - 缓解：一次性投入，长期收益

2. **功能灵活性**：Renderer 不能直接使用 Node 生态
   - 代价：某些 npm 包无法在 Renderer 中使用
   - 缓解：可以在 Main Process 中使用，通过 IPC 暴露

3. **调试复杂度**：跨进程调试更困难
   - 代价：需要同时调试 Renderer 和 Main Process
   - 缓解：良好的日志和错误处理

### 在什么场景下这个选择会变差

1. **快速原型**：如果只是做 demo，严格隔离会拖慢速度
2. **完全可信内容**：如果 Renderer 只显示可信内容，隔离是过度设计
3. **性能敏感**：IPC 有一定开销，高频调用可能成为瓶颈

## 竞品对比

| 产品 | 隔离策略 | 分析 |
|------|----------|------|
| **Codex Desktop** | 严格隔离 | 处理 AI 输出，必须防御 |
| VS Code | 严格隔离 | 处理用户代码，同样需要防御 |
| Slack | 严格隔离 | 处理用户消息，防止 XSS |
| Discord | 严格隔离 | 处理用户消息，防止 XSS |
| 早期 Atom | 开放 nodeIntegration | 已被多次攻破，已停止维护 |

**观察**：所有成熟的 Electron 应用都采用了严格隔离，这是行业共识。

## 可信度评估

**整体可信度：高**

| 证据类型 | 可信度 | 说明 |
|---------|--------|------|
| 代码配置 | 高 | 明确看到 contextIsolation: true |
| 安全推理 | 高 | AI 输出是不可信内容，必须隔离 |
| 行业惯例 | 高 | VS Code/Slack/Discord 都这样做 |
| 历史教训 | 高 | 多个 Electron 应用因此被攻破 |

## 开放问题

1. **preload bridge 的完整性**：是否所有暴露的 API 都经过安全审计？
2. **CSP 配置**：Content Security Policy 是否足够严格？
3. **第三方依赖**：Renderer 中的 npm 依赖是否可能绕过隔离？

## 与 O 层的关系

这个决策体现了 codex-rs 的多个核心设计哲学（参考 O-01-core-philosophy.md）：

### 体现的哲学

| O 层哲学 | 在本决策中的体现 |
|----------|------------------|
| **沙箱默认** | Renderer 默认无 Node 访问，必须显式授权 |
| **防御深度** | 即使 XSS 成功，也无法访问系统 |
| **引擎与壳分离** | 安全边界在 Desktop Shell 层实现，不污染 codex-core |

### 关键洞察

```
O 层视角 (O-01-core-philosophy.md):
- "沙箱默认" — 不信任任何输入，包括 AI 输出
- "防御深度" — 多层防护，无单点失效
- Renderer 隔离是 Desktop Shell 的职责，不是 codex-core 的职责

I 层视角:
- contextIsolation 是实现"沙箱默认"的技术手段
- Preload bridge 是实现"最小权限"的机制
- 这是 Electron 应用的行业最佳实践

M 层视角 (M-05, M-06):
- Preload 是 Anti-Corruption Layer (ACL)
- contextBridge 是审计点
- isTrustedIpcSender 是验证点
```

### 设计哲学的层次

```
┌─────────────────────────────────────────────────────────────────┐
│ O 层: 沙箱默认 + 防御深度                                         │
│       "不信任任何输入，多层防护"                                   │
├─────────────────────────────────────────────────────────────────┤
│ I 层: 为什么严格隔离 Renderer                                     │
│       "AI 输出不可信 + XSS 风险 + 行业最佳实践"                   │
├─────────────────────────────────────────────────────────────────┤
│ M 层: 如何实现                                                   │
│       "contextIsolation + nodeIntegration:false + preload ACL"  │
└─────────────────────────────────────────────────────────────────┘
```

### 与 codex-rs 沙箱的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                    多层沙箱架构                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  层级 1: Renderer 沙箱 (Desktop Shell 职责)                      │
│  ├── contextIsolation: true                                     │
│  ├── nodeIntegration: false                                     │
│  └── 防护: XSS 攻击无法访问 Node API                             │
│                                                                 │
│  层级 2: Main Process 验证 (Desktop Shell 职责)                  │
│  ├── isTrustedIpcSender 检查                                    │
│  └── 防护: 恶意 IPC 消息被拒绝                                   │
│                                                                 │
│  层级 3: codex-core 沙箱 (codex-rs 职责)                         │
│  ├── Landlock (Linux)                                           │
│  ├── Seatbelt (macOS)                                           │
│  └── 防护: 即使代码执行，也受限于沙箱策略                         │
│                                                                 │
│  层级 4: 网络沙箱 (codex-rs 职责)                                │
│  ├── Allowlist-first 策略                                       │
│  └── 防护: 恶意代码无法外联                                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**设计意图**：Renderer 隔离是 Desktop Shell 的第一道防线，与 codex-rs 的沙箱形成互补。
即使攻击者突破了 Renderer 隔离，还有 Main Process 验证和 codex-core 沙箱作为后续防线。

## 对我们项目的启示

如果我们要设计 Electron 应用：

1. **默认严格隔离**：除非有充分理由，否则始终使用 contextIsolation
2. **最小暴露原则**：只暴露必要的 API，每个 API 都要审计
3. **假设 Renderer 会被攻破**：设计时假设 XSS 会发生
4. **参考成熟应用**：VS Code 的安全模型是很好的参考
5. **定期安全审计**：preload bridge 是关键攻击面
