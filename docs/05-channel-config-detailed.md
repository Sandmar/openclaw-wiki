# 04 - Channel 配置详解

本文档基于 OpenClaw 版本 **2026.4.14**。

## 概述

在 OpenClaw 中，**Channel**（渠道）是指与用户交互的即时通讯平台，如 WhatsApp、Telegram、Discord 等。每个渠道都可以独立配置访问权限、媒体限制、重试策略等。

本文档详细讲解 Channel 配置的每个选项及其作用。

## 目录

- [Channels 配置结构](#structure)
- [访问策略基础](#access-policy)
  - [DM 策略](#dm-policy)
  - [群组策略](#group-policy)
  - [允许列表 allowFrom](#allow-from)
- [渠道默认配置 (defaults)](#defaults)
- [WhatsApp 配置详解](#whatsapp)
- [Telegram 配置详解](#telegram)
- [Discord 配置详解](#discord)
- [Google Chat 配置详解](#google-chat)
- [Slack 配置详解](#slack)
- [细粒度权限覆盖](#per-channel-override)
  - [群组/话题级别覆盖](#group-override)
  - [用户级别覆盖](#user-override)
- [多账户支持](#multi-account)
- [流式输出与分块](#streaming)
- [重试机制](#retry)
- [代理配置](#proxy)
- [完整配置示例](#full-example)
- [常见用例配置](#common-use-cases)

---

## Channels 配置结构 <a id="structure"></a>

Channels 配置位于 `openclaw.json` 的顶级 `channels` 节点下：

```json5
{
  channels: {
    defaults: {
      // 所有渠道共享的默认配置
      // 每个具体渠道可以覆盖这些配置
    },
    whatsapp: {
      // WhatsApp 渠道配置
    },
    telegram: {
      // Telegram 渠道配置
    },
    discord: {
      // Discord 渠道配置
    },
  },
}
```

- **defaults**：所有渠道共享的默认值，未覆盖则使用此配置
- **平台节点**：`whatsapp`、`telegram`、`discord`、`googlechat`、`slack`，每个平台一个节点

只要配置了对应的渠道并设置 `enabled: true`（默认为 `true`），OpenClaw 启动时会自动连接该渠道。

---

## 访问策略基础 <a id="access-policy"></a>

访问策略控制哪些用户可以通过该渠道与 OpenClaw 交互，是安全配置的核心。

### DM 策略 <a id="dm-policy"></a>

DM（私聊）策略控制如何处理一对一私聊消息。

| 策略值 | 行为 | 使用场景 |
| ------ | ---- | -------- |
| `pairing` (默认) | 未知发送者需要一次性配对码，所有者必须批准 | 大多数私人使用场景 |
| `allowlist` | 只允许 `allowFrom` 列表中的发送者 | 严格控制访问，只允许特定用户 |
| `open` | 允许所有入站 DM，需要配合 `allowFrom: ["*"]` | 公开机器人服务 |
| `disabled` | 忽略所有入站 DM | 只允许群组聊天，禁用私聊 |

**pairing 配对流程：**

1. 新用户首次发送消息，系统提示需要配对
2. 用户输入配对码（从管理员处获取）
3. 配对码正确后，请求管理员批准
4. 管理员批准后，用户加入允许列表

### 群组策略 <a id="group-policy"></a>

群组策略控制如何处理群组/频道/服务器中的消息。

| 策略值 | 行为 | 使用场景 |
| ------ | ---- | -------- |
| `allowlist` (默认) | 只允许允许列表中的群组 | 只加入特定授权群组 |
| `open` | 绕过群组允许列表，仍然需要提及检测 | 加入任意群组，需要 @ 才能触发 |
| `disabled` | 阻止所有群组/房间消息 | 只允许私聊，禁用群组 |

### 允许列表 allowFrom <a id="allow-from"></a>

`allowFrom` 是一个字符串数组，列出允许访问的用户 Peer ID。格式随渠道不同而变化：

| 渠道 | Peer ID 格式 | 示例 |
| ---- | ------------ | ---- |
| WhatsApp | 国际格式电话号码 | `"+15555550123"` |
| Telegram | `tg:` 前缀加用户 ID | `"tg:123456789"` |
| Discord | 用户 ID 数字 | `"123456789012345678"` |
| Google Chat | `users/` 前缀 | `"users/123456789"` |
| Slack | 用户 ID 字母 | `"U123456"` |

特殊写法：
- `["*"]` - 允许**所有**用户（需要配合 `dmPolicy: "open"`）
- `["+1555*"]` - WhatsApp 支持前缀通配符，允许该国家码所有用户

**示例：**

```json5
{
  channels: {
    telegram: {
      dmPolicy: "allowlist",
      allowFrom: ["tg:123456789", "tg:987654321"],
    },
  },
}
```

---

## 渠道默认配置 (defaults) <a id="defaults"></a>

`channels.defaults` 定义所有渠道共享的默认配置。当具体渠道没有设置某个选项时，使用此处的值。

```json5
{
  channels: {
    defaults: {
      enabled: true,
      dmPolicy: "pairing",
      groupPolicy: "allowlist",
      contextVisibility: "all",
      allowBots: false,
      mediaMaxMb: 50,
      heartbeat: {
        showOk: false,
        showAlerts: true,
        useIndicator: true,
      },
      retry: {
        attempts: 3,
        minDelayMs: 400,
        maxDelayMs: 30000,
        jitter: 0.1,
      },
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `enabled` | boolean | `true` | 是否启用该渠道 |
| `dmPolicy` | enum | `pairing` | 默认 DM 策略 |
| `groupPolicy` | enum | `allowlist` | 默认群组策略 |
| `contextVisibility` | enum | `all` | 上下文可见性：<br>`all` - 包含所有引用/线程/历史<br>`allowlist` - 只包含允许发送者<br>`allowlist_quote` - 保留明确引用上下文 |
| `allowBots` | boolean | `false` | 是否允许其他机器人发送消息 |
| `mediaMaxMb` | number | `50` | 接收媒体文件最大体积（MB）|
| `heartbeat.showOk` | boolean | `false` | 心跳输出中包含健康渠道状态 |
| `heartbeat.showAlerts` | boolean | `true` | 心跳输出中包含降级/错误状态 |
| `heartbeat.useIndicator` | boolean | `true` | 使用紧凑指示器风格输出 |
| `retry.attempts` | number | `3` | 发送失败重试次数 |
| `retry.minDelayMs` | number | `400` | 重试最小延迟（毫秒）|
| `retry.maxDelayMs` | number | `30000` | 重试最大延迟（毫秒）|
| `retry.jitter` | number | `0.1` | 抖动因子，避免惊群效应 |

**contextVisibility 说明：**

在群组聊天中，可能有未授权用户发送消息被拦截。此设置控制是否将这些消息计入上下文：

- `all`：全部计入，LLM 能看到完整对话
- `allowlist`：只计入授权用户消息，忽略未授权
- `allowlist_quote`：大部分忽略，但如果 Bot 明确回复某条消息，保留那条的内容

---

## WhatsApp 配置详解 <a id="whatsapp"></a>

```json5
{
  channels: {
    whatsapp: {
      enabled: true,
      dmPolicy: "pairing",
      allowFrom: ["+15555550123", "+447700900123"],
      textChunkLimit: 4000,
      chunkMode: "length",
      mediaMaxMb: 50,
      sendReadReceipts: true,
      proxy: "socks5://localhost:9050",
      groups: {
        "123456789@g.us": {
          requireMention: true,
          allowFrom: ["+15551234567"],
          systemPrompt: "Keep answers short and concise.",
          skills: ["weather"],
        },
      },
      groupPolicy: "allowlist",
      groupAllowFrom: ["+15551234567"],
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `enabled` | boolean | `true` | 是否启用 WhatsApp |
| `dmPolicy` | enum | `pairing` | DM 策略 |
| `allowFrom` | string[] | `[]` | 允许的用户列表 |
| `textChunkLimit` | number | `4000` | 单条消息最大字符数，超出分块 |
| `chunkMode` | enum | `length` | 分块模式：`length` 按长度切分 |
| `mediaMaxMb` | number | `50` | 接收媒体最大体积（MB）|
| `sendReadReceipts` | boolean | `true` | 是否发送已读回执 |
| `proxy` | string | - | SOCKS5 代理地址 |
| `groups` | object | - | 群组细粒度配置，key 为群组 JID |
| `groupPolicy` | enum | 继承 `defaults` | 群组策略 |
| `groupAllowFrom` | string[] | - | 允许的群组列表 |

**提示：** WhatsApp 连接信息会自动存储在 `~/.openclaw/whatsapp-auth`，不需要在配置中存放。

---

## Telegram 配置详解 <a id="telegram"></a>

```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11",
      dmPolicy: "pairing",
      allowFrom: ["tg:123456789"],
      historyLimit: 50,
      replyToMode: "first",
      linkPreview: true,
      streaming: "partial",
      mediaMaxMb: 100,
      proxy: "socks5://localhost:9050",
      webhookUrl: "https://example.com/telegram-webhook",
      webhookSecret: "secret",
      webhookPath: "/telegram-webhook",
      network: {
        autoSelectFamily: true,
        dnsResultOrder: "ipv4first",
      },
      customCommands: [
        { command: "backup", description: "Git backup" },
        { command: "generate", description: "Create an image" },
      ],
      reactionNotifications: "own",
      actions: { reactions: true, sendMessage: true },
      groups: {
        "-1001234567890": {
          allowFrom: ["@admin"],
          systemPrompt: "Keep answers brief.",
          topics: {
            "99": {
              requireMention: false,
              skills: ["search"],
              systemPrompt: "Stay on topic.",
            },
          },
        },
      },
      retry: {
        attempts: 3,
        minDelayMs: 400,
        maxDelayMs: 30000,
        jitter: 0.1,
      },
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `enabled` | boolean | `true` | 是否启用 Telegram |
| `botToken` | string | **必需** | 从 [@BotFather](https://t.me/BotFather) 获取的 Bot Token |
| `dmPolicy` | enum | `pairing` | DM 策略 |
| `allowFrom` | string[] | `[]` | 允许的用户列表 |
| `historyLimit` | number | `50` | 获取历史消息最大条数 |
| `replyToMode` | enum | `first` | 回复模式：<br>`first` - 回复原始消息<br>`off` - 不回复线程 |
| `linkPreview` | boolean | `true` | 是否启用链接预览 |
| `streaming` | enum/object | `off` | 流式输出模式：`off` / `partial` |
| `mediaMaxMb` | number | `100` | 接收媒体最大体积（MB）|
| `proxy` | string | - | SOCKS5 代理地址 |
| `webhookUrl` | string | - | Webhook URL，不设置使用长轮询 |
| `webhookSecret` | string | - | Webhook 密钥 |
| `webhookPath` | string | - | Webhook 路径 |
| `network.autoSelectFamily` | boolean | `true` | 自动选择网络地址家族 |
| `network.dnsResultOrder` | string | `ipv4first` | DNS 结果排序 |
| `customCommands` | array | - | 自定义命令列表，注册到 Bot 菜单 |
| `reactionNotifications` | enum | `own` | 反应通知：<br>`off` / `own` / `all` |
| `actions.reactions` | boolean | `true` | 是否允许消息反应 |
| `groups` | object | - | 群组/话题细粒度配置，key 为群组 ID |
| `groups[chat_id].topics` | object | - | 话题细分配置，key 为话题 ID |
| `retry` | object | 继承 `defaults` | 重试配置 |

**获取 Bot Token：**
1. 在 Telegram 搜索 [@BotFather](https://t.me/BotFather)
2. 发送 `/newbot`，按指示完成创建
3. 最后得到类似 `123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11` 的 token

---

## Discord 配置详解 <a id="discord"></a>

```json5
{
  channels: {
    discord: {
      enabled: true,
      token: "your-bot-token-here",
      mediaMaxMb: 100,
      allowBots: false,
      replyToMode: "off",
      dmPolicy: "pairing",
      allowFrom: ["1234567890", "123456789012345678"],
      dm: { enabled: true, groupEnabled: false, groupChannels: ["openclaw-dm"] },
      historyLimit: 20,
      textChunkLimit: 2000,
      chunkMode: "length",
      streaming: "off",
      maxLinesPerMessage: 17,
      reactionNotifications: "own",
      actions: {
        reactions: true,
        stickers: true,
        polls: true,
        permissions: true,
        messages: true,
        threads: true,
        pins: true,
        search: true,
        memberInfo: true,
        roleInfo: true,
        voiceStatus: true,
        events: true,
        moderation: false,
      },
      ui: {
        components: {
          accentColor: "#5865F2",
        },
      },
      guilds: {
        "123456789012345678": {
          slug: "friends-of-openclaw",
          requireMention: false,
          ignoreOtherMentions: true,
          users: ["987654321098765432"],
          channels: {
            general: { allow: true },
            help: {
              allow: true,
              requireMention: true,
              users: ["987654321098765432"],
              skills: ["docs"],
              systemPrompt: "Short answers only.",
            },
          },
        },
      },
      threadBindings: {
        enabled: true,
        idleHours: 24,
        maxAgeHours: 0,
        spawnSubagentSessions: false,
      },
      voice: {
        enabled: true,
        autoJoin: [
          { guildId: "123456789012345678", channelId: "234567890123456789" },
        ],
        daveEncryption: true,
        decryptionFailureTolerance: 24,
        tts: {
          provider: "openai",
          openai: { voice: "alloy" },
        },
      },
      execApprovals: {
        enabled: "auto",
        approvers: ["987654321098765432"],
        agentFilter: ["default"],
        sessionFilter: ["discord:"],
        target: "dm",
        cleanupAfterResolve: false,
      },
      retry: {
        attempts: 3,
        minDelayMs: 500,
        maxDelayMs: 30000,
        jitter: 0.1,
      },
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `enabled` | boolean | `true` | 是否启用 Discord |
| `token` | string | **必需** | Bot Token，从 Discord Developer Portal 获取 |
| `mediaMaxMb` | number | `100` | 接收媒体最大体积（MB）|
| `allowBots` | boolean | `false` | 是否允许其他机器人消息 |
| `replyToMode` | enum | `off` | 回复模式 |
| `dmPolicy` | enum | `pairing` | DM 策略 |
| `allowFrom` | string[] | `[]` | 允许的用户列表 |
| `dm.enabled` | boolean | `true` | 是否启用 DM |
| `dm.groupEnabled` | boolean | `false` | 是否启用群组 DM |
| `historyLimit` | number | `20` | 获取历史消息最大条数 |
| `textChunkLimit` | number | `2000` | 单条消息最大字符数（Discord 限制 2000）|
| `chunkMode` | enum | `length` | 分块模式 |
| `streaming` | enum | `off` | 流式输出模式 |
| `maxLinesPerMessage` | number | `17` | 单条消息最大行数 |
| `reactionNotifications` | enum | `own` | 反应通知 |
| `actions.*` | boolean | - | 启用哪些 Discord 功能 |
| `guilds` | object | - | 服务器细粒度配置 |
| `guilds[sid].channels` | object | - | 频道细分配置 |
| `threadBindings.enabled` | boolean | `true` | 是否自动绑定线程到独立会话 |
| `threadBindings.idleHours` | number | `24` | 空闲多久后归档 |
| `threadBindings.maxAgeHours` | number | `0` | 最大保存小时，0 不限制 |
| `threadBindings.spawnSubagentSessions` | boolean | `false` | 是否生成子代理会话 |
| `voice.enabled` | boolean | `false` | 是否启用语音频道支持 |
| `voice.autoJoin` | array | - | 自动加入的语音频道列表 |
| `voice.daveEncryption` | boolean | `true` | 是否启用 Dave 加密 |
| `voice.tts` | object | - | 语音 TTS 配置 |
| `execApprovals.enabled` | bool/enum | `auto` | 执行批准是否启用 |
| `execApprovals.approvers` | string[] | - | 批准人列表 |
| `execApprovals.target` | enum | `dm` | 发送批准请求到哪里：`dm` / `channel` |

**获取 Bot Token：**
1. 前往 [Discord Developers](https://discord.com/developers/applications)
2. 新建 Application → Bot → Add Bot
3. Token → Reset Token → 复制得到

需要在 Bot 设置中打开：
- `Privileged Gateway Intents` → 全部三个都打开
  - Presence Intent
  - Server Members Intent
  - Message Content Intent

---

## Google Chat 配置详解 <a id="google-chat"></a>

```json5
{
  channels: {
    googlechat: {
      enabled: true,
      serviceAccountFile: "/path/to/service-account.json",
      audienceType: "app-url",
      audience: "https://gateway.example.com/googlechat",
      webhookPath: "/googlechat",
      botUser: "users/1234567890",
      dm: {
        enabled: true,
        policy: "pairing",
        allowFrom: ["users/123456789"],
      },
      groupPolicy: "allowlist",
      groups: {
        "spaces/AAAAAAAAB9M": { allow: true, requireMention: true },
      },
      actions: { reactions: true },
      typingIndicator: "message",
      mediaMaxMb: 20,
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `enabled` | boolean | `true` | 是否启用 Google Chat |
| `serviceAccountFile` | string | **必需** | 服务账号密钥 JSON 文件路径 |
| `audienceType` | enum | `app-url` | 受众类型：`app-url` / `cloud-project` |
| `audience` | string | **必需** | 受众值 |
| `webhookPath` | string | **必需** | Webhook 路径 |
| `botUser` | string | - | Bot 用户 ID |
| `dm.enabled` | boolean | `true` | 是否启用 DM |
| `dm.policy` | enum | `pairing` | DM 策略 |
| `dm.allowFrom` | string[] | `[]` | 允许的用户列表 |
| `groupPolicy` | enum | 继承 `defaults` | 群组策略 |
| `groups` | object | - | 空间细粒度配置 |
| `actions.reactions` | boolean | `false` | 是否支持消息反应 |
| `typingIndicator` | enum | `message` | 打字指示器模式 |
| `mediaMaxMb` | number | `20` | 接收媒体最大体积（MB）|

**配置 Google Chat：**
1. 在 Google Cloud Console 创建项目
2. 启用 Google Chat API
3. 创建服务账号，下载 JSON 密钥
4. 在 Google Chat API 配置完成 OAuth 同意屏幕
5. 配置 Webhook 指向 OpenClaw 网关

---

## Slack 配置详解 <a id="slack"></a>

```json5
{
  channels: {
    slack: {
      enabled: true,
      botToken: "xoxb-...",
      appToken: "xapp-...",
      dmPolicy: "pairing",
      allowFrom: ["U123", "U456", "*"],
      dm: { enabled: true, groupEnabled: false, groupChannels: ["G123"] },
      historyLimit: 50,
      allowBots: false,
      reactionNotifications: "own",
      reactionAllowlist: ["U123"],
      replyToMode: "off",
      thread: {
        historyScope: "thread",
        inheritParent: false,
      },
      actions: {
        reactions: true,
        messages: true,
        pins: true,
        memberInfo: true,
        emojiList: true,
      },
      slashCommand: {
        enabled: true,
        name: "openclaw",
        sessionPrefix: "slack:slash",
        ephemeral: true,
      },
      typingReaction: "hourglass_flowing_sand",
      textChunkLimit: 4000,
      chunkMode: "length",
      streaming: {
        mode: "partial",
        nativeTransport: true,
      },
      mediaMaxMb: 20,
      channels: {
        C123: { allow: true, requireMention: true, allowBots: false },
        "#general": {
          allow: true,
          requireMention: true,
          users: ["U123"],
          skills: ["docs"],
          systemPrompt: "Short answers only.",
        },
      },
      execApprovals: {
        enabled: "auto",
        approvers: ["U123"],
        agentFilter: ["default"],
        sessionFilter: ["slack:"],
        target: "dm",
      },
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `enabled` | boolean | `true` | 是否启用 Slack |
| `botToken` | string | **必需** | Bot 用户 Token (xoxb-) |
| `appToken` | string | **必需** | App Level Token (xapp-) |
| `dmPolicy` | enum | `pairing` | DM 策略 |
| `allowFrom` | string[] | `[]` | 允许的用户列表 |
| `dm.enabled` | boolean | `true` | 是否启用 DM |
| `historyLimit` | number | `50` | 获取历史消息最大条数 |
| `allowBots` | boolean | `false` | 是否允许其他机器人消息 |
| `reactionNotifications` | enum | `own` | 反应通知 |
| `reactionAllowlist` | string[] | - | 允许哪些用户的反应 |
| `replyToMode` | enum | `off` | 回复模式 |
| `thread.historyScope` | enum | `thread` | 历史范围：`thread` / `channel` |
| `thread.inheritParent` | boolean | `false` | 是否继承父频道上下文 |
| `slashCommand.enabled` | boolean | `true` | 是否启用斜杠命令 |
| `slashCommand.name` | string | `openclaw` | 斜杠命令名称 |
| `slashCommand.ephemeral` | boolean | `true` | 是否临时回复 |
| `typingReaction` | string | - | 处理中显示什么 emoji 反应 |
| `textChunkLimit` | number | `4000` | 单条消息最大字符数 |
| `streaming.mode` | enum | `off` | 流式输出模式 |
| `streaming.nativeTransport` | boolean | `true` | 使用原生流式传输 |
| `mediaMaxMb` | number | `20` | 接收媒体最大体积（MB）|
| `channels` | object | - | 频道细粒度配置 |
| `execApprovals` | object | - | 执行批准配置 |

**获取 Tokens：**
1. 前往 [Slack API](https://api.slack.com/apps) 创建 App
2. 安装到你的工作区
3. **Bot Token**：OAuth & Permissions → Bot User OAuth Token (xoxb-)
4. **App Token**：Basic Information → App-Level Tokens → Generate Token 添加 `connections:write` 范围 (xapp-)

需要以下 Bot Token 权限范围：
- `channels:history`
- `channels:read`
- `chat:write`
- `groups:history`
- `groups:read`
- `im:history`
- `im:read`
- `mpim:history`
- `mpim:read`
- `reactions:read`
- `users:read`

---

## 细粒度权限覆盖 <a id="per-channel-override"></a>

OpenClaw 支持在群组/频道/话题级别覆盖配置，实现精细的访问控制和行为定制。

### 群组/话题级别覆盖 <a id="group-override"></a>

可以为每个群组（或服务器频道、Telegram 话题、Slack 频道）单独配置：

```json5
{
  channels: {
    telegram: {
      groups: {
        "-1001234567890": {
          allow: true,
          requireMention: true,
          allowFrom: ["tg:123456789"],
          systemPrompt: "回答要简洁，使用中文。",
          skills: ["docs-search", "weather"],
          agentId: "coder",
        },
      },
    },
  },
}
```

| 配置项 | 说明 |
| ------ | ---- |
| `allow` | 是否允许这个群组 |
| `requireMention` | 是否需要提及 (@) 才响应 |
| `allowFrom` | 只允许这些用户在此群组使用 |
| `systemPrompt` | 额外追加到 system prompt 的提示 |
| `skills` | 覆盖允许的技能列表 |
| `agentId` | 强制使用指定 Agent 处理此群组 |

对于 Telegram 论坛话题，可以进一步细分：

```json5
{
  channels: {
    telegram: {
      groups: {
        "-1001234567890": {
          topics: {
            "99": {
              requireMention: false,
              skills: ["search"],
              systemPrompt: "这是开发讨论区，专注技术问题。",
            },
          },
        },
      },
    },
  },
}
```

### 用户级别覆盖 <a id="user-override"></a>

在群组中可以针对特定用户覆盖配置：

```json5
{
  channels: {
    discord: {
      guilds: {
        "123456": {
          channels: {
            help: {
              allow: true,
              users: ["987654321"],
            },
          },
        },
      },
    },
  },
}
```

`users` 列表中的用户允许在此频道对话，其他用户不行。

---

## 多账户支持 <a id="multi-account"></a>

同一平台支持多个 bot 账户同时运行。

```json5
{
  channels: {
    telegram: {
      defaults: {
        dmPolicy: "pairing",
        allowFrom: ["tg:123456789"],
      },
      accounts: {
        default: {
          name: "Primary bot",
          botToken: "123456:ABC...",
        },
        alerts: {
          name: "Alerts bot",
          botToken: "987654:XYZ...",
          dmPolicy: "open",
          allowFrom: ["*"],
        },
      },
    },
  },
}
```

| 要点 | 说明 |
| ---- | ---- |
| `default` 账户 | 必须存在，当省略 `accountId` 时使用 |
| 环境变量 | 基础渠道设置（如环境变量引用）应用于所有账户 |
| 覆盖机制 | 每个账户可以单独覆盖任何配置 |
| 路由绑定 | 使用 `bindings[].match.accountId` 路由到不同 Agent |

**绑定到不同 Agent 示例：**

```json5
{
  bindings: [
    { agentId: "main", match: { channel: "telegram", accountId: "default" } },
    { agentId: "alert-bot", match: { channel: "telegram", accountId: "alerts" } },
  ],
}
```

支持多账户的平台：WhatsApp、Telegram、Discord、Google Chat、Slack。

---

## 流式输出与分块 <a id="streaming"></a>

流式输出让 Bot 一边生成一边发送，减少等待时间。

```json5
{
  channels: {
    telegram: {
      streaming: "partial",
      textChunkLimit: 4000,
      chunkMode: "length",
    },
    slack: {
      streaming: {
        mode: "partial",
        nativeTransport: true,
      },
    },
  },
}
```

| 模式 | 说明 | 适用平台 |
| ---- | ---- | -------- |
| `off` | 关闭流式，生成完整后一次性发送 | 所有平台 |
| `partial` | 增量更新同一条消息 | Telegram、Slack |

**分块参数：**

| 配置项 | 说明 |
| ------ | ---- |
| `textChunkLimit` | 单条消息最大字符数，超出强制分块 |
| `chunkMode` | 目前只支持 `length` 按长度切分 |

**注意事项：**
- Discord API 不支持编辑已发送消息流式更新，所以始终 `off`
- WhatsApp 单条消息限制 4096 字符
- Discord 单条消息限制 2000 字符

---

## 重试机制 <a id="retry"></a>

当发送消息失败（网络问题、服务器限流），OpenClaw 会自动重试。

```json5
{
  channels: {
    defaults: {
      retry: {
        attempts: 3,
        minDelayMs: 400,
        maxDelayMs: 30000,
        jitter: 0.1,
      },
    },
  },
}
```

| 配置项 | 说明 |
| ------ | ---- |
| `attempts` | 最大重试次数 |
| `minDelayMs` | 最短延迟（毫秒）|
| `maxDelayMs` | 最长延迟（毫秒）|
| `jitter` | 抖动因子，0-1。增大可减少惊群效应 |

使用指数退避算法：`delay = minDelay * (2^attempt) * (1 ± jitter)`

---

## 代理配置 <a id="proxy"></a>

渠道可以配置 SOCKS5 代理连接：

```json5
{
  channels: {
    telegram: {
      proxy: "socks5://localhost:9050",
    },
    whatsapp: {
      proxy: "socks5://user:pass@proxy.example.com:1080",
    },
  },
}
```

格式：`socks5://[user:pass@]host:port`

代理只对对应渠道生效，不影响全局网络。

---

## 完整配置示例 <a id="full-example"></a>

```json5
{
  channels: {
    defaults: {
      dmPolicy: "pairing",
      groupPolicy: "allowlist",
      contextVisibility: "all",
      allowBots: false,
      mediaMaxMb: 50,
    },
    whatsapp: {
      enabled: true,
      allowFrom: ["+15555550123"],
      textChunkLimit: 4000,
      sendReadReceipts: true,
      groups: {
        "123456@g.us": {
          allow: true,
          requireMention: true,
        },
      },
    },
    telegram: {
      enabled: true,
      botToken: "123456:ABCDEF",
      allowFrom: ["tg:123456789"],
      historyLimit: 50,
      replyToMode: "first",
      streaming: "partial",
      proxy: "socks5://localhost:9050",
      groups: {
        "-1001234567890": {
          allow: true,
          requireMention: true,
          topics: {
            "1": {
              requireMention: false,
              systemPrompt: "开发讨论，回答简洁。",
            },
          },
        },
      },
    },
    discord: {
      enabled: true,
      token: "your-bot-token",
      allowFrom: ["123456789012345678"],
      textChunkLimit: 2000,
      guilds: {
        "123456789012345678": {
          channels: {
            general: { allow: true, requireMention: false },
            help: { allow: true, requireMention: true },
          },
        },
      },
      threadBindings: {
        enabled: true,
        idleHours: 24,
      },
    },
  },
}
```

---

## 常见用例配置 <a id="common-use-cases"></a>

### 场景 1：个人使用，只允许自己

```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "your-token",
      dmPolicy: "allowlist",
      allowFrom: ["tg:123456789"],
      groupPolicy: "disabled",
    },
  },
}
```

### 场景 2：开放服务，允许所有人 DM

```json5
{
  channels: {
    discord: {
      enabled: true,
      token: "your-token",
      dmPolicy: "open",
      allowFrom: ["*"],
      groupPolicy: "open",
    },
  },
}
```

### 场景 3：只允许群组聊天，禁用私聊

```json5
{
  channels: {
    slack: {
      enabled: true,
      botToken: "xoxb-...",
      appToken: "xapp-...",
      dmPolicy: "disabled",
      groupPolicy: "allowlist",
      channels: {
        "#openclaw": { allow: true },
      },
    },
  },
}
```

### 场景 4：不同群组使用不同 Agent

```json5
{
  channels: {
    telegram: {
      botToken: "your-token",
      groups: {
        "-1001234567890": {
          allow: true,
          agentId: "coder",
        },
        "-1009876543210": {
          allow: true,
          agentId: "writer",
        },
      },
    },
  },
  agents: {
    list: [
      { id: "coder", name: "Code Expert", tools: { profile: "coding" } },
      { id: "writer", name: "Writer", skills: ["search"] },
    ],
  },
}
```

### 场景 5：多个 Telegram 机器人

```json5
{
  channels: {
    telegram: {
      accounts: {
        default: {
          name: "Main Bot",
          botToken: "token1",
          allowFrom: ["tg:123456789"],
        },
        second: {
          name: "Second Bot",
          botToken: "token2",
          allowFrom: ["tg:987654321"],
        },
      },
    },
  },
  bindings: [
    { agentId: "main", match: { accountId: "default" } },
    { agentId: "secondary", match: { accountId: "second" } },
  ],
}
```

---

## 下一步

- 回到 [首页](./index.md) 看完整目录
- 查看 [Agent 配置详解](./03-agent-config-detailed.md) 了解 Agent 配置
- 查看 [openclawjson 完整配置项参考](./02-openclawjson-config.md) 快速查阅所有配置
