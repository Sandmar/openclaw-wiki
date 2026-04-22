# 03 - 梦境（Dreaming）后台记忆巩固系统

本文档基于 OpenClaw 版本 **2026.4.14**。

## 概述

**梦境（Dreaming）** 是 OpenClaw `memory-core` 插件中的**后台记忆巩固系统**。它帮助 OpenClaw 将强信号的短期记忆转移到持久化的长期记忆中，同时保持整个过程可解释、可回顾。

梦境是**实验性功能**，默认**禁用**，需要手动启用。

## 核心概念

### 什么是梦境？

就像人类在睡眠中巩固白天的记忆一样，OpenClaw 在后台"做梦"时会：

1. 整理最近收到的记忆信号
2. 识别哪些信息值得长期保存
3. 将重要信息提升到 `MEMORY.md` 长期记忆
4. 发现重复出现的主题和模式
5. 生成人类可读的日记供回顾

### 三阶段模型

梦境使用三个协作阶段：

| 阶段 | 目的 | 是否写入持久化存储 |
| ---- | ---- | ------------------ |
| **浅睡（Light）** | 整理和暂存最近的短期材料 | 否 |
| **深睡（Deep）** | 评分并提升候选记忆到长期 | 是（写入 `MEMORY.md`）|
| **快速眼动（REM）** | 反思主题和重复想法 | 否 |

这些阶段是内部实现细节，不是用户可配置的独立"模式"。

## 阶段详解

### 浅睡阶段（Light Phase）

浅睡阶段摄入最近每日记忆信号和回忆痕迹，去重，并暂存候选条目。

**工作流程：**
- 从短期回忆状态、最近每日记忆文件、脱敏会话转录（如果有）读取
- 去重并整理候选条目
- 记录强化信号供后续深睡排序使用
- 如果启用了内联输出，写入 `## Light Sleep` 块
- **从不**写入 `MEMORY.md`

### 深睡阶段（Deep Phase）

深睡阶段决定哪些内容成为长期记忆。

**工作流程：**
- 使用加权评分和阈值门限排序候选
- 需要满足 `minScore`、`minRecallCount`、`minUniqueQueries` 才能通过
- 写入前从活跃的日常文件重新水化片段，跳过陈旧/已删除片段
- 将通过的条目追加到 `MEMORY.md`
- 在 `DREAMS.md` 写入 `## Deep Sleep` 总结，可选写入 `memory/dreaming/deep/YYYY-MM-DD.md` 阶段报告

### REM 阶段（REM Phase）

REM 阶段提取模式和反思信号。

**工作流程：**
- 从最近短期痕迹构建主题和反思总结
- 如果存储包含内联输出，写入托管的 `## REM Sleep` 块
- 记录 REM 强化信号供深睡排序使用
- **从不**写入 `MEMORY.md`

## 会话转录摄入

梦境可以摄入脱敏的会话转录到梦境语料库。当有可用转录时，它们会和每日记忆信号、回忆痕迹一起送入浅睡阶段。

在摄入前，个人和敏感内容会被脱敏处理。

## 梦境日记（Dream Diary）

梦境还在 `DREAMS.md` 中维护一个叙述性的**梦境日记**。每个阶段积累足够材料后，`memory-core` 会在后台运行一次子代理（使用默认运行时模型），并追加一段简短的日记条目。

这本日记是供人类在 Dreams UI 中阅读的，不是提升源。

### 回填工作流

还有一个基于接地的历史回填通道，用于回顾和恢复工作：

| 命令 | 作用 |
| ---- | ---- |
| `memory rem-harness --path ... --grounded` | 从历史 `YYYY-MM-DD.md` 笔记预览接地日记输出 |
| `memory rem-backfill --path ...` | 将可逆转的接地日记条目写入 `DREAMS.md` |
| `memory rem-backfill --path ... --stage-short-term` | 将接地持久候选暂存到普通深睡阶段使用的同一短期证据存储 |
| `memory rem-backfill --rollback` | 移除这些暂存回填工件，不触碰普通日记条目或活跃短期状态 |
| `memory rem-backfill --rollback-short-term` | 仅移除接地暂存条目，不触碰普通活跃短期状态 |

Control UI 暴露了相同的日记回填/重置流程，你可以在决定接地候选是否值得提升之前在 Dreams 场景中检查结果。

## 深度排序信号

深度排序使用六个加权基础信号加上阶段强化：

| 信号 | 权重 | 描述 |
| ---- | ---- | ---- |
| 频率（Frequency） | 0.24 | 条目积累了多少短期信号 |
| 相关性（Relevance） | 0.30 | 条目的平均检索质量 |
| 查询多样性（Query diversity） | 0.15 | 有多少不同的查询/日上下文出现过它 |
| 新近度（Recency） | 0.15 | 时间衰减新鲜度分数 |
| 巩固（Consolidation） | 0.10 | 多天重复强度 |
| 概念丰富度（Conceptual richness） | 0.06 | 片段/路径中的概念标签密度 |

浅睡和 REM 阶段命中会从 `memory/.dreams/phase-signals.json` 添加一个小的时间衰减 boost。

## 调度

启用后，`memory-core` 自动管理一个 cron 任务来执行完整梦境扫描。每个扫描按顺序运行阶段：**浅睡 → REM → 深睡**。

默认节奏行为：

| 配置项 | 默认值 |
| ---- | ---- |
| `dreaming.frequency` | `0 3 * * *`（每天凌晨 3 点）|

## 快速开始

### 启用梦境

```json5
{
  "plugins": {
    "entries": {
      "memory-core": {
        "config": {
          "dreaming": {
            "enabled": true
          }
        }
      }
    }
  }
}
```

### 自定义扫描频率

```json5
{
  "plugins": {
    "entries": {
      "memory-core": {
        "config": {
          "dreaming": {
            "enabled": true,
            "timezone": "Asia/Shanghai",
            "frequency": "0 */6 * * *"
          }
        }
      }
    }
  }
}
```

## 斜杠命令

```
/dreaming status    查看当前状态
/dreaming on       启用梦境
/dreaming off      禁用梦境
/dreaming help     显示帮助
```

## CLI 工作流

使用 CLI 提升来预览或手动应用：

```bash
openclaw memory promote              # 预览提升候选
openclaw memory promote --apply      # 应用提升
openclaw memory promote --limit 5    # 限制数量
openclaw memory promote --deep      # 显示深度状态
```

除非 CLI 标志覆盖，否则手动 `memory promote` 默认使用深睡阶段阈值。

解释为什么特定候选会或不会提升：

```bash
openclaw memory promote-explain "router vlan"
openclaw memory promote-explain "router vlan" --json
```

预览 REM 反思、候选真值和深层提升输出，不写入任何内容：

```bash
openclaw memory rem-harness
openclaw memory rem-harness --json
```

## 完整配置参考

所有配置都位于 `plugins.entries.memory-core.config.dreaming`。

| 配置项 | 类型 | 默认 | 描述 |
| ------ | ---- | ---- | ---- |
| `enabled` | boolean | `false` | 是否启用梦境 |
| `frequency` | string | `0 3 * * *` | 完整梦境扫描的 cron 调度 |
| `timezone` | string | 系统时区 | 调度时区 |

阶段策略、阈值和存储行为是内部实现细节，不是用户面向的配置。

## 输出位置

梦境会写入两种输出：

1. **机器状态**：`memory/.dreams/`（回忆存储、阶段信号、摄入检查点、锁）
2. **人类可读输出**：`DREAMS.md`（如果已存在则使用 `dreams.md`），以及可选的阶段报告文件在 `memory/dreaming/<phase>/YYYY-MM-DD.md`

长期提升仍然只写入 `MEMORY.md`。

## 目录结构示例

```
memory/
├── MEMORY.md                    # 长期记忆（由深睡写入）
├── DREAMS.md                    # 梦境日记（所有阶段摘要）
├── .dreams/
│   ├── phase-signals.json       # 阶段强化信号
│   ├── light-staging.json       # 浅睡暂存
│   └── locks/                   # 运行锁
└── dreaming/
    ├── light/                   # 浅睡报告
    ├── deep/                    # 深睡报告
    └── rem/                     # REM 报告
```

## Dreams UI

启用后，网关 Control UI 的 **Dreams** 标签页显示：

- 当前梦境启用状态
- 阶段级状态和托管扫描存在性
- 短期、接地、信号、今日提升计数
- 下一次计划运行时间
- 用于暂存历史重放条目独立的接地场景通道
- 由 `doctor.memory.dreamDiary` 支持的可展开梦境日记阅读器

## 关键设计点

- **选择性提升**：不是所有内容都提升，只有满足评分阈值才进入长期记忆
- **可解释性**：所有决策都有日志记录，人类可以在 `DREAMS.md` 中回顾
- **非侵入性**：默认禁用，不会污染 `MEMORY.md` 除非明确启用
- **后台运行**：自动按 cron 调度，不影响前台交互
- **可逆操作**：回填支持回滚，不会损坏现有数据

## 相关文档

- 内存系统概述和配置参考请参考官方 OpenClaw 文档
- [内存配置参考](https://github.com/relative/go-openclaw/blob/main/docs/reference/memory-config.md)
- [内存概念](https://github.com/relative/go-openclaw/blob/main/docs/concepts/memory.md)

## 下一步

- 回到 [首页](./index.md)
