# 03 - Agent 配置详解

本文档基于 OpenClaw 版本 **2026.4.14**。

## 概述

在 OpenClaw 中，**Agent** 是执行 LLM 对话和工具调用的核心单元。每个 Agent 都有独立的配置，可以根据不同的使用场景进行定制。

本文档详细讲解 Agent 配置的每个选项及其作用。

## 目录

- [Agents 配置结构](#structure)
- [Agent 默认配置 (defaults)](#defaults)
  - [基础路径配置](#basic paths)
  - [引导与上下文注入](#bootstrap)
  - [模型配置](#model-config)
  - [时间与时区](#time)
  - [媒体处理](#media)
  - [行为默认值](#defaults-2)
  - [并发与超时](#concurrency)
  - [心跳配置](#heartbeat)
  - [上下文压缩 (compaction)](#compaction)
  - [上下文修剪 (contextPruning)](#context-pruning)
  - [流式输出分块 (blockStreaming)](#block-streaming)
  - [人工延迟 (humanDelay)](#human-delay)
  - [打字机效果 (typingMode)](#typing-mode)
  - [沙箱配置 (sandbox)](#sandbox)
- [Agent 列表配置 (list)](#agent-list)
  - [基础标识配置](#basic-id)
  - [覆盖默认配置](#override-defaults)
  - [身份配置 (identity)](#identity)
  - [群组聊天配置 (groupChat)](#group-chat)
  - [运行时配置 (runtime)](#runtime)
  - [子代理配置 (subagents)](#subagents)
  - [工具权限配置 (tools)](#tools-config)
- [完整配置示例](#full-example)
- [常见用例配置](#common-use-cases)

---

## Agents 配置结构 <a id="structure"></a>

Agents 配置位于 `openclaw.json` 的顶级 `agents` 节点下：

```json5
{
  agents: {
    defaults: {
      // 所有 Agent 共享的默认配置
      // 每个具体 Agent 可以覆盖这些配置
    },
    list: [
      // Agent 定义列表，每个元素是一个 Agent 配置
      {
        id: "main",
        default: true,
        // ... 其他配置
      },
      {
        id: "coding",
        // ... 其他配置
      },
    ],
  },
}
```

- **defaults**：所有 Agent 的默认值，未覆盖则使用此配置
- **list**：定义具体的 Agent 列表，每个 Agent 有独立的配置

---

## Agent 默认配置 (defaults) <a id="defaults"></a>

`agents.defaults` 定义所有 Agent 共享的默认配置。当具体 Agent 没有设置某个选项时，使用此处的值。

### 基础路径配置 <a id="basic paths"></a>

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      repoRoot: "~/Projects/openclaw",
      agentDir: "~/.openclaw/agents/{id}",
      skipBootstrap: false,
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `workspace` | string | `~/.openclaw/workspace` | 默认工作区路径，文件工具操作的基准目录 |
| `repoRoot` | string | - | 可选的仓库根目录，会显示在 system prompt 的 Runtime 行，帮助 LLM 了解代码位置 |
| `agentDir` | string | `~/.openclaw/agents/{id}` | Agent 数据目录，用于存储持久化数据、记忆等。`{id}` 会被替换为 Agent ID |
| `skipBootstrap` | boolean | `false` | 是否跳过引导文件加载。引导文件指 `agent.md`、`redlines.md` 等预加载到上下文的文件 |

### 引导与上下文注入 <a id="bootstrap"></a>

```json5
{
  agents: {
    defaults: {
      contextInjection: "always",
      bootstrapMaxChars: 20000,
      bootstrapTotalMaxChars: 150000,
      bootstrapPromptTruncationWarning: "once",
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `contextInjection` | enum | `always` | 上下文注入时机：<br>`always` - 每次对话都注入<br>`first_message` - 仅第一次对话注入 |
| `bootstrapMaxChars` | number | `20000` | **单个**引导文件最大字符数，超出会截断 |
| `bootstrapTotalMaxChars` | number | `150000` | **所有**引导文件总字符数上限，超出会截断 |
| `bootstrapPromptTruncationWarning` | enum | `once` | 截断时是否警告：<br>`once` - 每个会话只警告一次<br>`always` - 每次截断都警告<br>`off` - 不警告 |

**引导文件说明：**

OpenClaw 会自动从 `agentDir` 加载以下文件：

- `agent.md` - Agent 自定义系统提示
- `redlines.md` - 红线规则（禁止做的事）
- `HEARTBEAT.md` - 心跳任务提示
- `bootstrap/` 目录下的所有文件

这些文件会在对话开始前注入到上下文中。

### 模型配置 <a id="model-config"></a>

```json5
{
  agents: {
    defaults: {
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
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `model.primary` | string | - | 主模型 ID，格式 `provider/model_name` |
| `model.fallbacks` | string[] | `[]` | 备用模型列表，主模型失败时按顺序重试 |
| `imageModel` | object | - | 视觉理解模型（处理图片输入） |
| `imageGenerationModel` | object | - | 图片生成模型（文生图、图生图） |
| `videoGenerationModel` | object | - | 视频生成模型 |
| `pdfModel` | object | - | PDF 处理模型（分析 PDF 内容） |
| `params` | object | `{}` | 全局模型参数，会传递给底层提供商。比如 `{ temperature: 0.7, max_tokens: 4096 }` |
| `embeddedHarness.runtime` | string | `auto` | 嵌入式 harness 运行时，`auto` 自动检测 |
| `embeddedHarness.fallback` | string | `pi` | 兜底运行时 |

**模型回退机制：**

当主模型调用失败（网络错误、过载、超时等），OpenClaw 会自动按顺序尝试 `fallbacks` 列表中的模型，直到成功或全部失败。

**模型格式示例：**

```
anthropic/claude-opus-4-6
openai/gpt-5.4
google/gemini-3-pro
minimax/MiniMax-M2.7
openrouter/anthropic/claude-sonnet-4
```

### 图片与媒体处理 <a id="media"></a>

```json5
{
  agents: {
    defaults: {
      imageMaxDimensionPx: 1200,
      pdfMaxBytesMb: 10,
      pdfMaxPages: 20,
      mediaMaxMb: 5,
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `imageMaxDimensionPx` | number | `1200` | 图片最长边最大像素，超出会缩放。降低可减少 token 消耗 |
| `pdfMaxBytesMb` | number | `10` | PDF 文件最大体积（MB），超出会拒绝处理 |
| `pdfMaxPages` | number | `20` | PDF 最大页数，超出会拒绝处理 |
| `mediaMaxMb` | number | `5` | 普通媒体文件最大体积（MB） |

缩放图片是为了控制 token 数量。如果需要更高精度，可以增大到 `1600` 或 `2000`。

### 时间与时区 <a id="time"></a>

```json5
{
  agents: {
    defaults: {
      userTimezone: "America/Chicago",
      timeFormat: "auto",
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `userTimezone` | string | 服务器本地时区 | 用户所在时区，格式为 IANA 时区名，比如 `Asia/Shanghai`、`Europe/London` |
| `timeFormat` | string | `auto` | 时间格式，`auto` 根据语言自动选择 |

时区会影响：
- System prompt 中的当前时间
- 定时任务触发时间
- 会话重置时间

**常用时区：**

- 中国北京时间：`Asia/Shanghai`
- 美国纽约：`America/New_York`
- 美国芝加哥：`America/Chicago`
- 英国伦敦：`Europe/London`
- 日本东京：`Asia/Tokyo`

### 行为默认值 <a id="defaults-2"></a>

```json5
{
  agents: {
    defaults: {
      thinkingDefault: "low",
      verboseDefault: "off",
      elevatedDefault: "on",
      contextTokens: 200000,
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `thinkingDefault` | enum | `low` | 默认思考深度：<br>`off` - 关闭<br>`minimal` - 最少<br>`low` - 低<br>`medium` - 中<br>`high` - 高<br>`xhigh` - 极高<br>`adaptive` - 自适应 |
| `verboseDefault` | enum | `off` | 默认详细输出级别：<br>`off` - 关闭<br>`on` - 打开<br>`full` - 完整 |
| `elevatedDefault` | enum | `on` | 默认高级权限：<br>`off` - 关闭<br>`on` - 打开<br>`ask` - 每次询问<br>`full` - 完全开放 |
| `contextTokens` | number | `200000` | 上下文最大 token 数，到达后触发压缩。此值应小于模型实际上下文窗口 |

**thinking（思考）：**

思考深度控制 LLM 在回答前是否进行内部推理思考。越高思考深度通常质量越好，但耗时更长、消耗更多 token。

**elevated（高级权限）：**

高级权限允许执行危险操作（如写入文件、执行命令）。可以设置为 `ask` 让用户每次确认。

### 并发与超时 <a id="concurrency"></a>

```json5
{
  agents: {
    defaults: {
      timeoutSeconds: 600,
      maxConcurrent: 3,
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `timeoutSeconds` | number | `600` | Agent 运行超时（秒），超时后强制终止 |
| `maxConcurrent` | number | `4` | 所有会话中最大并行运行的 Agent 任务数，超出会排队 |

`maxConcurrent` 限制全局并行度，保护 API 配额和服务器资源。

### 心跳配置 <a id="heartbeat"></a>

```json5
{
  agents: {
    defaults: {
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
    },
  },
}
```

心跳是定期唤醒 Agent 自动执行任务的机制。

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `every` | duration | - | 心跳间隔，比如 `30m`、`1h`、`6h`，`0m` 禁用 |
| `model` | string | - | 运行心跳使用的模型，默认使用 agent 主模型 |
| `includeReasoning` | boolean | `false` | 是否在心跳中包含推理历史 |
| `includeSystemPromptSection` | boolean | `true` | 是否包含系统提示部分 |
| `lightContext` | boolean | `false` | 使用轻量上下文，减少 token |
| `isolatedSession` | boolean | `false` | 是否在独立会话运行 |
| `session` | string | `main` | 目标会话 ID |
| `to` | string | - | 发送结果到哪个用户（Peer ID） |
| `directPolicy` | enum | `allow` | 直接发送策略 |
| `target` | enum | `none` | 目标：`none` 不发送，`to` 发送到指定用户 |
| `prompt` | string | - | 自定义心跳提示 |
| `ackMaxChars` | number | `300` | 确认消息最大字符数 |
| `suppressToolErrorWarnings` | boolean | `false` | 是否抑制工具错误警告 |
| `timeoutSeconds` | number | `45` | 心跳超时秒数 |

**典型用途：**

- 定期整理记忆
- 每日总结
- 监控系统状态
- 定时提醒

### 上下文压缩 (compaction) <a id="compaction"></a>

当对话上下文过长，接近 `contextTokens` 限制时，OpenClaw 会自动触发上下文压缩，总结旧内容减少 token 消耗。

```json5
{
  agents: {
    defaults: {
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
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `mode` | enum | `safeguard` | 压缩模式：<br>`off` - 禁用压缩<br>`safeguard` - 达到限制才压缩<br>`aggressive` - 积极压缩 |
| `timeoutSeconds` | number | `900` | 压缩超时秒数 |
| `reserveTokensFloor` | number | `24000` | 压缩后保留至少这么多 token 给新对话 |
| `identifierPolicy` | enum | `strict` | 标识符策略，压缩时如何处理 ID、地址等 |
| `identifierInstructions` | string | - | 自定义标识符保留指令 |
| `postCompactionSections` | string[] | - | 压缩后需要重新保留完整内容的章节 |
| `model` | string | - | 用于压缩的模型，默认使用当前 agent 模型 |
| `notifyUser` | boolean | `false` | 压缩时是否通知用户 |
| `memoryFlush.enabled` | boolean | `true` | 压缩前是否提示 Agent 将记忆写入持久存储 |
| `memoryFlush.softThresholdTokens` | number | `6000` | 距离限制还有多少 token 时触发记忆写入提示 |
| `memoryFlush.systemPrompt` | string | - | 自定义记忆写入提示 |

压缩不会丢失重要信息，但会改变原文，以 LLM 总结形式保留。

### 上下文修剪 (contextPruning) <a id="context-pruning"></a>

上下文修剪是另一种上下文大小控制策略，主要修剪旧的工具结果。

```json5
{
  agents: {
    defaults: {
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
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `mode` | enum | `cache-ttl` | 修剪模式：<br>`off` - 禁用<br>`cache-ttl` - 基于 TTL 修剪旧内容 |
| `ttl` | duration | `1h` | 内容存活时间，超过此时间的工具结果可能被修剪 |
| `keepLastAssistants` | number | `3` | 保留最后 N 轮助手回复不修剪 |
| `softTrimRatio` | number | `0.3` | 软修剪比例 |
| `hardClearRatio` | number | `0.5` | 硬清除比例 |
| `minPrunableToolChars` | number | `50000` | 工具结果最少多少字符才考虑修剪 |
| `softTrim.maxChars` | number | `4000` | 软修剪后最大字符数 |
| `softTrim.headChars` | number | `1500` | 保留头部字符数 |
| `softTrim.tailChars` | number | `1500` | 保留尾部字符数 |
| `hardClear.enabled` | boolean | `true` | 是否允许完全清除 |
| `hardClear.placeholder` | string | - | 清除后显示占位符 |
| `tools.deny` | string[] | `[]` | 始终修剪哪些工具 |

**与 compaction 的区别：**

- **compaction**：由 LLM 主动总结整个上下文，质量高但消耗 token 和时间
- **contextPruning**：基于规则裁剪工具结果，速度快不消耗额外 token

通常两者配合使用。

### 流式输出分块 (blockStreaming) <a id="block-streaming"></a>

某些渠道对单条消息长度有限制，可以将长回复分块发送。

```json5
{
  agents: {
    defaults: {
      blockStreamingDefault: "off",
      blockStreamingBreak: "text_end",
      blockStreamingChunk: { minChars: 800, maxChars: 1200 },
      blockStreamingCoalesce: { idleMs: 1000 },
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `blockStreamingDefault` | enum | `off` | 默认是否分块：`on` / `off` |
| `blockStreamingBreak` | enum | `text_end` | 断句位置：`text_end` 在文本结束处分段 |
| `blockStreamingChunk.minChars` | number | `800` | 每块最小字符数 |
| `blockStreamingChunk.maxChars` | number | `1200` | 每块最大字符数 |
| `blockStreamingCoalesce.idleMs` | number | `1000` | 空闲多久后发送当前块 |

### 人工延迟 (humanDelay) <a id="human-delay"></a>

模拟人类打字延迟，使回复看起来更自然。

```json5
{
  agents: {
    defaults: {
      humanDelay: { mode: "natural" },
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `humanDelay.mode` | enum | `natural` | 延迟模式：<br>`off` - 关闭<br>`natural` - 自然模拟 |

### 打字机效果 (typingMode) <a id="typing-mode"></a>

```json5
{
  agents: {
    defaults: {
      typingMode: "instant",
      typingIntervalSeconds: 6,
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `typingMode` | enum | `instant` | 发送模式：<br>`instant` - 立即发送完整内容<br>`interval` - 间隔分段发送 |
| `typingIntervalSeconds` | number | `6` | 分段发送间隔秒数 |

### 沙箱配置 (sandbox) <a id="sandbox"></a>

沙箱为代码执行提供隔离环境，防止代码危害主系统。

```json5
{
  agents: {
    defaults: {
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

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `mode` | enum | `non-main` | 沙箱模式：<br>`off` - 禁用<br>`on` - 始终启用<br>`non-main` - 仅子代理启用 |
| `backend` | enum | `docker` | 后端：`docker` / `ssh` |
| `scope` | enum | `agent` | 沙箱范围：<br>`agent` - Agent 独享<br>`session` - 会话独享<br>`shared` - 全代理共享 |
| `workspaceAccess` | enum | `none` | 主工作区访问：<br>`none` - 不允许<br>`read` - 只读<br>`readwrite` - 读写 |
| `workspaceRoot` | string | - | 沙箱工作区根目录 |
| `docker.image` | string | `openclaw-sandbox:bookworm-slim` | Docker 镜像名 |
| `docker.containerPrefix` | string | `openclaw-sbx-` | 容器名前缀 |
| `docker.workdir` | string | `/workspace` | 容器内工作目录 |
| `docker.readOnlyRoot` | boolean | `true` | 根文件系统只读 |
| `docker.tmpfs` | string[] | - | 用 tmpfs 挂载的目录 |
| `docker.network` | string | `none` | 网络权限：`none` / `bridge` |
| `docker.user` | string | `1000:1000` | UID:GID |
| `docker.capDrop` | string[] | `["ALL"]` | 删除的能力 |
| `docker.env` | object | - | 环境变量 |
| `docker.setupCommand` | string | - | 容器启动后运行的安装命令 |
| `docker.pidsLimit` | number | `256` | 进程数限制 |
| `docker.memory` | string | `1g` | 内存限制 |
| `docker.memorySwap` | string | `2g` | 交换分区限制 |
| `docker.cpus` | number | `1` | CPU 核数限制 |
| `ssh.target` | string | - | SSH 目标 `user@host:port` |
| `ssh.command` | string | `ssh` | SSH 命令 |
| `ssh.workspaceRoot` | string | - | 远程工作区根目录 |
| `ssh.strictHostKeyChecking` | boolean | `true` | 是否严格检查主机密钥 |
| `browser.enabled` | boolean | `false` | 是否启用浏览器沙箱 |
| `browser.image` | string | - | 浏览器沙箱镜像 |
| `browser.cdpPort` | number | `9222` | Chrome DevTools 端口 |
| `browser.vncPort` | number | `5900` | VNC 端口 |
| `browser.headless` | boolean | `false` | 是否无头模式 |
| `browser.enableNoVnc` | boolean | `true` | 是否启用 noVnc |
| `prune.idleHours` | number | `24` | 空闲多少小时后清理 |
| `prune.maxAgeDays` | number | `7` | 最大保存天数 |

**安全说明：**

默认配置下，沙箱：
- 根文件系统只读
- 无网络
- 所有能力被删除
- 内存限制 1GB
- 只允许有限数量进程

这提供了很高的安全性，即使执行恶意代码也很难逃逸。

---

## Agent 列表配置 (list) <a id="agent-list"></a>

`agents.list` 是一个数组，每个元素定义一个具体的 Agent。

### 基础标识配置 <a id="basic-id"></a>

```json5
{
  agents: {
    list: [
      {
        id: "main",
        default: true,
        name: "Main Agent",
        enabled: true,
      },
    ],
  },
}
```

| 配置项 | 类型 | 必需 | 默认值 | 说明 |
| ------ | ---- | ---- | ------ | ---- |
| `id` | string | **是** | - | 稳定的 Agent ID，用于路由。只能包含字母、数字、连字符 |
| `default` | boolean | 否 | `false` | 是否是默认 Agent。多个设置了 `default` 时，第一个生效 |
| `name` | string | 否 | 同 `id` | Agent 显示名称 |
| `enabled` | boolean | 否 | `true` | 是否启用，禁用后不会被使用 |

### 覆盖默认配置 <a id="override-defaults"></a>

在 `defaults` 中定义的**所有配置项**，都可以在具体 Agent 中覆盖：

```json5
{
  agents: {
    defaults: {
      model: { primary: "anthropic/claude-opus-4-6" },
      thinkingDefault: "low",
      sandbox: { mode: "non-main" },
    },
    list: [
      {
        id: "fast",
        default: false,
        // 覆盖模型
        model: { primary: "anthropic/claude-sonnet-4-6" },
        // 覆盖思考深度
        thinkingDefault: "off",
        // 覆盖沙箱
        sandbox: { mode: "off" },
      },
    ],
  },
}
```

支持覆盖所有选项：
- `workspace`、`repoRoot`、`agentDir`
- `model`、`imageModel` 等模型配置
- `skills` - 技能允许列表
- `thinkingDefault`、`verboseDefault`、`elevatedDefault`
- `compaction`、`contextPruning`
- `sandbox`
- 等等...

### 技能配置 <a id="skills"></a>

```json5
{
  agents: {
    list: [
      {
        id: "main",
        skills: ["docs-search", "github", "weather"],
      },
    ],
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `skills` | string[] | - | 允许的技能列表。不设置表示使用全局默认，空数组表示没有技能 |

技能是由插件或模块提供的特定能力集合。只有在允许列表中的技能才能被 Agent 使用。

### 身份配置 (identity) <a id="identity"></a>

```json5
{
  agents: {
    list: [
      {
        id: "main",
        identity: {
          name: "Samantha",
          theme: "helpful sloth",
          emoji: "🦥",
          avatar: "avatars/samantha.png",
        },
      },
    ],
  },
}
```

身份配置用于：
- 响应前缀显示
- 多 Agent 对话中标识自己

| 配置项 | 类型 | 说明 |
| ------ | ---- | ---- |
| `identity.name` | string | 身份名称 |
| `identity.theme` | string | 主题描述，一句话描述性格 |
| `identity.emoji` | string | Emoji 图标 |
| `identity.avatar` | string | 头像图片路径 |

### 群组聊天配置 (groupChat) <a id="group-chat"></a>

```json5
{
  agents: {
    list: [
      {
        id: "main",
        groupChat: {
          mentionPatterns: ["@openclaw", "@bot"],
          alwaysOn: false,
        },
      },
    ],
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `groupChat.mentionPatterns` | string[] | - | 需要提及才能触发的模式列表 |
| `groupChat.alwaysOn` | boolean | `false` | 是否始终监听所有消息 |

在群组聊天中，通常需要提及（@）Bot 才会回应。`mentionPatterns` 定义哪些模式会被识别为提及。

如果设置 `alwaysOn: true`，Agent 会回应群组中所有消息。

### 运行时配置 (runtime) <a id="runtime"></a>

Agent 可以运行在外部 ACP（Agent Connect Protocol）服务上。

```json5
{
  agents: {
    list: [
      {
        id: "main",
        runtime: {
          type: "acp",
          acp: {
            agent: "codex",
            backend: "acpx",
            mode: "persistent",
            cwd: "/workspace/openclaw",
            env: { "KEY": "value" },
          },
        },
      },
    ],
  },
}
```

| 配置项 | 类型 | 说明 |
| ------ | ---- | ---- |
| `runtime.type` | enum | 运行时类型，目前支持 `acp` |
| `runtime.acp.agent` | string | 远程 Agent ID |
| `runtime.acp.backend` | string | ACP 后端名称 |
| `runtime.acp.mode` | enum | `persistent` / `one-shot` |
| `runtime.acp.cwd` | string | 工作目录 |
| `runtime.acp.env` | object | 环境变量 |

如果不配置 `runtime`，Agent 在 OpenClaw 进程内运行。

### 子代理配置 (subagents) <a id="subagents"></a>

配置当前 Agent 允许生成哪些子代理。

```json5
{
  agents: {
    list: [
      {
        id: "main",
        subagents: {
          allowAgents: ["*"],
          denyAgents: ["secure"],
          maxDepth: 3,
        },
      },
    ],
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `subagents.allowAgents` | string[] | - | 允许生成的 Agent ID 列表，`["*"]` 允许全部 |
| `subagents.denyAgents` | string[] | `[]` | 禁止生成的 Agent ID 列表 |
| `subagents.maxDepth` | number | `3` | 最大嵌套深度，防止无限递归 |

允许 Agent 生成并委派任务给其他子 Agent。

### 工具权限配置 (tools) <a id="tools-config"></a>

```json5
{
  agents: {
    list: [
      {
        id: "main",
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

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `tools.profile` | string | - | 工具配置文件，可选：`minimal`、`coding`、`messaging`、`full` |
| `tools.allow` | string[] | `[]` | 额外允许的工具/工具组 |
| `tools.deny` | string[] | `[]` | 禁止的工具/工具组 |
| `tools.elevated.enabled` | boolean | - | 是否启用高级权限工具 |

**工具 profile 说明：**

| Profile | 包含工具组 | 使用场景 |
| ------- | --------- | -------- |
| `minimal` | 只有 `session_status` | 简单对话 |
| `coding` | `group:fs`, `group:runtime`, `group:web`, `group:sessions`, `group:memory` | 代码开发 |
| `messaging` | `group:messaging`, `sessions_list` 等 | 消息转发 |
| `full` | 全部工具 | 完全开放 |

**工具分组：**

| Group | 工具类型 |
| ----- | -------- |
| `group:runtime` | `exec`（执行命令）、`process` |
| `group:fs` | `read`、`write`、`edit`（文件操作）|
| `group:sessions` | 会话管理相关 |
| `group:memory` | 记忆搜索、读取 |
| `group:web` | 网页搜索、获取 |
| `group:ui` | 浏览器、画布 |
| `group:automation` | 定时任务、网关管理 |
| `group:messaging` | 消息发送 |
| `group:media` | 图片生成、语音转文字 |

权限检查顺序：`deny` > `allow` > profile 默认。

---

## 完整配置示例 <a id="full-example"></a>

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      skills: ["github"],
      contextInjection: "always",
      bootstrapMaxChars: 20000,
      bootstrapTotalMaxChars: 150000,
      imageMaxDimensionPx: 1200,
      userTimezone: "Asia/Shanghai",
      model: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: ["openai/gpt-5.4"],
      },
      imageModel: {
        primary: "openai/gpt-5o",
      },
      thinkingDefault: "low",
      verboseDefault: "off",
      elevatedDefault: "on",
      timeoutSeconds: 600,
      maxConcurrent: 3,
      compaction: {
        mode: "safeguard",
        reserveTokensFloor: 24000,
        memoryFlush: {
          enabled: true,
          softThresholdTokens: 6000,
        },
      },
      contextPruning: {
        mode: "cache-ttl",
        ttl: "1h",
      },
      sandbox: {
        mode: "non-main",
        backend: "docker",
        scope: "agent",
        workspaceAccess: "none",
      },
    },
    list: [
      {
        id: "main",
        default: true,
        name: "主助手",
        workspace: "~/.openclaw/workspace-main",
        model: { primary: "anthropic/claude-opus-4-6" },
        thinkingDefault: "high",
        identity: {
          name: "OpenClaw",
          emoji: "🦀",
          theme: "capable AI assistant",
        },
        skills: ["docs-search", "github", "websearch"],
        groupChat: {
          mentionPatterns: ["@openclaw"],
        },
        tools: {
          profile: "coding",
          allow: ["browser"],
          elevated: { enabled: true },
        },
        subagents: {
          allowAgents: ["*"],
          maxDepth: 3,
        },
        sandbox: { mode: "non-main" },
      },
      {
        id: "fast",
        name: "快速回复",
        model: { primary: "anthropic/claude-sonnet-4-6" },
        thinkingDefault: "low",
        tools: {
          profile: "minimal",
        },
        sandbox: { mode: "off" },
      },
      {
        id: "coder",
        name: "代码专家",
        workspace: "~/Projects",
        repoRoot: "~/Projects",
        model: { primary: "anthropic/claude-opus-4-6" },
        thinkingDefault: "high",
        elevatedDefault: "on",
        tools: {
          profile: "coding",
          allow: ["browser", "group:runtime"],
        },
        sandbox: { mode: "on" },
      },
    ],
  },
}
```

---

## 常见用例配置 <a id="common-use-cases"></a>

### 场景 1：追求质量的主助手

```json5
{
  id: "main",
  default: true,
  model: { primary: "anthropic/claude-opus-4-6" },
  thinkingDefault: "high",
  elevatedDefault: "on",
  tools: { profile: "coding" },
  contextTokens: 200000,
}
```

### 场景 2：快速响应助手

```json5
{
  id: "fast",
  model: { primary: "anthropic/claude-sonnet-4-6" },
  thinkingDefault: "low",
  tools: { profile: "minimal" },
  timeoutSeconds: 120,
  sandbox: { mode: "off" },
}
```

### 场景 3：专门的代码开发 Agent

```json5
{
  id: "coder",
  workspace: "~/code/project",
  repoRoot: "~/code/project",
  model: { primary: "anthropic/claude-opus-4-6" },
  thinkingDefault: "high",
  elevatedDefault: "on",
  tools: {
    profile: "coding",
    allow: ["group:runtime", "browser"],
  },
  sandbox: { mode: "on" },
}
```

### 场景 4：只读文档问答

```json5
{
  id: "docs",
  skills: ["docs-search"],
  thinkingDefault: "medium",
  elevatedDefault: "off",
  tools: {
    profile: "minimal",
    allow: ["docs-search"],
    deny: ["group:fs", "group:runtime"],
  },
  sandbox: { mode: "off" },
}
```

---

## 下一步

- 回到 [首页](./index.md) 看完整目录
- 查看 [openclaw.json 完整配置项参考](./02-openclawjson-config.md) 了解其他配置
