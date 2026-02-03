# O-03: 可扩展性模型分析

## 核心洞察

**codex-rs 的可扩展性不是"插件系统"，而是"trait 边界"。**

## 扩展点全景图

```
┌─────────────────────────────────────────────────────────────────┐
│                    Extensibility Landscape                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  codex-core                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │   │
│  │  │ToolHandler  │  │ModelProvider│  │ SandboxMgr  │     │   │
│  │  │   trait     │  │    trait    │  │   trait     │     │   │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘     │   │
│  │         │                │                │             │   │
│  │  ┌──────┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐     │   │
│  │  │ shell       │  │ OpenAI      │  │ Seatbelt    │     │   │
│  │  │ apply_patch │  │ OpenRouter  │  │ Landlock    │     │   │
│  │  │ read_file   │  │ Ollama      │  │ Windows ACL │     │   │
│  │  │ MCP tools   │  │ LMStudio    │  │ (External)  │     │   │
│  │  │ Skills      │  │ ...         │  │             │     │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘     │   │
│  │                                                         │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │   │
│  │  │ AuthProvider│  │ Transport   │  │ ConfigLoader│     │   │
│  │  │   trait     │  │   trait     │  │   trait     │     │   │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘     │   │
│  │         │                │                │             │   │
│  │  ┌──────┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐     │   │
│  │  │ API Key     │  │ Reqwest     │  │ TOML        │     │   │
│  │  │ ChatGPT OAuth│ │ (可替换)    │  │ MDM         │     │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘     │   │
│  │                                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 扩展点 1: ToolHandler

```rust
// 来自 codex-rs/core/src/tools/
pub trait ToolHandler: Send + Sync {
    /// 这个工具是否会修改系统状态？
    /// 如果是，需要用户审批
    fn is_mutating(&self) -> bool;

    /// 执行工具调用
    async fn handle(
        &self,
        call: ToolCall,
        context: &TurnContext,
    ) -> Result<ToolOutput>;
}
```

### 内置工具

| 工具 | is_mutating | 描述 |
|------|-------------|------|
| `shell` | **true** | 执行 shell 命令 |
| `apply_patch` | **true** | 应用代码补丁 |
| `read_file` | false | 读取文件内容 |
| `grep_files` | false | 搜索文件内容 |
| `list_dir` | false | 列出目录内容 |
| `view_image` | false | 查看图片 |

### 扩展机制

```
┌─────────────────────────────────────────────────────────────────┐
│                    Tool Extension Mechanisms                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. MCP Tools (动态)                                             │
│     ┌─────────────┐     ┌─────────────┐                        │
│     │ MCP Server  │────▶│ToolHandler  │                        │
│     │ (外部进程)  │     │ (代理)      │                        │
│     └─────────────┘     └─────────────┘                        │
│     - 通过 config.toml 配置                                     │
│     - 运行时动态加载                                            │
│     - 支持 OAuth 认证                                           │
│                                                                 │
│  2. Skills (用户定义)                                            │
│     ┌─────────────┐     ┌─────────────┐                        │
│     │ SKILL.md    │────▶│ToolHandler  │                        │
│     │ (Markdown)  │     │ (解释器)    │                        │
│     └─────────────┘     └─────────────┘                        │
│     - 放在 .codex/skills/ 或 $CODEX_HOME/skills/               │
│     - 声明式定义                                                │
│     - 可以依赖 MCP 服务器                                       │
│                                                                 │
│  3. 自定义 ToolHandler (编译时)                                  │
│     - 实现 ToolHandler trait                                    │
│     - 注册到 ToolRegistry                                       │
│     - 需要重新编译                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 扩展点 2: Model Provider

```rust
// 来自 codex-rs/core/src/models_manager/
pub struct ModelProviderInfo {
    pub name: String,           // "openai", "ollama", etc.
    pub base_url: String,       // API endpoint
    pub api_key_env: String,    // 环境变量名
    pub supports_streaming: bool,
    pub supports_tools: bool,
    // ...
}
```

### 支持的 Provider

| Provider | 特点 | 配置方式 |
|----------|------|----------|
| **OpenAI** | 默认、全功能 | OPENAI_API_KEY |
| **OpenRouter** | 多模型聚合 | OPENROUTER_API_KEY |
| **Ollama** | 本地运行 | 无需 API Key |
| **LMStudio** | 本地运行 | 无需 API Key |
| **Azure OpenAI** | 企业版 | AZURE_OPENAI_* |

### 扩展方式

```toml
# config.toml
[model_provider]
name = "custom"
base_url = "https://my-llm.example.com/v1"
api_key_env = "MY_LLM_API_KEY"
```

## 扩展点 3: Sandbox

```rust
// 来自 codex-rs/core/src/sandboxing/
pub trait SandboxManager: Send + Sync {
    /// 在沙箱中执行命令
    async fn execute(
        &self,
        command: &str,
        policy: SandboxPolicy,
    ) -> Result<Output>;
}
```

### 平台实现

| 平台 | 实现 | 能力 |
|------|------|------|
| **macOS** | Seatbelt (sandbox-exec) | 文件系统、网络、IPC |
| **Linux** | Landlock + bwrap | 文件系统、网络 |
| **Windows** | Restricted Token + ACL | 文件系统 |

### 扩展方式

```
SandboxPolicy::ExternalSandbox
- 使用外部沙箱（如 Docker、Firecracker）
- codex-rs 不管理沙箱，只调用
- 适合已有隔离环境
```

## 扩展点 4: Authentication

```rust
// 来自 codex-rs/core/src/auth.rs
pub enum CodexAuth {
    ApiKey(String),
    ChatGPT {
        access_token: String,
        refresh_token: Option<String>,
    },
}

pub trait ExternalAuthRefresher: Send + Sync {
    async fn refresh(&self) -> Result<CodexAuth>;
}
```

### 认证流程

```
┌─────────────────────────────────────────────────────────────────┐
│                    Authentication Flow                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  API Key 模式:                                                   │
│  环境变量 ──▶ CodexAuth::ApiKey ──▶ HTTP Header                 │
│                                                                 │
│  ChatGPT OAuth 模式:                                             │
│  Browser ──▶ OAuth Flow ──▶ CodexAuth::ChatGPT                  │
│                    │                                            │
│                    ▼                                            │
│              ExternalAuthRefresher (Desktop 实现)               │
│                    │                                            │
│                    ▼                                            │
│              Token Refresh ──▶ 更新 CodexAuth                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 扩展点 5: Configuration

```
┌─────────────────────────────────────────────────────────────────┐
│                    Configuration Layers                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  优先级 (高 → 低):                                               │
│                                                                 │
│  1. MDM Managed Preferences (macOS)                             │
│     - 企业管理                                                   │
│     - 用户不可覆盖                                               │
│                                                                 │
│  2. System Managed Config                                        │
│     - /etc/codex/managed_config.toml                            │
│     - 系统管理员设置                                             │
│                                                                 │
│  3. Session Flags                                                │
│     - CLI 参数 (--sandbox, --model, etc.)                       │
│     - 临时覆盖                                                   │
│                                                                 │
│  4. User Config                                                  │
│     - ~/.codex/config.toml                                      │
│     - 用户偏好                                                   │
│                                                                 │
│  来自 config_loader/README.md:                                   │
│  > Each layer can be disabled with a reason, and the system     │
│  > tracks origins for each config key.                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 扩展点 6: Transport

```rust
// 来自 codex-rs/codex-client/src/transport.rs
pub trait HttpTransport: Send + Sync {
    async fn execute(&self, request: Request) -> Result<Response>;
    async fn stream(&self, request: Request) -> Result<EventStream>;
}
```

### 默认实现

- `ReqwestTransport`: 基于 reqwest 的 HTTP 客户端
- 支持 Zstd 压缩
- 支持代理

### 扩展场景

- 自定义重试逻辑
- 自定义日志/监控
- 自定义代理

## 可扩展性设计原则

### 原则 1: Trait 边界而非插件

```
传统插件系统:
┌─────────────┐     ┌─────────────┐
│    Core     │────▶│  Plugin API │────▶ 动态加载 .so/.dll
└─────────────┘     └─────────────┘

codex-rs:
┌─────────────┐     ┌─────────────┐
│    Core     │────▶│   Trait     │────▶ 编译时实现
└─────────────┘     └─────────────┘
                          │
                          ▼
                    MCP/Skills (运行时扩展)
```

**优点**：
- 类型安全
- 编译时检查
- 无 ABI 兼容问题

### 原则 2: 运行时扩展通过协议

```
MCP 扩展:
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ codex-core  │────▶│ MCP Client  │────▶│ MCP Server  │
└─────────────┘     └─────────────┘     └─────────────┘
                    (JSON-RPC over stdio)

Skills 扩展:
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ codex-core  │────▶│SkillsManager│────▶│  SKILL.md   │
└─────────────┘     └─────────────┘     └─────────────┘
                    (Markdown 解析)
```

**优点**：
- 语言无关
- 进程隔离
- 热加载

### 原则 3: 默认实现 + 可替换

```rust
// 伪代码
impl Default for ModelsManager {
    fn default() -> Self {
        Self::with_provider(OpenAIProvider::default())
    }
}

// 可替换
let manager = ModelsManager::with_provider(OllamaProvider::new());
```

## 对 Desktop 的启示

Desktop 利用了以下扩展点：

| 扩展点 | Desktop 如何使用 |
|--------|------------------|
| ToolHandler | 通过 MCP 添加工具 |
| ModelProvider | 通过 config 切换模型 |
| Sandbox | 使用默认实现 |
| Auth | 实现 ExternalAuthRefresher |
| Config | 通过 app-server 读写 |
| Transport | 使用默认实现 |

**Desktop 的扩展贡献**：
- OAuth 认证流程（浏览器集成）
- MCP 服务器管理 UI
- Skills 安装/管理 UI
