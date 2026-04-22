# 02 - openclaw.json 完整配置项参考

本文档基于 OpenClaw 版本 **2026.4.14**。

## 概述

`openclaw.json` 是 OpenClaw 网关的主配置文件，位于 `~/.openclaw/openclaw.json`。

- **格式**：JSON5（支持注释和尾随逗号）
- **所有字段都是可选的**：OpenClaw 使用安全默认值
- **热重载**：修改后自动重载，大部分配置不需要重启网关

完整的 JSON Schema 可以通过命令 `openclaw config schema` 获取。

## 目录

- [Channels（渠道配置）](#channels)
  - [DM 和群组访问策略](#dm-and-group-access)
  - [渠道默认配置](#channel-defaults)
  - [WhatsApp](#whatsapp)
  - [Telegram](#telegram)
  - [Discord](#discord)
  - [Google Chat](#google-chat)
  - [Slack](#slack)
  - [多账户支持](#multi-account)
- [Commands（命令配置）](#commands)
- [Agents（代理配置）](#agents)
  - [Agent 默认配置](#agent-defaults)
  - [Agent 列表](#agent-list)
- [Multi-agent Routing（多代理路由）](#multi-agent-routing)
- [Session（会话配置）](#session)
- [Messages（消息配置）](#messages)
- [Talk（语音通话配置）](#talk)
- [Tools（工具配置）](#tools)
- [Models（自定义模型提供者）](#custom-providers)

---

## Channels <a id="channels"></a>

每个渠道只要配置了就会自动启动，除非设置 `enabled: false`。

### DM and group access <a id="dm-and-group-access"></a>

所有渠道都支持 DM 策略和群组策略：

| DM 策略 | 行为 |
| ------- | ---- |
| `pairing` (默认) | 未知发送者需要一次性配对码，所有者必须批准 |
| `allowlist` | 只允许 `allowFrom` 中的发送者 |
| `open` | 允许所有入站 DM（需要 `allowFrom: ["*"]`）|
| `disabled` | 忽略所有入站 DM |

| 群组策略 | 行为 |
| -------- | ---- |
| `allowlist` (默认) | 只允许允许列表中的群组 |
| `open` | 绕过群组允许列表（仍然需要提及检测）|
| `disabled` | 阻止所有群组/房间消息 |

### Channel defaults <a id="channel-defaults"></a>

```json5
{
  channels: {
    defaults: {
      groupPolicy: "allowlist",
      contextVisibility: "all",
      heartbeat: {
        showOk: false,
        showAlerts: true,
        useIndicator: true,
      },
    },
  },
}
```

| 配置项 | 说明 |
| ------ | ---- |
| `groupPolicy` | 当提供者未设置群组策略时的回退 |
| `contextVisibility` | 上下文可见性模式：`all`（默认，包含所有引用/线程/历史上下文），`allowlist`（只包含来自允许发送者的上下文），`allowlist_quote`（与 allowlist 相同，但保留明确引用/回复上下文）|
| `heartbeat.showOk` | 在心跳输出中包含健康渠道状态 |
| `heartbeat.showAlerts` | 在心跳输出中包含降级/错误状态 |
| `heartbeat.useIndicator` | 渲染紧凑指示器风格的心跳输出 |

### WhatsApp <a id="whatsapp"></a>

```json5
{
  channels: {
    whatsapp: {
      dmPolicy: "pairing",
      allowFrom: ["+15555550123", "+447700900123"],
      textChunkLimit: 4000,
      chunkMode: "length",
      mediaMaxMb: 50,
      sendReadReceipts: true,
      groups: {
        "*": { requireMention: true },
      },
      groupPolicy: "allowlist",
      groupAllowFrom: ["+15551234567"],
    },
  },
}
```

### Telegram <a id="telegram"></a>

```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "your-bot-token",
      dmPolicy: "pairing",
      allowFrom: ["tg:123456789"],
      groups: {
        "*": { requireMention: true },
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
      customCommands: [
        { command: "backup", description: "Git backup" },
        { command: "generate", description: "Create an image" },
      ],
      historyLimit: 50,
      replyToMode: "first",
      linkPreview: true,
      streaming: "partial",
      actions: { reactions: true, sendMessage: true },
      reactionNotifications: "own",
      mediaMaxMb: 100,
      retry: {
        attempts: 3,
        minDelayMs: 400,
        maxDelayMs: 30000,
        jitter: 0.1,
      },
      network: {
        autoSelectFamily: true,
        dnsResultOrder: "ipv4first",
      },
      proxy: "socks5://localhost:9050",
      webhookUrl: "https://example.com/telegram-webhook",
      webhookSecret: "secret",
      webhookPath: "/telegram-webhook",
    },
  },
}
```

### Discord <a id="discord"></a>

```json5
{
  channels: {
    discord: {
      enabled: true,
      token: "your-bot-token",
      mediaMaxMb: 100,
      allowBots: false,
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
      replyToMode: "off",
      dmPolicy: "pairing",
      allowFrom: ["1234567890", "123456789012345678"],
      dm: { enabled: true, groupEnabled: false, groupChannels: ["openclaw-dm"] },
      guilds: {
        "123456789012345678": {
          slug: "friends-of-openclaw",
          requireMention: false,
          ignoreOtherMentions: true,
          reactionNotifications: "own",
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
      historyLimit: 20,
      textChunkLimit: 2000,
      chunkMode: "length",
      streaming: "off",
      maxLinesPerMessage: 17,
      ui: {
        components: {
          accentColor: "#5865F2",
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

### Google Chat <a id="google-chat"></a>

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
        "spaces/AAAA": { allow: true, requireMention: true },
      },
      actions: { reactions: true },
      typingIndicator: "message",
      mediaMaxMb: 20,
    },
  },
}
```

### Slack <a id="slack"></a>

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
      channels: {
        C123: { allow: true, requireMention: true, allowBots: false },
        "#general": {
          allow: true,
          requireMention: true,
          allowBots: false,
          users: ["U123"],
          skills: ["docs"],
          systemPrompt: "Short answers only.",
        },
      },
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

### Multi-account (all channels) <a id="multi-account"></a>

```json5
{
  channels: {
    telegram: {
      accounts: {
        default: {
          name: "Primary bot",
          botToken: "123456:ABC...",
        },
        alerts: {
          name: "Alerts bot",
          botToken: "987654:XYZ...",
        },
      },
    },
  },
}
```

- `default` 是默认账户，当 `accountId` 省略时使用
- 环境变量只对 **default** 账户生效
- 基础渠道设置应用于所有账户，除非每个账户单独覆盖
- 使用 `bindings[].match.accountId` 将不同账户路由到不同代理

---

## Commands <a id="commands"></a>

```json5
{
  commands: {
    native: "auto",
    nativeSkills: "auto",
    text: true,
    bash: false,
    bashForegroundMs: 2000,
    config: false,
    mcp: false,
    plugins: false,
    debug: false,
    restart: true,
    ownerAllowFrom: ["discord:123456789012345678"],
    ownerDisplay: "raw",
    ownerDisplaySecret: "${OWNER_ID_HASH_SECRET}",
    allowFrom: {
      "*": ["user1"],
      discord: ["user:123"],
    },
    useAccessGroups: true,
  },
}
```

| 配置项 | 说明 |
| ------ | ---- |
| `native` | 注册原生命令（当支持时），`"auto"` 为 Discord/Telegram 打开，Slack 关闭 |
| `nativeSkills` | 注册原生技能命令 |
| `text` | 解析聊天消息中的 `/` 命令 |
| `bash` | 允许 `!`（别名 `/bash`）|
| `bashForegroundMs` | bash 前台超时 |
| `config` | 允许 `/config` 读写配置 |
| `mcp` | 允许 `/mcp` 管理 MCP 服务器 |
| `plugins` | 允许 `/plugins` 管理插件 |
| `debug` | 允许 `/debug` |
| `restart` | 允许 `/restart` 重启网关 |
| `ownerAllowFrom` | 所有者命令的显式允许列表，与 `allowFrom` 分开 |
| `ownerDisplay` | 在 system prompt 中如何显示所有者 id：`raw` 或 `hash` |
| `allowFrom` | 按提供者设置，当设置后，它是唯一的授权源 |
| `useAccessGroups` | 当 `allowFrom` 未设置时，允许命令绕过访问组策略 |

---

## Agents <a id="agents"></a>

### Agent defaults <a id="agent-defaults"></a>

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      repoRoot: "~/Projects/openclaw",
      skills: ["github", "weather"],
      skipBootstrap: false,
      contextInjection: "always",
      bootstrapMaxChars: 20000,
      bootstrapTotalMaxChars: 150000,
      bootstrapPromptTruncationWarning: "once",
      imageMaxDimensionPx: 1200,
      userTimezone: "America/Chicago",
      timeFormat: "auto",
      model: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: ["minimax/MiniMax-M2.7"],
      },
      imageModel: {
        primary: "openrouter/qwen/qwen-2.5-vl-72b-instruct:free",
        fallbacks: ["openrouter/google/gemini-2.0-flash-vision:free"],
      },
      imageGenerationModel: {
        primary: "openai/gpt-image-1",
        fallbacks: ["google/gemini-3.1-flash-image-preview"],
      },
      videoGenerationModel: {
        primary: "qwen/wan2.6-t2v",
        fallbacks: ["qwen/wan2.6-i2v"],
      },
      pdfModel: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: ["openai/gpt-5.4-mini"],
      },
      params: { cacheRetention: "long" },
      embeddedHarness: {
        runtime: "auto",
        fallback: "pi",
      },
      pdfMaxBytesMb: 10,
      pdfMaxPages: 20,
      thinkingDefault: "low",
      verboseDefault: "off",
      elevatedDefault: "on",
      timeoutSeconds: 600,
      mediaMaxMb: 5,
      contextTokens: 200000,
      maxConcurrent: 3,
      heartbeat: {
        every: "30m",
        model: "openai/gpt-5.4-mini",
        includeReasoning: false,
        includeSystemPromptSection: true,
        lightContext: false,
        isolatedSession: false,
        session: "main",
        to: "+15555550123",
        directPolicy: "allow",
        target: "none",
        prompt: "Read HEARTBEAT.md if it exists...",
        ackMaxChars: 300,
        suppressToolErrorWarnings: false,
        timeoutSeconds: 45,
      },
      compaction: {
        mode: "safeguard",
        timeoutSeconds: 900,
        reserveTokensFloor: 24000,
        identifierPolicy: "strict",
        identifierInstructions: "Preserve deployment IDs, ticket IDs, and host:port pairs exactly.",
        postCompactionSections: ["Session Startup", "Red Lines"],
        model: "openrouter/anthropic/claude-sonnet-4-6",
        notifyUser: false,
        memoryFlush: {
          enabled: true,
          softThresholdTokens: 6000,
          systemPrompt: "Session nearing compaction. Store durable memories now.",
        },
      },
      contextPruning: {
        mode: "cache-ttl",
        ttl: "1h",
        keepLastAssistants: 3,
        softTrimRatio: 0.3,
        hardClearRatio: 0.5,
        minPrunableToolChars: 50000,
        softTrim: { maxChars: 4000, headChars: 1500, tailChars: 1500 },
        hardClear: { enabled: true, placeholder: "[Old tool result content cleared]" },
        tools: { deny: ["browser", "canvas"] },
      },
      blockStreamingDefault: "off",
      blockStreamingBreak: "text_end",
      blockStreamingChunk: { minChars: 800, maxChars: 1200 },
      blockStreamingCoalesce: { idleMs: 1000 },
      humanDelay: { mode: "natural" },
      typingMode: "instant",
      typingIntervalSeconds: 6,
      sandbox: {
        mode: "non-main",
        backend: "docker",
        scope: "agent",
        workspaceAccess: "none",
        workspaceRoot: "~/.openclaw/sandboxes",
        docker: {
          image: "openclaw-sandbox:bookworm-slim",
          containerPrefix: "openclaw-sbx-",
          workdir: "/workspace",
          readOnlyRoot: true,
          tmpfs: ["/tmp", "/var/tmp", "/run"],
          network: "none",
          user: "1000:1000",
          capDrop: ["ALL"],
          env: { LANG: "C.UTF-8" },
          setupCommand: "apt-get update && apt-get install -y git curl jq",
          pidsLimit: 256,
          memory: "1g",
          memorySwap: "2g",
          cpus: 1,
        },
        ssh: {
          target: "user@gateway-host:22",
          command: "ssh",
          workspaceRoot: "/tmp/openclaw-sandboxes",
          strictHostKeyChecking: true,
        },
        browser: {
          enabled: false,
          image: "openclaw-sandbox-browser:bookworm-slim",
          cdpPort: 9222,
          vncPort: 5900,
          headless: false,
          enableNoVnc: true,
        },
        prune: {
          idleHours: 24,
          maxAgeDays: 7,
        },
      },
    },
  },
}
```

**关键配置说明：**

| 配置项 | 说明 |
| ------ | ---- |
| `workspace` | 默认工作区路径 |
| `repoRoot` | 可选的仓库根目录，显示在 system prompt 的 Runtime 行 |
| `skills` | 默认技能允许列表，不设置则无限制 |
| `bootstrapMaxChars` | 每个引导文件最大字符数，默认 20000 |
| `bootstrapTotalMaxChars` | 所有引导文件总字符数，默认 150000 |
| `imageMaxDimensionPx` | 图片最长边最大像素，默认 1200 |
| `model.primary` | 主模型，格式 `provider/model` |
| `model.fallbacks` | 备用模型列表，主模型失败时按顺序尝试 |
| `imageModel` | 视觉模型配置 |
| `imageGenerationModel` | 图片生成模型配置 |
| `videoGenerationModel` | 视频生成模型配置 |
| `pdfModel` | PDF 处理模型配置 |
| `params` | 全局默认提供商参数，应用于所有模型 |
| `thinkingDefault` | 默认思考级别：`off | minimal | low | medium | high | xhigh | adaptive` |
| `verboseDefault` | 默认详细级别：`"off"`, `"on"`, `"full"` |
| `elevatedDefault` | 默认高级权限：`"off"`, `"on"`, `"ask"`, `"full"` |
| `timeoutSeconds` | Agent 运行超时秒数 |
| `maxConcurrent` | 跨会话最大并行 Agent 运行数，默认 4 |
| `heartbeat.every` | 心跳间隔，`0m` 禁用，默认 30m |
| `compaction` | 上下文压缩配置，长会话会触发压缩 |
| `contextPruning` | 上下文修剪，修剪旧工具结果减少上下文大小 |
| `sandbox` | 沙箱配置，用于代码执行隔离 |

### Agent list <a id="agent-list"></a>

```json5
{
  agents: {
    list: [
      {
        id: "main",
        default: true,
        name: "Main Agent",
        workspace: "~/.openclaw/workspace",
        agentDir: "~/.openclaw/agents/main/agent",
        model: "anthropic/claude-opus-4-6",
        thinkingDefault: "high",
        reasoningDefault: "on",
        fastModeDefault: false,
        embeddedHarness: { runtime: "auto", fallback: "pi" },
        params: { cacheRetention: "none" },
        skills: ["docs-search"],
        identity: {
          name: "Samantha",
          theme: "helpful sloth",
          emoji: "🦥",
          avatar: "avatars/samantha.png",
        },
        groupChat: { mentionPatterns: ["@openclaw"] },
        sandbox: { mode: "off" },
        runtime: {
          type: "acp",
          acp: {
            agent: "codex",
            backend: "acpx",
            mode: "persistent",
            cwd: "/workspace/openclaw",
          },
        },
        subagents: { allowAgents: ["*"] },
        tools: {
          profile: "coding",
          allow: ["browser"],
          deny: ["canvas"],
          elevated: { enabled: true },
        },
      },
    ],
  },
}
```

| 配置项 | 说明 |
| ------ | ---- |
| `id` | 稳定的 Agent id（必需）|
| `default` | 是否是默认 Agent，多个设置了 default 第一个生效 |
| `model` | 覆盖默认模型 |
| `params` | 覆盖模型参数 |
| `skills` | 覆盖技能允许列表，空数组表示没有技能 |
| `identity` | 身份配置，用于回复前缀 |
| `tools.allow/deny` | 工具允许/拒绝列表 |

---

## Multi-agent Routing <a id="multi-agent-routing"></a>

```json5
{
  agents: {
    list: [
      { id: "home", default: true, workspace: "~/.openclaw/workspace-home" },
      { id: "work", workspace: "~/.openclaw/workspace-work" },
    ],
  },
  bindings: [
    { agentId: "home", match: { channel: "whatsapp", accountId: "personal" } },
    { agentId: "work", match: { channel: "whatsapp", accountId: "biz" } },
  ],
}
```

**绑定匹配顺序**（第一个匹配命中获胜）：

1. `match.peer`
2. `match.guildId`
3. `match.teamId`
4. `match.accountId`（精确匹配）
5. `match.accountId: "*"`（整个渠道）
6. 默认 Agent

---

## Session <a id="session"></a>

```json5
{
  session: {
    scope: "per-sender",
    dmScope: "main",
    identityLinks: {
      alice: ["telegram:123456789", "discord:987654321012345678"],
    },
    reset: {
      mode: "daily",
      atHour: 4,
      idleMinutes: 60,
    },
    resetByType: {
      thread: { mode: "daily", atHour: 4 },
      direct: { mode: "idle", idleMinutes: 240 },
      group: { mode: "idle", idleMinutes: 120 },
    },
    resetTriggers: ["/new", "/reset"],
    store: "~/.openclaw/agents/{agentId}/sessions/sessions.json",
    parentForkMaxTokens: 100000,
    maintenance: {
      mode: "warn",
      pruneAfter: "30d",
      maxEntries: 500,
      rotateBytes: "10mb",
      resetArchiveRetention: "30d",
      maxDiskBytes: "500mb",
      highWaterBytes: "400mb",
    },
    threadBindings: {
      enabled: true,
      idleHours: 24,
      maxAgeHours: 0,
    },
    agentToAgent: { maxPingPongTurns: 5 },
    sendPolicy: {
      rules: [{ action: "deny", match: { channel: "discord", chatType: "group" } }],
      default: "allow",
    },
  },
}
```

| 配置项 | 说明 |
| ------ | ---- |
| `scope` | 群组聊天的会话分组策略：`per-sender`（默认，每个发送者隔离）或 `global`（所有参与者共享）|
| `dmScope` | DM 分组：`main`, `per-peer`, `per-channel-peer`, `per-account-channel-peer` |
| `reset.mode` | 重置策略：`daily` 每天在 `atHour` 重置，`idle` 空闲 `idleMinutes` 后重置 |
| `maintenance.pruneAfter` | 不活跃会话多少天后删除，默认 30d |
| `maintenance.maxEntries` | `sessions.json` 最大条目数，默认 500 |
| `maintenance.rotateBytes` | `sessions.json` 超过多大轮转，默认 10mb |

---

## Messages <a id="messages"></a>

```json5
{
  messages: {
    responsePrefix: "🦞",
    ackReaction: "👀",
    ackReactionScope: "group-mentions",
    removeAckAfterReply: false,
    queue: {
      mode: "collect",
      debounceMs: 1000,
      cap: 20,
      drop: "summarize",
      byChannel: {
        whatsapp: "collect",
        telegram: "collect",
      },
    },
    inbound: {
      debounceMs: 2000,
      byChannel: {
        whatsapp: 5000,
        slack: 1500,
      },
    },
    tts: {
      auto: "always",
      mode: "final",
      provider: "elevenlabs",
      summaryModel: "openai/gpt-4.1-mini",
      maxTextLength: 4000,
      timeoutMs: 30000,
      elevenlabs: {
        apiKey: "elevenlabs_api_key",
        baseUrl: "https://api.elevenlabs.io",
        voiceId: "voice_id",
        modelId: "eleven_multilingual_v2",
        voiceSettings: {
          stability: 0.5,
          similarityBoost: 0.75,
        },
      },
      openai: {
        apiKey: "openai_api_key",
        baseUrl: "https://api.openai.com/v1",
        model: "gpt-4o-mini-tts",
        voice: "alloy",
      },
    },
  },
}
```

**响应前缀模板变量**：

| 变量 | 说明 | 示例 |
| ---- | ---- | ---- |
| `{model}` | 短模型名 | `claude-opus-4-6` |
| `{modelFull}` | 完整模型标识符 | `anthropic/claude-opus-4-6` |
| `{provider}` | 提供者名称 | `anthropic` |
| `{thinkingLevel}` | 当前思考级别 | `high`, `low`, `off` |
| `{identity.name}` | Agent 身份名称 | 同 `"auto"` |

---

## Talk <a id="talk"></a>

```json5
{
  talk: {
    provider: "elevenlabs",
    providers: {
      elevenlabs: {
        voiceId: "elevenlabs_voice_id",
        voiceAliases: {
          Clawd: "EXAVITQu4vr4xnSDxMaL",
          Roger: "CwhRBWXzGAHq8TQ4Fs17",
        },
        modelId: "eleven_v3",
        outputFormat: "mp3_44100_128",
        apiKey: "elevenlabs_api_key",
      },
    },
    silenceTimeoutMs: 1500,
    interruptOnSpeech: true,
  },
}
```

---

## Tools <a id="tools"></a>

```json5
{
  tools: {
    profile: "coding",
    allow: ["browser"],
    deny: ["canvas"],
    byProvider: {
      "google-antigravity": { profile: "minimal" },
      "openai/gpt-5.4": { allow: ["group:fs", "sessions_list"] },
    },
    elevated: {
      enabled: true,
      allowFrom: {
        whatsapp: ["+15555550123"],
        discord: ["123456789012345678"],
      },
    },
    exec: {
      backgroundMs: 10000,
      timeoutSec: 1800,
      cleanupMs: 1800000,
      notifyOnExit: true,
      notifyOnExitEmptySuccess: false,
    },
    loopDetection: {
      enabled: true,
      historySize: 30,
      warningThreshold: 10,
      criticalThreshold: 20,
      globalCircuitBreakerThreshold: 30,
      detectors: {
        genericRepeat: true,
        knownPollNoProgress: true,
        pingPong: true,
      },
    },
    web: {
      search: {
        enabled: true,
        apiKey: "brave_api_key",
        maxResults: 5,
        timeoutSeconds: 30,
        cacheTtlMinutes: 15,
      },
      fetch: {
        enabled: true,
        maxChars: 50000,
        timeoutSeconds: 30,
        cacheTtlMinutes: 15,
        readability: true,
      },
    },
    media: {
      concurrency: 2,
      audio: {
        enabled: true,
        maxBytes: 20971520,
        scope: {
          default: "deny",
          rules: [{ action: "allow", match: { chatType: "direct" } }],
        },
        models: [
          { provider: "openai", model: "gpt-4o-mini-transcribe" },
          { type: "cli", command: "whisper", args: ["--model", "base", "{{MediaPath}}"] },
        ],
      },
      video: {
        enabled: true,
        maxBytes: 52428800,
        models: [{ provider: "google", model: "gemini-3-flash-preview" }],
      },
    },
    agentToAgent: {
      enabled: false,
      allow: ["home", "work"],
    },
    sessions: {
      visibility: "tree",
    },
    sessions_spawn: {
      attachments: {
        enabled: false,
        maxTotalBytes: 5242880,
        maxFiles: 50,
        maxFileBytes: 1048576,
        retainOnSessionKeep: false,
      },
    },
    experimental: {
      planTool: true,
    },
  },
}
```

**工具 profiles**：

| Profile | 包含 |
| ------- | ---- |
| `minimal` | 只有 `session_status` |
| `coding` | `group:fs`, `group:runtime`, `group:web`, `group:sessions`, `group:memory`, `cron`, `image`, `image_generate`, `video_generate` |
| `messaging` | `group:messaging`, `sessions_list`, `sessions_history`, `sessions_send`, `session_status` |
| `full` | 无限制 |

**工具 groups**：

| Group | 工具 |
| ----- | ---- |
| `group:runtime` | `exec`, `process` |
| `group:fs` | `read`, `write`, `edit`, `apply_patch` |
| `group:sessions` | `sessions_list`, `sessions_history`, `sessions_send`, `sessions_spawn`, `session_status` |
| `group:memory` | `memory_search`, `memory_get` |
| `group:web` | `web_search`, `x_search`, `web_fetch` |
| `group:ui` | `browser`, `canvas` |
| `group:automation` | `cron`, `gateway` |
| `group:messaging` | `message` |
| `group:media` | `image`, `image_generate`, `video_generate`, `tts` |

---

## Custom providers and base URLs <a id="custom-providers"></a>

```json5
{
  models: {
    mode: "merge",
    providers: {
      "custom-proxy": {
        baseUrl: "http://localhost:4000/v1",
        apiKey: "LITELLM_KEY",
        api: "openai-completions",
        models: [
          {
            id: "llama-3.1-8b",
            name: "Llama 3.1 8B",
            reasoning: false,
            input: ["text"],
          },
        ],
      },
    },
  },
}
```

| 配置项 | 说明 |
| ------ | ---- |
| `mode` | `merge`（默认，合并到内置目录）或 `replace`（完全替换）|
| `baseUrl` | 自定义 API 端点 |
| `api` | API 类型：`openai-completions`, `openai-responses`, `anthropic-messages`, `google-generative-ai` |
| `models[].id` | 模型 ID |
| `models[].name` | 显示名称 |
| `models[].reasoning` | 是否支持推理 |
| `models[].input` | 支持的输入类型：`text`, `image`, `audio`, `video` |

---

## 完整示例配置骨架

```json5
{
  channels: {
    defaults: {
      groupPolicy: "allowlist",
    },
    whatsapp: {
      enabled: true,
      dmPolicy: "pairing",
      allowFrom: ["+15555550123"],
    },
    telegram: {
      enabled: true,
      botToken: "YOUR_TOKEN",
      dmPolicy: "pairing",
      allowFrom: ["tg:123456789"],
    },
    discord: {
      enabled: true,
      token: "YOUR_TOKEN",
      dmPolicy: "pairing",
      allowFrom: ["123456789012345678"],
    },
  },
  commands: {
    ownerAllowFrom: ["discord:123456789012345678"],
  },
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: ["openai/gpt-5.4"],
      },
    },
    list: [
      {
        id: "main",
        default: true,
        name: "Main Agent",
      },
    ],
  },
  bindings: [
  ],
  session: {
  },
  messages: {
  },
  tools: {
    profile: "coding",
  },
}
```

---

## 注意事项

1. **所有字段都是可选的**，OpenClaw 会使用合理的默认值
2. **JSON5 格式**：支持注释 `//` 和尾随逗号，更容易编辑
3. **环境变量**：可以使用 `"${API_KEY}"` 语法从环境变量读取密钥
4. **热重载**：保存 `openclaw.json` 后 OpenClaw 自动重载，不需要重启
5. **配置验证**：启动时会验证配置，有错误会立即退出并提示

## 下一步

- 回到 [首页](./index.md) 看完整目录
