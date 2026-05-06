# 07 - Skill 配置详解

本文档基于 OpenClaw 版本 **2026.4.14**。

## 概述

在 OpenClaw 中，**Skill**（技能）是由插件或内置模块提供的特定能力集合。每个技能封装了一组相关的工具和功能，可以被 Agent 按需启用或禁用。

本文档详细讲解 Skill 全局配置的每个选项及其作用。

## 目录

- [Skills 配置结构](#structure)
- [Skills 默认配置 (defaults)](#defaults)
- [内置技能列表](#built-in-skills)
- [MCP 技能配置](#mcp)
- [原生技能配置](#native)
- [插件技能配置](#plugin)
- [技能权限控制](#access-control)
- [完整配置示例](#full-example)
- [常见用例配置](#common-use-cases)

---

## Skills 配置结构 <a id="structure"></a>

Skills 配置位于 `openclaw.json` 的顶级 `skills` 节点下：

```json5
{
  skills: {
    defaults: {
      // 所有技能共享的默认配置
    },
    enabled: ["github", "docs-search", "weather"],
    config: {
      // 单个技能的具体配置
      github: {
        // github 技能配置
      },
      "mcp-filesystem": {
        // MCP 技能配置
      },
    },
  },
}
```

- **enabled**：全局启用的技能列表，只有在此列表中的技能才能被使用
- **defaults**：所有技能共享的默认配置
- **config**：按技能 ID 配置单个技能的特定选项

---

## Skills 默认配置 (defaults) <a id="defaults"></a>

`skills.defaults` 定义所有技能共享的默认配置。当具体技能没有设置某个选项时，使用此处的值。

```json5
{
  skills: {
    defaults: {
      enabled: true,
      permission: "user",
      timeoutSeconds: 120,
      concurrency: 2,
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `enabled` | boolean | `true` | 默认是否启用技能 |
| `permission` | enum | `user` | 默认权限级别：<br>`user` - 需要用户权限<br>`elevated` - 需要高级权限<br>`admin` - 需要管理员权限 |
| `timeoutSeconds` | number | `120` | 默认执行超时（秒）|
| `concurrency` | number | `2` | 默认最大并发执行数 |

---

## 内置技能列表 <a id="built-in-skills"></a>

OpenClaw 内置以下技能：

| 技能 ID | 说明 | 权限 |
| ------- | ---- | ---- |
| `websearch` | 网页搜索（Brave Search API）| `user` |
| `docs-search` | 本地文档搜索 | `user` |
| `github` | GitHub 仓库操作 | `user` |
| `weather` | 天气查询 | `user` |
| `calculator` | 计算器 | `user` |
| `memory` | 持久化记忆管理 | `user` |
| `browser` | 浏览器自动化 | `elevated` |
| `canvas` | 画布绘图 | `user` |
| `terminal` | 终端命令执行 | `elevated` |
| `filesystem` | 文件系统操作 | `elevated` |

**技能启用方式：**

在 `skills.enabled` 中列出要启用的技能：

```json5
{
  skills: {
    enabled: ["websearch", "docs-search", "github", "weather"],
  },
}
```

在 Agent 级别可以覆盖全局启用列表：

```json5
{
  agents: {
    list: [
      {
        id: "docs-bot",
        skills: ["docs-search"],
      },
    ],
  },
}
```

---

## MCP 技能配置 <a id="mcp"></a>

MCP（Model Context Protocol）技能允许你连接到外部 MCP 服务器获取额外能力。

```json5
{
  skills: {
    enabled: ["mcp-filesystem", "mcp-github"],
    config: {
      "mcp-filesystem": {
        command: "npx",
        args: ["-y", "@modelcontextprotocol/server-filesystem", "~/projects"],
        env: {
          "DEBUG": "1",
        },
        timeoutSeconds: 60,
        concurrency: 1,
      },
      "mcp-github": {
        url: "http://localhost:8080/mcp",
        headers: {
          "Authorization": "Bearer ${MCP_TOKEN}",
        },
        timeoutSeconds: 30,
      },
    },
  },
}
```

### 传输方式

MCP 支持两种传输方式：

**1. 子进程传输（stdio）**

| 配置项 | 类型 | 说明 |
| ------ | ---- | ---- |
| `command` | string | **必需** 可执行文件路径或命令 |
| `args` | string[] | 命令参数数组 |
| `env` | object | 环境变量键值对 |

**2. HTTP 传输（streamable HTTP）**

| 配置项 | 类型 | 说明 |
| ------ | ---- | ---- |
| `url` | string | **必需** MCP 服务器端点 URL |
| `headers` | object | 自定义 HTTP 请求头 |

### 通用配置

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `timeoutSeconds` | number | `60` | 调用超时秒数 |
| `concurrency` | number | `1` | 最大并发调用数 |
| `permission` | enum | `user` | 权限级别 |

**说明：**
- 每个 MCP 服务器暴露的工具会自动注册为技能的一部分
- 技能 ID 由你配置，建议使用 `mcp-` 前缀
- OpenClaw 会自动发现 MCP 服务器提供的工具列表

---

## 原生技能配置 <a id="native"></a>

原生技能是编译进 OpenClaw 的内置技能，大部分支持自定义配置。

### websearch 配置

```json5
{
  skills: {
    enabled: ["websearch"],
    config: {
      websearch: {
        apiKey: "${BRAVE_API_KEY}",
        maxResults: 5,
        timeoutSeconds: 30,
        cacheTtlMinutes: 15,
      },
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `apiKey` | string | - | Brave Search API 密钥 |
| `maxResults` | number | `5` | 每次搜索返回最大结果数 |
| `cacheTtlMinutes` | number | `15` | 搜索结果缓存时间（分钟）|

### docs-search 配置

```json5
{
  skills: {
    enabled: ["docs-search"],
    config: {
      "docs-search": {
        indexPath: "~/.openclaw/docs-index",
        maxResults: 5,
        minScore: 0.5,
      },
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `indexPath` | string | `~/.openclaw/docs-index` | 索引文件目录 |
| `maxResults` | number | `5` | 返回最大结果数 |
| `minScore` | number | `0.5` | 最低相似度分数，低于此分数不返回 |

### github 配置

```json5
{
  skills: {
    enabled: ["github"],
    config: {
      github: {
        token: "${GITHUB_TOKEN}",
        baseUrl: "https://api.github.com",
        maxFiles: 10,
      },
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `token` | string | - | GitHub Personal Access Token |
| `baseUrl` | string | `https://api.github.com` | GitHub API 地址（自建 GitHub 企业版需要修改）|
| `maxFiles` | number | `10` | 单次搜索返回最大文件数 |

### weather 配置

```json5
{
  skills: {
    enabled: ["weather"],
    config: {
      weather: {
        provider: "openweathermap",
        apiKey: "${OPENWEATHER_API_KEY}",
        defaultLocation: "Beijing,CN",
      },
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `provider` | string | `openweathermap` | 天气数据提供者 |
| `apiKey` | string | - | API 密钥 |
| `defaultLocation` | string | - | 默认查询位置 |

---

## 插件技能配置 <a id="plugin"></a>

插件技能从外部插件加载，插件需要先安装才能使用。

```json5
{
  plugins: {
    enabled: ["openclaw/my-plugin"],
    directory: "~/.openclaw/plugins",
  },
  skills: {
    enabled: ["my-skill"],
    config: {
      "my-skill": {
        apiKey: "${API_KEY}",
        option1: true,
      },
    },
  },
}
```

插件技能配置结构由插件自身定义，具体请参考对应插件的文档。

---

## 技能权限控制 <a id="access-control"></a>

技能支持三级权限控制：

| 级别 | 说明 |
| ---- | ---- |
| `user` | 普通用户即可使用 |
| `elevated` | 需要高级权限才能使用 |
| `admin` | 只有管理员才能使用 |

**全局默认权限：**

```json5
{
  skills: {
    defaults: {
      permission: "user",
    },
  },
}
```

**单个技能覆盖：**

```json5
{
  skills: {
    config: {
      terminal: {
        permission: "admin",
      },
      browser: {
        permission: "elevated",
      },
    },
  },
}
```

**Agent 级别权限检查：**

Agent 配置中的 `elevatedDefault` 控制该 Agent 默认是否有高级权限：

```json5
{
  agents: {
    defaults: {
      elevatedDefault: "on",
    },
    list: [
      {
        id: "limited",
        elevatedDefault: "off",
      },
    ],
  },
}
```

权限检查顺序：`技能配置` → `skills.defaults` → `user`。

---

## 完整配置示例 <a id="full-example"></a>

```json5
{
  skills: {
    defaults: {
      enabled: true,
      permission: "user",
      timeoutSeconds: 120,
      concurrency: 2,
    },
    enabled: [
      "websearch",
      "docs-search",
      "github",
      "weather",
      "calculator",
      "memory",
      "mcp-filesystem",
    ],
    config: {
      websearch: {
        apiKey: "${BRAVE_API_KEY}",
        maxResults: 5,
      },
      "docs-search": {
        indexPath: "~/.openclaw/docs-index",
        maxResults: 5,
      },
      github: {
        token: "${GITHUB_TOKEN}",
      },
      weather: {
        provider: "openweathermap",
        apiKey: "${OPENWEATHER_API_KEY}",
        defaultLocation: "Shanghai,CN",
      },
      terminal: {
        permission: "admin",
      },
      browser: {
        permission: "elevated",
        timeoutSeconds: 180,
      },
      "mcp-filesystem": {
        command: "npx",
        args: ["-y", "@modelcontextprotocol/server-filesystem", "~/projects"],
        timeoutSeconds: 60,
        concurrency: 1,
      },
    },
  },
}
```

---

## 常见用例配置 <a id="common-use-cases"></a>

### 场景 1：基础使用，只启用几个常用技能

```json5
{
  skills: {
    enabled: ["websearch", "weather", "calculator"],
  },
}
```

### 场景 2：启用文档问答，添加自定义文档索引

```json5
{
  skills: {
    enabled: ["docs-search", "websearch"],
    config: {
      "docs-search": {
        indexPath: "~/my-project/docs-index",
        maxResults: 10,
      },
    },
  },
}
```

### 场景 3：添加 MCP 文件系统技能

```json5
{
  skills: {
    enabled: ["websearch", "mcp-filesystem"],
    config: {
      "mcp-filesystem": {
        command: "npx",
        args: ["-y", "@modelcontextprotocol/server-filesystem", "/Users/me/projects"],
      },
    },
  },
}
```

### 场景 4：严格权限控制

```json5
{
  skills: {
    defaults: {
      permission: "user",
    },
    enabled: ["websearch", "terminal", "browser"],
    config: {
      terminal: {
        permission: "admin",
      },
      browser: {
        permission: "elevated",
      },
    },
  },
  agents: {
    defaults: {
      elevatedDefault: "off",
    },
    list: [
      {
        id: "admin",
        elevatedDefault: "on",
      },
    ],
  },
}
```

### 场景 5：多个 MCP 服务器

```json5
{
  skills: {
    enabled: ["mcp-filesystem", "mcp-github", "mcp-postgres"],
    config: {
      "mcp-filesystem": {
        command: "npx",
        args: ["@modelcontextprotocol/server-filesystem", "~/projects"],
      },
      "mcp-github": {
        command: "npx",
        args: ["@modelcontextprotocol/server-github"],
        env: {
          "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}",
        },
      },
      "mcp-postgres": {
        command: "uvx",
        args: ["mcp-postgres-server", "--connection-string", "${DB_URL}"],
      },
    },
  },
}
```

---

## 下一步

- 回到 [首页](./index.md) 看完整目录
- 查看 [Agent 配置详解](./04-agent-config-detailed.md) 了解 Agent 如何配置技能
- 查看 [openclaw.json 完整配置项参考](./02-openclawjson-config.md) 快速查阅所有配置
