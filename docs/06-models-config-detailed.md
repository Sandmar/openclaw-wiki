# 06 - Models 配置详解

本文档基于 OpenClaw 版本 **2026.4.14**。

## 概述

在 OpenClaw 中，**Models**（模型）配置用于定义全局 LLM 提供商和模型参数。OpenClaw 通过 [LiteLLM](https://docs.litellm.ai/) 统一接口支持上百种 LLM 模型，涵盖主流云服务、开源自托管等多种部署方式。

本文档详细讲解 Models 全局配置的每个选项及其作用。

## 目录

- [Models 配置结构](#structure)
- [全局默认参数](#global-defaults)
- [提供商配置详解](#provider-config)
  - [OpenAI](#openai)
  - [Anthropic](#anthropic)
  - [Google Gemini](#gemini)
  - [OpenRouter](#openrouter)
  - [MiniMax](#minimax)
  - [通义千问（DashScope）](#dashscope)
  - [豆包（Doubao）](#doubao)
  - [Ollama（本地开源）](#ollama)
  - [DeepSeek](#deepseek)
  - [Azure OpenAI](#azure)
  - [Amazon Bedrock](#bedrock)
  - [Vertex AI（Google Cloud）](#vertex)
- [模型回退链](#fallback-chain)
- [全局参数覆盖](#params-override)
- [速率限制配置](#rate-limit)
- [自定义模型路由](#routing)
- [完整配置示例](#full-example)
- [常见用例配置](#common-use-cases)

---

## Models 配置结构 <a id="structure"></a>

Models 配置位于 `openclaw.json` 的顶级 `models` 节点下：

```json5
{
  models: {
    defaults: {
      // 全局默认参数，应用于所有模型
      params: {
        temperature: 0.7,
        max_tokens: 4096,
      },
    },
    providers: {
      // 按提供商配置 API 密钥等信息
      openai: {
        api_key: "${OPENAI_API_KEY}",
      },
      anthropic: {
        api_key: "${ANTHROPIC_API_KEY}",
      },
    },
    routing: {
      // 自定义路由规则
    },
  },
}
```

- **defaults**：全局默认参数，所有模型继承后可覆盖
- **providers**：提供商级别配置（API 密钥、基础 URL 等
- **routing**：自定义路由和回退规则

---

## 全局默认参数 <a id="global-defaults"></a>

`models.defaults.params` 定义所有模型共享的默认参数。这些参数会传递给 LLM 提供商。

```json5
{
  models: {
    defaults: {
      params: {
        temperature: 0.7,
        max_tokens: 4096,
        top_p: 1.0,
        frequency_penalty: 0.0,
        presence_penalty: 0.0,
        cacheRetention: "auto",
      },
      timeoutSeconds: 120,
      maxRetries: 2,
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `params.temperature` | number | `0.7` | 温度，控制随机性 |
| `params.max_tokens` | number | `4096` | 最大生成 token 数 |
| `params.top_p` | number | `1.0` | 核采样阈值 |
| `params.frequency_penalty` | number | `0.0` | 频率惩罚 |
| `params.presence_penalty` | number | `0.0` | 存在惩罚 |
| `params.cacheRetention` | string | `auto` | 提示缓存保留策略：`auto` / `short` / `long` |
| `timeoutSeconds` | number | `120` | 请求超时秒数 |
| `maxRetries` | number | `2` | 最大重试次数 |

**cacheRetention 说明：**

- `short`：提示缓存会较快过期，适合高频变化场景
- `long`：提示缓存保留更长时间，减少重复计算，节省 tokens
- `auto`：根据模型自动选择

Agent 级别可以覆盖全局参数：

```json5
{
  agents: {
    defaults: {
      params: {
        temperature: 0.5,
        cacheRetention: "long",
      },
    },
  },
}
```

单个模型也可以覆盖：

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-opus-4-6",
        params: {
          temperature: 0.8,
          max_tokens: 8192,
        },
      },
    },
  },
}
```

优先级：`Agent 模型参数` > `Agent 全局 params` > `models.defaults.params`。

---

## 提供商配置详解 <a id="provider-config"></a>

每个提供商在 `models.providers` 下配置。格式为：`models.providers.<provider_name>`。

### OpenAI <a id="openai"></a>

```json5
{
  models: {
    providers: {
      openai: {
        api_key: "${OPENAI_API_KEY}",
        organization_id: "${OPENAI_ORG_ID}",
        base_url: "https://api.openai.com/v1",
        timeout: 120,
      },
    },
  },
}
```

| 配置项 | 类型 | 必需 | 说明 |
| ------ | ---- | ---- | ---- |
| `api_key` | string | **是** | OpenAI API 密钥 |
| `organization_id` | string | 否 | 组织 ID |
| `base_url` | string | 否 | 自定义 API 地址 |

**常用模型：**

- `openai/gpt-5.4`
- `openai/gpt-5.4-mini`
- `openai/gpt-image-1`（图片生成）
- `openai/gpt-4o`

### Anthropic <a id="anthropic"></a>

```json5
{
  models: {
    providers: {
      anthropic: {
        api_key: "${ANTHROPIC_API_KEY}",
        base_url: "https://api.anthropic.com",
        version: "2023-06-01",
      },
    },
  },
}
```

| 配置项 | 类型 | 必需 | 说明 |
| ------ | ---- | ---- | ---- |
| `api_key` | string | **是** | Anthropic API 密钥 |
| `base_url` | string | 否 | 自定义 API 地址（代理可用） |
| `version` | string | 否 | API 版本 |

**常用模型：**

- `anthropic/claude-opus-4-6`
- `anthropic/claude-sonnet-4-6`
- `anthropic/claude-haiku-4-5`

### Google Gemini <a id="gemini"></a>

```json5
{
  models: {
    providers: {
      google: {
      google_authorized: true,
      api_key: "${GOOGLE_API_KEY}",
      base_url: "https://generativelanguage.googleapis.com/v1beta",
    },
  },
}
```

| 配置项 | 类型 | 必需 | 说明 |
| ------ | ---- | ---- | ---- |
| `api_key` | string | **是**(API 密钥，使用 Google AI Studio |
| `google_authorized` | boolean | 否 | 使用 Google Cloud 授权 |

**常用模型：**

- `google/gemini-3-pro`
- `google/gemini-3-flash`
- `google/gemini-3.1-flash-8b`

### OpenRouter <a id="openrouter"></a>

```json5
{
  models: {
    providers: {
      openrouter: {
        api_key: "${OPENROUTER_API_KEY}",
        base_url: "https://openrouter.ai/api/v1",
        http_headers: {
          "HTTP-Referer": "https://openclaw.ai",
          "X-Title": "OpenClaw",
        },
      },
    },
  },
}
```

| 配置项 | 类型 | 必需 | 说明 |
| ------ | ---- | ---- | ---- |
| `api_key` | string | **是** | OpenRouter API 密钥 |

OpenRouter 提供多种模型聚合访问，格式为 `openrouter/<provider>/<model>:free`。

**常用模型示例：**

- `openrouter/anthropic/claude-sonnet-4`
- `openrouter/openai/gpt-4o`
- `openrouter/google/gemini-2.0-flash-vision:free`
- `openrouter/qwen/qwen-2.5-vl-72b-instruct:free`

### MiniMax <a id="minimax"></a>

```json5
{
  models: {
    providers: {
      minimax: {
        api_key: "${MINIMAX_API_KEY}",
        group_id: "${MINIMAX_GROUP_ID}",
        base_url: "https://api.minimax.chat/v1",
      },
    },
  },
}
```

| 配置项 | 类型 | 必需 | 说明 |
| ------ | ---- | ---- | ---- |
| `api_key` | string | **是** | MiniMax API 密钥 |
| `group_id` | string | **是** | MiniMax Group ID |

**常用模型：**

- `minimax/MiniMax-M2.7`

### 通义千问（DashScope）<a id="dashscope"></a>

```json5
{
  models: {
    providers: {
      dashscope: {
        api_key: "${DASHSCOPE_API_KEY}",
      },
    },
  },
}
```

| 配置项 | 类型 | 必需 | 说明 |
| ------ | ---- | ---- | ---- |
| `api_key` | string | **是** | DashScope API 密钥 |

**常用模型：**

- `qwen/qwen3-235b-a2b-instruct`
- `qwen/qwen3-110b-instruct`
- `qwen/qwen-vl-plus`
- `qwen/wan2.6-t2v`（视频生成）

### 豆包（Doubao）<a id="doubao"></a>

```json5
{
  models: {
    providers: {
      bytedance: {
        api_key: "${DOUBAO_API_KEY},
      },
    },
  },
}
```

| 配置项 | 类型 | 必需 | 说明 |
| ------ | ---- | ---- | ---- |
| `api_key` | string | **是** | 豆包 API 密钥 |

**常用模型：**

- `doubao/doubao-pro-4k`
- `doubao/doubao-lite-32k`

### Ollama（本地开源）<a id="ollama"></a>

```json5
{
  models: {
    providers: {
      ollama: {
        base_url: "http://localhost:11434",
      },
    },
  },
}
```

| 配置项 | 类型 | 必需 | 说明 |
| ------ | ---- | ---- | ---- |
| `base_url` | string | 否 | Ollama 服务地址，默认 `http://localhost:11434` |

Ollama 允许你在本地运行开源模型。模型名称直接使用 Ollama 中的名称：

- `ollama/llama3:70b`
- `ollama/qwen2.5:72b`
- `ollama/gemma:7b`

### DeepSeek <a id="deepseek"></a>

```json5
{
  models: {
    providers: {
      deepseek: {
        api_key: "${DEEPSEEK_API_KEY}",
        base_url: "https://api.deepseek.com/v1",
      },
    },
  },
}
```

| 配置项 | 类型 | 必需 | 说明 |
| ------ | ---- | ---- | ---- |
| `api_key` | string | **是** | DeepSeek API 密钥 |

**常用模型：**

- `deepseek/deepseek-chat`
- `deepseek/deepseek-reasoner`

### Azure OpenAI <a id="azure"></a>

```json5
{
  models: {
    providers: {
      azure: {
        api_key: "${AZURE_OPENAI_KEY},
        api_base: "https://your-resource.openai.azure.com",
        api_version: "2024-02-15-preview",
      },
    },
  },
}
```

| 配置项 | 类型 | 必需 | 说明 |
| ------ | ---- | ---- | ---- |
| `api_key` | string | **是** | Azure API 密钥 |
| `api_base` | string | **是** | Azure OpenAI 端点 |
| `api_version` | string | 否 | API 版本 |

模型格式为 `azure/<deployment_name>`。

### Amazon Bedrock <a id="bedrock"></a>

```json5
{
  models: {
    providers: {
      bedrock: {
        aws_access_key_id: "${AWS_ACCESS_KEY_ID}",
        aws_secret_access_key: "${AWS_SECRET_ACCESS_KEY}",
        region_name: "us-east-1",
      },
    },
  },
}
```

| 配置项 | 类型 | 必需 | 说明 |
| ------ | ---- | ---- | ---- |
| `aws_access_key_id` | string | * | AWS 访问密钥 |
| `aws_secret_access_key` | string | * | AWS 密钥 |
| `region_name` | string | **是** | AWS 区域 |

如果不提供密钥，将使用默认凭证链（环境变量、~/.aws/credentials、IAM 角色等）。

### Vertex AI（Google Cloud）<a id="vertex"></a>

```json5
{
  models: {
    providers: {
      vertex_ai: {
        project: "your-gcp-project",
        location: "us-central1",
        credentials_json: "${GCP_CREDENTIALS_JSON}",
      },
    },
  },
}
```

| 配置项 | 类型 | 必需 | 说明 |
| ------ | ---- | ---- | ---- |
| `project` | string | **是** | GCP 项目 ID |
| `location` | string | **是** | GCP 区域 |

使用应用默认凭证时不需要 `credentials_json`。

---

## 模型回退链 <a id="fallback-chain"></a>

每个 Agent 的模型配置支持主模型 + 回退列表，主模型失败时自动按顺序重试：

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: [
          "anthropic/claude-sonnet-4-6",
          "openai/gpt-5.4",
          "openrouter/google/gemini-3-pro",
        ],
      },
    },
  },
}
```

触发回退的场景：

- **API 错误（密钥错误、配额不足不回退）
- **超时
- **速率限制（等待后重试，超过重试次数则回退）
- **服务过载

---

## 全局参数覆盖 <a id="params-override"></a>

你可以在多个层级覆盖模型参数：

```json5
{
  models: {
    defaults: {
      params: {
      temperature: 0.7,
      max_tokens: 4096,
    },
  },
  agents: {
    defaults: {
      // 覆盖所有 Agent 的全局参数
      params: {
        temperature: 0.5,
      },
      model: {
        // 覆盖特定模型的参数
        primary: "anthropic/claude-opus-4-6",
        params: {
          max_tokens: 8192,
        },
      },
    },
    list: [
      {
        id: "creative",
        // 单个 Agent 覆盖
        params: {
          temperature: 1.0,
        },
      },
    ],
  },
}
```

---

## 速率限制配置 <a id="rate-limit"></a>

可以按提供商配置每分钟/每天请求限制：

```json5
{
  models: {
    rate_limit: {
      "anthropic/claude-opus-4-6": {
        rpm: 10,
        tpm: 10000,
      },
      "openai/gpt-5.4": {
        rpm: 50,
        tpd: 1000000,
      },
    },
  },
}
```

| 配置项 | 说明 |
| ------ | ---- |
| `rpm` | Requests Per Minute，每分钟最大请求数 |
| `rpd` | Requests Per Day，每天最大请求数 |
| `tpm` | Tokens Per Minute，每分钟最大 token 数 |
| `tpd` | Tokens Per Day，每天最大 token 数 |

当超过限制时，请求会排队等待。如果等待超时则触发回退。

---

## 自定义模型路由 <a id="routing"></a>

可以根据请求特征路由到不同模型：

```json5
{
  models: {
    routing: {
      rules: [
        {
          match: {
            input_tokens_gt: 100000,
          },
          model: "anthropic/claude-sonnet-4-6",
        },
        {
          match: {
            has_image: true,
          },
          model: "google/gemini-3-pro",
        },
      ],
    },
  },
}
```

匹配条件支持：

| 条件 | 说明 | 示例 |
| ---- | ---- | ---- |
| `input_tokens_gt` | 输入 token 数大于 N | `input_tokens_gt: 100000 |
| `input_tokens_lt` | 输入 token 数小于 N | `input_tokens_lt: 10000 |
| `has_image` | 是否包含图片 | `has_image: true` |
| `has_video` | 是否包含视频 | `has_video: true` |
| `is_pdf` | 是否包含 PDF | `is_pdf: true` |

如果规则匹配，会覆盖 Agent 配置的模型。

---

## 完整配置示例 <a id="full-example"></a>

```json5
{
  models: {
    defaults: {
      params: {
        temperature: 0.7,
        max_tokens: 4096,
        top_p: 1.0,
        cacheRetention: "long",
      },
      timeoutSeconds: 120,
      maxRetries: 2,
    },
    providers: {
      openai: {
        api_key: "${OPENAI_API_KEY}",
      },
      anthropic: {
        api_key: "${ANTHROPIC_API_KEY}",
      },
      google: {
        api_key: "${GOOGLE_API_KEY}",
      },
      openrouter: {
        api_key: "${OPENROUTER_API_KEY}",
      },
      ollama: {
        base_url: "http://localhost:11434",
      },
      minimax: {
        api_key: "${MINIMAX_API_KEY}",
        group_id: "${MINIMAX_GROUP_ID}",
      },
    },
    rate_limit: {
      "anthropic/claude-opus-4-6": {
        rpm: 10,
        tpm: 10000,
      },
      "openai/gpt-5.4": {
        rpm: 50,
      },
    },
    routing: {
      rules: [
        {
          match: { has_image: true },
          model: "google/gemini-3-flash",
        },
        {
          match: { input_tokens_gt: 150000 },
          model: "anthropic/claude-sonnet-4-6",
        },
      ],
    },
  },
}
```

---

## 常见用例配置 <a id="common-use-cases"></a>

### 场景 1：主流云服务混合，主 Claude，回退 Gemini

```json5
{
  models: {
    defaults: {
      params: {
        temperature: 0.7,
        max_tokens: 8192,
      },
    },
    providers: {
      anthropic: {
        api_key: "${ANTHROPIC_API_KEY}",
      },
      google: {
        api_key: "${GOOGLE_API_KEY}",
      },
    },
  },
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: ["google/gemini-3-pro"],
      },
    },
  },
}
```

### 场景 2：OpenRouter 聚合，免费模型做回退

```json5
{
  models: {
    providers: {
      openrouter: {
        api_key: "${OPENROUTER_API_KEY}",
      },
    },
  },
  agents: {
    defaults: {
      model: {
        primary: "openrouter/anthropic/claude-sonnet-4",
        fallbacks: [
          "openrouter/google/gemini-2.0-flash:free",
          "openrouter/qwen/qwen-2.5-vl-72b-instruct:free",
        ],
      },
    },
  },
}
```

### 场景 3：混合本地 Ollama + 云端

```json5
{
  models: {
    providers: {
      anthropic: {
        api_key: "${ANTHROPIC_API_KEY}",
      },
      ollama: {
        base_url: "http://localhost:11434",
      },
    },
  },
  agents: {
    list: [
      {
        id: "local",
        name: "Local Llama 3",
        model: { primary: "ollama/llama3:70b" },
        params: { temperature: 0.8 },
      },
      {
        id: "cloud",
        name: "Cloud Claude",
        model: {
          primary: "anthropic/claude-opus-4-6",
        },
      },
    ],
  },
}
```

### 场景 4：根据内容智能路由

```json5
{
  models: {
    routing: {
      rules: [
        // 大上下文用 Claude Sonnet（便宜更快）
        {
          match: { input_tokens_gt: 120000 },
          model: "anthropic/claude-sonnet-4-6",
        },
        // 有图片用 Gemini 处理
        {
          match: { has_image: true },
          model: "google/gemini-3-pro",
        },
        // 简单问题用快速模型
        {
          match: { input_tokens_lt: 1000 },
          model: "anthropic/claude-haiku-4-5",
        },
      ],
    },
  },
}
```

### 场景 5：中国模型搭配

```json5
{
  models: {
    providers: {
      dashscope: {
        api_key: "${DASHSCOPE_API_KEY}",
      },
      minimax: {
        api_key: "${MINIMAX_API_KEY}",
        group_id: "${MINIMAX_GROUP_ID}",
      },
    },
  },
  agents: {
    defaults: {
      model: {
        primary: "qwen/qwen3-235b-a2b-instruct",
        fallbacks: ["minimax/MiniMax-M2.7"],
      },
    },
  },
}
```

---

## 下一步

- 回到 [首页](./index.md) 看完整目录
- 查看 [Agent 配置详解](./04-agent-config-detailed.md) 了解 Agent 中如何配置模型
- 查看 [openclaw.json 完整配置项参考](./02-openclawjson-config.md) 快速查阅所有配置
