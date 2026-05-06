# 07 - Plugins 插件配置详解

本文档基于 OpenClaw 版本 **2026.4.14**。

## 概述

在 OpenClaw 中，**Plugin**（插件）是扩展 OpenClaw 功能的动态模块。插件可以提供新的技能、工具、渠道接入甚至 AI 模型支持。本文档详细讲解插件系统的全局配置。

## 目录

- [Plugins 配置结构](#structure)
- [插件来源与安装](#plugin-sources)
- [全局配置选项](#global-config)
- [插件配置示例](#plugin-examples)
- [完整配置示例](#full-example)
- [常见用例配置](#common-use-cases)
- [插件命令管理](#plugin-commands)

---

## Plugins 配置结构 <a id="structure"></a>

Plugins 配置位于 `openclaw.json` 的顶级 `plugins` 节点下：

```json5
{
  plugins: {
    directory: "~/.openclaw/plugins",
    enabled: [
      "openclaw/mcp-server",
      "openclaw/weather-provider",
      "myorg/my-custom-plugin",
    ],
    config: {
      "openclaw/mcp-server": {
        // 插件特定配置
        autoUpdate: true,
      },
      "myorg/my-custom-plugin": {
        apiKey: "${MY_API_KEY}",
        option1: true,
      },
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `directory` | string | `~/.openclaw/plugins` | 插件本地存储目录 |
| `enabled` | string[] | `[]` | 启用的插件列表，只有在此列表中的插件才会加载 |
| `config` | object | `{}` | 按插件 ID 配置单个插件的特定选项 |

---

## 插件来源与安装 <a id="plugin-sources"></a>

OpenClaw 支持多种插件来源：

### 1. GitHub 注册表（推荐）

从 GitHub 注册表安装插件，格式为 `owner/repo`：

```json5
{
  plugins: {
    enabled: ["openclaw/mcp-server", "community/weather-plugin"],
  },
}
```

- OpenClaw 会自动从 GitHub 下载最新版本
- 支持版本标签，如 `openclaw/mcp-server@v1.2.0` 指定特定版本
- 支持自动更新检查

### 2. 本地路径开发

开发插件时，可以直接使用本地文件系统路径：

```json5
{
  plugins: {
    enabled: ["~/projects/my-openclaw-plugin"],
  },
}
```

- 绝对路径或相对于 `directory` 的相对路径
- 修改代码后可通过 `/plugins reload` 热重载
- 适合插件开发调试

### 3. Git 仓库

直接指定 Git 仓库 URL：

```json5
{
  plugins: {
    enabled: ["https://github.com/openclaw/plugin-mcp-server.git"],
  },
}
```

- 会自动克隆到本地目录
- 支持私有仓库（需要配置 SSH 或令牌）

---

## 全局配置选项 <a id="global-config"></a>

### plugins 顶级配置

```json5
{
  plugins: {
    directory: "~/.openclaw/plugins",
    autoUpdate: "weekly",
    enabled: [],
    config: {},
    allowNetwork: true,
    sandbox: {
      enabled: true,
      network: "none",
    },
  },
}
```

| 配置项 | 类型 | 默认值 | 说明 |
| ------ | ---- | ------ | ---- |
| `directory` | string | `~/.openclaw/plugins` | 插件存储目录 |
| `autoUpdate` | enum | `weekly` | 自动更新检查：`daily`、`weekly`、`never` |
| `allowNetwork` | boolean | `false` | 是否允许所有插件访问网络 |
| `sandbox.enabled` | boolean | `true` | 是否启用插件沙箱隔离 |
| `sandbox.network` | string | `none` | 沙箱网络策略：`none`、`allow` |

### 插件级配置

每个插件可以在 `plugins.config` 下配置特定选项：

```json5
{
  plugins: {
    config: {
      "my-plugin": {
        enabled: true,
        allowNetwork: true,
        // 插件自定义配置项
        apiKey: "${API_KEY}",
        endpoint: "https://api.example.com",
        timeout: 30,
      },
    },
  },
}
```

| 通用配置项 | 类型 | 默认值 | 说明 |
| ---------- | ---- | ------ | ---- |
| `enabled` | boolean | `true` | 是否启用该插件 |
| `allowNetwork` | boolean | 继承全局 | 是否允许此插件访问网络 |
| `version` | string | `latest` | 指定版本，如 `v1.0.0` |

> **注意**：插件自定义配置项由插件自身定义，以上是通用保留字段。具体配置项请参阅对应插件的文档。

---

## 插件配置示例 <a id="plugin-examples"></a>

### 示例 1：MCP 服务器插件

```json5
{
  plugins: {
    enabled: ["openclaw/mcp-plugins"],
    config: {
      "openclaw/mcp-plugins": {
        servers: [
          {
            id: "filesystem",
            command: "npx",
            args: ["-y", "@modelcontextprotocol/server-filesystem", "~/projects"],
          },
        ],
      },
    },
  },
}
```

### 示例 2：自定义天气提供商插件

```json5
{
  plugins: {
    enabled: ["community/qweather-provider"],
    config: {
      "community/qweather-provider": {
        apiKey: "${QWEATHER_API_KEY}",
        defaultLocation: "Beijing",
        cacheMinutes: 30,
      },
    },
  },
}
```

### 示例 3：开发本地插件

```json5
{
  plugins: {
    enabled: ["~/workspace/my-custom-plugin"],
    directory: "~/.openclaw/plugins",
  },
}
```

### 示例 4：指定特定版本

```json5
{
  plugins: {
    enabled: ["openclaw/example-plugin@v1.2.0"],
  },
}
```

---

## 完整配置示例 <a id="full-example"></a>

```json5
{
  plugins: {
    directory: "~/.openclaw/plugins",
    autoUpdate: "weekly",
    allowNetwork: false,
    enabled: [
      "openclaw/mcp-plugins",
      "community/qweather-provider",
      "~/projects/my-plugin",
    ],
    config: {
      "openclaw/mcp-plugins": {
        allowNetwork: true,
        servers: [
          {
            id: "filesystem",
            command: "npx",
            args: ["-y", "@modelcontextprotocol/server-filesystem", "~/projects"],
          },
          {
            id: "github",
            url: "https://api.github.com/mcp",
            headers: {
              Authorization: "Bearer ${GITHUB_TOKEN}",
            },
          },
        ],
      },
      "community/qweather-provider": {
        allowNetwork: true,
        apiKey: "${QWEATHER_API_KEY}",
        defaultLocation: "Shanghai",
        cacheMinutes: 30,
      },
      "~/projects/my-plugin": {
        enabled: true,
        debug: true,
      },
    },
    sandbox: {
      enabled: true,
      network: "none",
    },
  },
}
```

---

## 常见用例配置 <a id="common-use-cases"></a>

### 场景 1：只安装几个社区插件

```json5
{
  plugins: {
    enabled: [
      "openclaw/mcp-plugins",
      "community/weather-plugin",
    ],
  },
}
```

### 场景 2：开发本地插件，禁用沙箱方便调试

```json5
{
  plugins: {
    enabled: ["~/projects/my-plugin"],
    config: {
      "~/projects/my-plugin": {
        allowNetwork: true,
      },
    },
  },
}
```

### 场景 3：严格安全策略，默认禁止网络，只允许特定插件联网

```json5
{
  plugins: {
    allowNetwork: false,
    enabled: ["openclaw/mcp-plugins", "local/static-plugin"],
    config: {
      "openclaw/mcp-plugins": {
        allowNetwork: true,
      },
    },
  },
}
```

### 场景 4：关闭自动更新，固定版本

```json5
{
  plugins: {
    autoUpdate: "never",
    enabled: [
      "openclaw/plugin-a@v1.0.0",
      "openclaw/plugin-b@v2.1.0",
    ],
  },
}
```

---

## 插件命令管理 <a id="plugin-commands"></a>

启用 `/plugins` 命令后，可以在聊天中管理插件：

```json5
{
  commands: {
    plugins: true,
  },
}
```

### 可用命令

| 命令 | 说明 | 权限 |
| ---- | ---- | ---- |
| `/plugins list` | 列出所有已安装插件及其状态 | 管理员 |
| `/plugins install <plugin>` | 安装新插件 | 管理员 |
| `/plugins uninstall <plugin>` | 卸载插件 | 管理员 |
| `/plugins update [plugin]` | 更新插件（不指定则更新所有）| 管理员 |
| `/plugins reload` | 重载所有插件配置 | 管理员 |
| `/plugins info <plugin>` | 显示插件详细信息 | 管理员 |

### 插件权限

默认情况下，只有管理员可以使用插件管理命令。可以通过 `commands.allowFrom` 配置允许哪些用户使用：

```json5
{
  commands: {
    plugins: true,
    allowFrom: {
      "*": ["discord:123456789012345678"],
    },
  },
}
```

---

## 下一步

- 回到 [首页](./index.md) 看完整目录
- 查看 [Skill 配置详解](./07-skill-config-detailed.md) 了解如何配置插件提供的技能
- 查看 [openclaw.json 完整配置项参考](./02-openclawjson-config.md) 快速查阅所有配置
