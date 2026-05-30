# WeChatBot Project Architecture

## 📋 项目概述

这是一个**多语言 SDK 项目**，为 WeChat iLink Bot API 提供了统一的包装器，支持 **Node.js、Python、Go 和 Rust** 四种编程语言。项目还包含一个 **Pi 扩展**，用于桥接 WeChat 与 Pi AI 编程助手。

**核心概念**: 扫描二维码连接后，使用你偏好的编程语言通过一致的 API 接收/发送消息。

---

## 🏗️ 整体架构图

```mermaid
graph TB
    subgraph "Your Application"
        A[Bot Code]
    end

    subgraph "WeChatBot Client"
        B[WeChatBot Class]
        C[Event Emitter]
        D[Context Store]
    end

    subgraph "Core Services"
        E[Poller]
        F[Sender]
        G[Typing Service]
        H[Media Handler]
        I[Authenticator]
    end

    subgraph "Protocol Layer"
        J[ILink API Client]
    end

    subgraph "Storage"
        K[Credential Store]
    end

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    B --> G
    B --> H
    B --> I
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K
    K -->|~/.wechatbot/| B
    
    style A fill:#e1f5ff
    style B fill:#fff3e0
    style J fill:#f3e5f5
    style K fill:#e8f5e9
```

---

## 📁 项目结构

```
wechatbot/
├── nodejs/              # Node.js SDK (TypeScript)
│   ├── src/             # 11 个核心模块
│   ├── tests/           # 69 个单元测试
│   ├── examples/        # 4 个示例机器人
│   └── package.json     # @wechatbot/wechatbot v2.1.1
│
├── python/              # Python SDK (async/aiohttp)
│   ├── wechatbot/       # 6 个模块
│   ├── tests/           # 2 个测试文件
│   ├── examples/
│   └── pyproject.toml   # wechatbot-sdk v0.2.1 (PyPI)
│
├── golang/              # Go SDK (纯标准库)
│   ├── bot.go           # 主要 Bot 客户端
│   ├── types.go         # 类型定义
│   ├── internal/        # protocol, auth, crypto
│   └── examples/
│
├── rust/                # Rust SDK (tokio + reqwest)
│   ├── src/             # 6 个模块
│   ├── examples/
│   └── Cargo.toml       # wechatbot v0.3.2 (crates.io)
│
├── pi-agent/            # Pi 扩展 (WeChat ↔ Pi 桥接)
│   ├── src/             # index.ts (扩展逻辑)
│   └── package.json     # @wechatbot/pi-agent v0.1.3
│
├── docs/
│   ├── protocol.md      # iLink API 规范
│   └── architecture.md  # 架构设计与 SDK 对比
│
└── README.md            # 主文档
```

---

## 🔄 核心组件交互图

```mermaid
sequenceDiagram
    participant App as Bot Application
    participant Bot as WeChatBot Client
    participant Poller as Poller
    participant Sender as Sender
    participant Media as Media Handler
    participant Auth as Authenticator
    participant API as iLink API
    participant Store as Credential Store

    App->>Auth: login()
    Auth->>API: scanQRCode()
    API-->>Auth: QR Data
    Auth-->>App: Display QR Code
    App->>Auth: QR Scanned
    Auth->>API: loginByQR()
    API-->>Auth: Credentials
    Auth->>Store: Save Credentials
    Auth-->>Bot: WeChatBot instance
    
    Note over Bot: Start Polling
    Bot->>Poller: startPolling()
    loop Every 30 seconds
        Poller->>API: getUpdates()
        API-->>Poller: New Messages
        Poller->>Bot: emit('message')
    end

    App->>Bot: reply(message)
    Bot->>Sender: prepareMessage()
    Bot->>Media: encryptMedia()
    Sender->>API: sendText/sendMedia()
    API-->>Sender: Success
    
    Bot->>Bot: Check Auth Status
    alt Session Expired
        Bot->>Auth: Auto-relogin
        Auth->>Store: Load Credentials
        Auth->>API: loginByCreds()
    end
```

---

## 📦 SDK 模块详解

### Node.js SDK (TypeScript)

```mermaid
graph LR
    subgraph "Public API"
        A[WeChatBot]
    end

    subgraph "Core"
        B[Client]
        C[Events]
        D[Errors]
    end

    subgraph "Services"
        E[Auth]
        F[Message]
        G[Media]
        H[Transport]
    end

    subgraph "Middleware"
        I[Logging]
        J[Rate Limit]
        K[Filter]
        L[Type Guard]
    end

    subgraph "Storage"
        M[FileStorage]
        N[MemoryStorage]
    end

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    B --> G
    B --> H
    A -.-> I
    A -.-> J
    A -.-> K
    A -.-> L
    B -.-> M
    B -.-> N

    style A fill:#ffcc80
    style B fill:#fff
    style E fill:#c8e6c9
```

**核心模块**:
- `core/client.ts` - WeChatBot 主类，编排登录、轮询、回复
- `core/events.ts` - 带 BotEventMap 的类型化事件发射器
- `core/errors.ts` - 6 种类型错误类 (ApiError, AuthError 等)
- `auth/` - QR 登录流程 + 凭证持久化 (~/.wechatbot/)
- `messaging/` - Poller, Sender, TypingService, ContextStore
- `media/` - AES-128-ECB 加密，CDN 上传/下载，MIME 检测，SILK→WAV
- `middleware/` - Express 风格引擎 + 4 个内置中间件
- `message/` - Parser (WireMessage→IncomingMessage), Builder (流畅 API)
- `storage/` - FileStorage, MemoryStorage, Storage 接口（可插拔）
- `logger/` - 结构化日志（带传输器）
- `transport/http.ts` - 带重试 + 超时的 HTTP 客户端
- `protocol/` - 原始 iLink API 调用 + 协议类型

---

### Python SDK

```mermaid
graph TB
    A[WeChatBot Client]
    B[Protocol]
    C[Auth]
    D[Types]
    E[Errors]
    F[Crypto]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    
    style A fill:#ffe0b2
    style B fill:#e1bee7
    style C fill:#c8e6c9
```

**核心模块**:
- `client.py` - WeChatBot 类（登录、启动、回复、发送、下载）
- `protocol.py` - iLink HTTP 调用
- `auth.py` - QR 登录 + 凭证持久化
- `types.py` - 所有协议/用户类型的 dataclasses
- `errors.py` - 错误层次结构 (WeChatBotError, ApiError 等)
- `crypto.py` - AES-128-ECB 加密/解密

---

### Go SDK

```mermaid
graph LR
    A[Bot Client]
    B[Types]
    C[Protocol API]
    D[Auth]
    E[Crypto]

    A --> B
    A --> C
    A --> D
    A --> E
    
    style A fill:#c5cae9
```

**核心模块**:
- `bot.go` - Bot 客户端（660 行：登录、运行、回复、发送、媒体）
- `types.go` - 所有公共类型 (IncomingMessage, Credentials, CDNMedia 等)
- `internal/protocol/api.go` - iLink HTTP 调用
- `internal/auth/login.go` - QR 登录 + 凭证
- `internal/crypto/aes.go` - AES-128-ECB

---

### Rust SDK

```mermaid
graph TB
    A[WeChatBot]
    B[Types]
    C[Error]
    D[Protocol]
    E[Crypto]
    F[CDN]
    G[Lib Exports]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    G --> A
    G --> B
    G --> C
    G --> D
    G --> E
    G --> F
    
    style A fill:#ffccbc
    style G fill:#b2dfdb
```

**核心模块**:
- `bot.rs` - WeChatBot 结构体（async/await, tokio）
- `types.rs` - 带 serde 派生的所有类型
- `error.rs` - thiserror 枚举用于类型化错误
- `protocol.rs` - iLink API 调用（reqwest）
- `crypto.rs` - AES-128-ECB + 密钥编码（3 种格式）
- `cdn.rs` - CDN 上传/下载
- `lib.rs` - 公共导出

---

## 🤖 Pi Agent 架构图

```mermaid
graph TB
    subgraph "Pi Platform"
        A[Pi Assistant]
    end

    subgraph "Pi Agent Extension"
        B[Command Handler]
        C[Message Handler]
        D[Response Builder]
    end

    subgraph "WeChatBot SDK"
        E[WeChatBot Client]
        F[Media Handler]
    end

    subgraph "WeChat iLink API"
        G[Message Endpoint]
    end

    A --> B
    B -->|agent_end| D
    D -->|sendResponse| E
    E --> G
    G -->|onMessage| C
    C -->|buildPiContent| D
    C -->|media| F
    F -->|decrypt| G
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style D fill:#c8e6c9
```

**Pi Agent 组件**:
- `/wechat` 命令 - 启动 WeChat 连接，显示二维码
- `agent_end` 处理器 - 向 WeChat 发送 Pi 响应（剥离 markdown）
- `onMessage` 处理器 - 转发 WeChat 消息到 Pi（文本/图像/语音/文件/视频）
- `buildPiContent()` - 将 WeChat 消息类型转换为 Pi 兼容内容
- QR 显示 - 使用 qrcode-terminal 在终端中渲染可扫描二维码

---

## 🔐 认证与凭证流程

```mermaid
sequenceDiagram
    participant App as App
    participant Bot as WeChatBot
    participant Store as Credential Store
    participant API as iLink API

    Note over App,Store: 1st Run - Manual Login
    App->>Bot: login()
    Bot->>API: scanQRCode()
    API-->>Bot: QR Code URL
    Bot-->>App: Display QR Code
    App->>Bot: User Scans QR
    Bot->>API: loginByQR(token)
    API-->>Bot: Credentials
    Bot->>Store: save(~/.wechatbot/credentials.json)
    Bot-->>App: WeChatBot instance

    Note over App,Store: Subsequent Runs - Auto Login
    App->>Bot: WeChatBot()
    Bot->>Store: loadCredentials()
    alt Credentials Valid
        Store-->>Bot: Credentials
        Bot->>API: loginByCreds()
        API-->>Bot: Success
    else Credentials Expired
        Store-->>Bot: -14 Error
        Bot->>API: scanQRCode()
        API-->>Bot: QR Code
        Bot-->>App: Prompt Manual Login
    end
```

---

## 🛠️ 设计模式

| 模式 | 实现 |
|------|------|
| **Facade** | WeChatBot 类隐藏 Poller, Sender, Media, Auth 的复杂性 |
| **Middleware** (Node.js) | Express 风格管道：`bot.use(loggingMiddleware())` |
| **Pluggable Storage** | Storage 接口：FileStorage, MemoryStorage, 或自定义 |
| **Typed Events** | EventEmitter 带 BotEventMap 用于 IntelliSense |
| **Context Token** | 每个对话自动管理，缓存于内存中 |
| **Session Recovery** | 收到 `-14`（会话过期）错误时自动重新登录 |
| **Media Crypto** | 所有 CDN 媒体使用 AES-128-ECB 加密 |
| **Text Chunking** | 在段落/行/空格处分割长消息 |
| **Auto-Routing** | 通过 MIME/扩展名检测文件类型（`.png`→image, `.mp4`→video） |

---

## 📊 跨语言对比

| 特性 | Node.js | Python | Go | Rust |
|------|---------|--------|----|  8-----|
| **运行时** | Node.js ≥22 | Python ≥3.9 | Pure stdlib | Tokio |
| **依赖** | 0 runtime deps | aiohttp, cryptography | 无 | reqwest, serde, aes |
| **并发** | Event Loop | async/await | Goroutines | async/await |
| **测试** | 69 个 Vitest | 2 pytest | bench | test |
| **加密** | AES-128-ECB | AES-128-ECB | AES-128-ECB | AES-128-ECB |
| **存储** | Pluggable | File | File | File |
| **中间件** | ✅ | ❌ | ❌ | ❌ |

---

## 🚀 部署架构

```mermaid
graph TB
    subgraph "Development"
        A1[Local Dev Machine]
        A2[Docker Container]
    end

    subgraph "Production"
        B1[Cloud Server]
        B2[Serverless]
        B3[Kubernetes]
    end

    subgraph "External Services"
        C[WeChat iLink API]
        D[CDN Storage]
        E[External Storage]
    end

    A1 -->|WeChatBot SDK| C
    A2 -->|WeChatBot SDK| C
    B1 -->|WeChatBot SDK| C
    B2 -->|WeChatBot SDK| C
    B3 -->|WeChatBot SDK| C
    
    C -->|Media| D
    C -->|Credentials| E
    
    style A1 fill:#e8f5e9
    style A2 fill:#e8f5e9
    style B1 fill:#fff3e0
    style B2 fill:#fff3e0
    style B3 fill:#fff3e0
    style C fill:#fce4ec
    style D fill:#f3e5f5
```

---

## 📝 配置文件

| 文件 | 用途 |
|------|------|
| `nodejs/package.json` | TypeScript 配置，exports（`.`, `./media`, `./middleware`, `./storage`） |
| `python/pyproject.toml` | Hatch 构建系统，依赖（aiohttp, cryptography） |
| `rust/Cargo.toml` | 依赖（reqwest, serde, tokio, aes, thiserror） |
| `pi-agent/package.json` | Pi 扩展元数据，keywords: `["pi-package"]` |
| `.github/workflows/ci.yml` | 跨平台 CI（所有 4 种语言） |

---

## 🌐 API 依赖图

```mermaid
graph LR
    subgraph "WeChat iLink API"
        A[scanQRCode]
        B[loginByQR]
        C[loginByCreds]
        D[getUpdates]
        E[sendText]
        F[sendImage]
        G[sendVoice]
        H[sendFile]
        I[sendVideo]
        J[downloadFile]
        K[uploadFile]
    end

    A --> B
    C --> B
    B --> D
    D --> E
    D --> F
    D --> G
    D --> H
    D --> I
    F --> K
    G --> K
    H --> K
    I --> K
    K --> D
    E --> J
    
    style A fill:#f8bbd0
    style B fill:#f8bbd0
    style C fill:#f8bbd0
    style D fill:#bbdefb
    style E fill:#c8e6c9
    style F fill:#c8e6c9
    style G fill:#c8e6c9
    style H fill:#c8e6c9
    style I fill:#c8e6c9
    style J fill:#fff9c4
    style K fill:#fff9c4
```

---

## 📈 性能与扩展性

- **零依赖**：Go SDK 无外部依赖，部署简单
- **最小依赖**：Node.js SDK 无运行时依赖
- **模块化导出**：Node.js 支持树摇（`import { WeChatBot } from '@wechatbot/wechatbot'` vs `import { ... } from '@wechatbot/wechatbot/media'`）
- **凭证持久化**：所有 SDK 将凭证存储在 `~/.wechatbot/` 实现自动登录
- **Pi 扩展模式**：pi-agent 作为**对等依赖**模式 — 通过 `pi install npm:@wechatbot/pi-agent` 安装并自动注册命令

---

## 🔧 CI/CD 流程

```mermaid
graph TB
    A[Push to Main]
    B[PR to Main]
    
    A --> C[CI: All Languages]
    B --> C
    
    C --> D[Node.js Test]
    C --> E[Python Test]
    C --> F[Go Test]
    C --> G[Rust Test]
    
    D --> H{All Pass?}
    E --> H
    F --> H
    G --> H
    
    H -->|Yes| I[NPM Publish]
    H -->|Yes| J[PyPI Publish]
    H -->|Yes| K[Crates Publish]
    
    I --> L[Pi Agent Publish]
    J --> L
    K --> L
    
    L --> M[GitHub Release]
    
    style A fill:#e8f5e9
    style B fill:#fff3e0
    style H fill:#c8e6c9
    style M fill:#f3e5f5
```

---

**最后更新**: 2026-05-30
