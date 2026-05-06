# OpenClaw 上下文与记忆模块优化指南

OpenClaw 设计了一套分层的上下文管理和自动记忆巩固机制，从动态会话剪枝到全会话压缩，再到长期记忆自动升级和夜间梦境整理，层层递进，既保持上下文的紧凑高效，又能持续沉淀重要信息。

本文梳理了各模块的工作流程、触发机制、配置项，并给出基于大上下文窗口模型的优化方案。

> **版本信息**：本文适配 OpenClaw **2026.4.14** 版本，配置结构已对照官方 schema 修正。

---

## 一、架构总览

OpenClaw 将上下文和记忆管理分为四层：

| 层级 | 模块 | 作用 | 是否修改持久化 |
|------|------|------|----------------|
| 1 | 上下文剪枝 (Context Pruning) | 每轮请求前轻量级修剪过期大工具输出 | ❌ 否 |
| 2 | 历史剪枝 (History Pruning) | 压缩预处理，从最旧开始裁剪到预算内 | ✅ 是（压缩过程） |
| 3 | 会话压缩 (Compaction) | 全会话分块摘要，重构历史 | ✅ 是 |
| 4 | 长期记忆 (Memory Core) | 自动从短期召回中升级高频内容到长期记忆，夜间梦境整理 | ✅ 是 |

---

## 二、模块详解

### 2.1 上下文剪枝 (Context Pruning)

**定位**：轻量级"微压缩"，仅在内存中修剪，不碰持久化会话。提前剪掉过期大工具输出，延缓全量压缩触发，节省 token。

#### 工作流程
```
1. 计算有效配置 → 2. 识别可剪枝工具输出 → 3. TTL 过期检查 → 4. 软修剪/硬清除 → 5. 返回修剪后消息
```
- **软修剪**：保留头部和尾部，中间省略
- **硬清除**：完全移除过期输出，保留占位符
- **保留策略**：总是保留最近 N 个助手回复不剪枝

#### 触发动作
- 每轮对话**请求前置处理**阶段自动执行
- 仅当 `contextPruning.mode != "off"` 启用

#### 配置项

```typescript
type ContextPruningConfig = {
  mode?: "off" | "cache-ttl";        // 模式：关闭 / 基于 TTL 过期
  ttl?: string;                       // 过期 TTL，默认单位分钟
  keepLastAssistants?: number;        // 保留最近 N 个助手回复不剪
  softTrimRatio?: number;             // 软修剪比例阈值
  hardClearRatio?: number;            // 硬清除比例阈值
  minPrunableToolChars?: number;      // 最小可剪字符数，小于不剪
  tools?: {
    allow?: string[];                 // 允许剪枝的工具
    deny?: string[];                  // 不允许剪枝的工具
  };
  softTrim?: {
    maxChars?: number;                // 软修剪最大保留字符
    headChars?: number;               // 头部保留字符
    tailChars?: number;               // 尾部保留字符
  };
  hardClear?: {
    enabled?: boolean;                // 是否启用硬清除
    placeholder?: string;             // 占位文本
  };
};
```

#### 默认值

```json
{
  "mode": "off",
  "ttl": "30m",
  "keepLastAssistants": 5,
  "softTrimRatio": 0.3,
  "hardClearRatio": 0.7,
  "softTrim": {
    "maxChars": 20000,
    "headChars": 4000,
    "tailChars": 4000
  },
  "hardClear": {
    "enabled": false
  }
}
```

---

### 2.2 会话压缩 (Compaction)

**定位**：当会话 token 接近上下文窗口上限时，对整个会话历史进行分块摘要，用摘要替换原始冗长对话，释放空间。

#### 工作流程
```
1. 触发检测 → 2. 令牌估算 → 3. 超大消息检测 → 4. 自适应分块 → 5. 分块摘要生成
   ↓
6. 失败回退 → 7. 合并摘要 → 8. 保留最近 N 轮 → 9. 持久化重写 → 10. 内存刷新
```

关键算法：
- `computeAdaptiveChunkRatio()`：根据平均消息大小计算分块比例，消息越大分块越小
- `summarizeWithFallback()`：完整总结失败时，排除超大消息做部分总结
- `summarizeInStages()`：先分块总结，再对块摘要进行二次总结，处理超大会话

#### 触发动作
- **自动触发**：当历史 token 占比超过 `maxHistoryShare` 阈值
- **手动触发**：用户执行 `/compact` 命令
- 后台异步执行，不阻塞当前响应

#### 配置项

```typescript
type AgentCompactionConfig = {
  mode?: "default" | "safeguard";
  reserveTokensFloor?: number;         // 为新对话保留的最小 token 数
  maxHistoryShare?: number;            // 历史最大占上下文窗口比例
  recentTurnsPreserve?: number;        // 保留最近 N 轮完整对话不压缩
  qualityGuard?: {
    enabled?: boolean;
    maxRetries?: number;               // 质量不达标重试次数
  };
  identifierPolicy?: "strict" | "off" | "custom"; // 是否保留角色标识
  memoryFlush?: {
    enabled?: boolean;
    softThresholdTokens?: number;      // 低于此阈值触发内存刷新
    prompt?: string;                   // 刷新提示
    systemPrompt?: string;
  };
};
```

> **版本变更**：
> - `identifierPolicy` 仅允许 `strict`/`off`/`custom`，不支持 `preserve-all`
> - `truncateAfterCompaction` 功能已实现但尚未在配置 schema 开放，不能配置

#### 核心常量

```typescript
// 源码常量，无需配置
const BASE_CHUNK_RATIO = 0.4;        // 基础分块比例
const MIN_CHUNK_RATIO = 0.15;        // 最小分块比例
const SAFETY_MARGIN = 1.2;           // 安全余量
const SUMMARIZATION_OVERHEAD_TOKENS = 4096; // 摘要预留开销
const MAX_OVERFLOW_COMPACTION_ATTEMPTS = 10; // 单次运行最大溢出压缩尝试次数 (2026.4.14 默认已是 10，之前版本为 3)
```

---

### 2.3 历史剪枝 (Pruning)

**定位**：压缩前的最后一道硬性保障，确保压缩过程本身不超出上下文窗口。

#### 工作流程
1. 计算当前消息总 token
2. 如果超出预算，从**最旧消息开始移除**
3. 直到总 token 降到预算内
4. 返回剪枝统计

#### 触发动作
- 总是作为压缩预处理步骤自动执行，不单独触发

---

### 2.4 长期记忆 (Memory Core)

**定位**：统计驱动的自动记忆巩固，将短期搜索中频繁命中的内容自动升级到长期记忆 `MEMORY.md`。

#### 分层存储
- **短期记忆索引**：记录每个片段被召回的次数、得分、查询、时间
- **长期记忆**：`MEMORY.md` 人工/自动整理的持久知识 + `memory/YYYY-MM-DD.md` 日常日志

#### 工作流程（短期 → 长期升级）
```
1. 每次搜索 → 记录召回信号 → 2. 每日定时 → 多维度加权排序 → 3. 过滤满足阈值 → 4. 追加写入 MEMORY.md
```

多维度评分权重（默认）：

| 维度 | 权重 | 说明 |
|------|------|------|
| frequency | 1.0 | 召回次数越多，分越高 |
| relevance | 1.0 | 平均搜索得分越高，分越高 |
| diversity | 0.8 | 被越多不同查询召回，分越高 |
| recency | 1.5 | 越近被召回，分越高（半衰期衰减） |
| consolidation | 1.2 | 跨多天被召回，分越高 |
| conceptual | 0.5 | 提取到的概念标签越多分越高 |

#### 触发动作
- **记录信号**：每次 `memory_search` 自动触发
- **排序升级**：每日定时触发（可配置 `runEveryHours`）
- 需要启用 `memory-core` 技能

#### 配置项

> **版本变更**：`memoryCore` 配置不放在 `agents.defaults`，而是放在 `skills.entries.memory-core.config`

```typescript
type ShortTermPromotionConfig = {
  enabled?: boolean;
  minScore?: number;           // 最小总分阈值
  minRecallCount?: number;     // 最小召回次数
  minUniqueQueries?: number;   // 最小唯一查询数
  runEveryHours?: number;      // 运行间隔小时
};

type DreamingConfig = {
  enabled?: boolean;
  startHour?: number;          // 窗口开始时间（24小时制）
  endHour?: number;            // 窗口结束时间
  repairEnabled?: boolean;     // 是否启用索引修复
  narrativeConsolidation?: boolean; // 是否启用叙事整合
  maxConsolidationPerNight?: number; // 每晚最大整合数
};
```

默认阈值：`minScore=0.75`, `minRecallCount=3`, `minUniqueQueries=2`

---

### 2.5 梦境整理 (Dreaming)

**定位**：夜间空闲时的记忆维护，修复索引 + 整合碎片化记忆。

#### 工作内容
1. **修复**：`dreaming-repair` 移除无效条目，修复损坏的短期索引，清除 stale 锁
2. **整合**：`dreaming-narrative` 把多个碎片化的相关记忆片段，由模型整合成连贯叙述

#### 触发动作
- 每日在配置的时间窗口内自动触发（建议凌晨空闲时段）
- 限制每晚最大整合数量，避免消耗过多 token

---

## 三、通用优化配置

> **版本变更**（2026.4.14）：
> - `contextLimits` 配置项不存在，已移除
> - `memorySearch` 不支持 `autoInject`/`maxResults`/`minScore`/`embeddingsCache`，只保留 `enabled`
> - `memoryCore` 配置移到 `skills.entries.memory-core.config`
> - `identifierPolicy` 使用合法值 `strict`
> - `MAX_OVERFLOW_COMPACTION_ATTEMPTS` 源码默认是 3

以下是针对 **256K 大上下文窗口模型** 经过验证的优化配置：

```json
{
  "agents": {
    "defaults": {
      "contextPruning": {
        "mode": "cache-ttl",
        "ttl": "45m",
        "keepLastAssistants": 8,
        "softTrimRatio": 0.35,
        "hardClearRatio": 0.7,
        "minPrunableToolChars": 20000,
        "softTrim": {
          "maxChars": 25000,
          "headChars": 5000,
          "tailChars": 5000
        },
        "hardClear": {
          "enabled": true,
          "placeholder": "[Outdated tool output pruned to save context space]"
        },
        "tools": {
          "deny": ["memory_search", "memory_get"]
        }
      },
      "compaction": {
        "mode": "safeguard",
        "reserveTokensFloor": 32000,
        "maxHistoryShare": 0.72,
        "recentTurnsPreserve": 8,
        "qualityGuard": {
          "enabled": true,
          "maxRetries": 2
        },
        "identifierPolicy": "strict",
        "memoryFlush": {
          "enabled": true,
          "softThresholdTokens": 8000,
          "prompt": "Write any lasting notes to memory/YYYY-MM-DD.md; include key decisions, findings, and conclusions. reply with NO_REPLY if nothing needs to be stored durably.",
          "systemPrompt": "Session nearing compaction. Extract and store durable memories now."
        }
      },
      "memorySearch": {
        "enabled": true
      },
      "startupContext": {
        "enabled": true,
        "applyOn": ["new", "reset"],
        "dailyMemoryDays": 3,
        "maxFileChars": 2000,
        "maxTotalChars": 4000
      },
      "skills": ["memory-core"]
    }
  },
  "skills": {
    "entries": {
      "memory-core": {
        "enabled": true,
        "config": {
          "dreaming": {
            "enabled": true,
            "startHour": 1,
            "endHour": 6,
            "repairEnabled": true,
            "narrativeConsolidation": true,
            "maxConsolidationPerNight": 5
          },
          "shortTermPromotion": {
            "enabled": true,
            "minScore": 0.75,
            "minRecallCount": 3,
            "minUniqueQueries": 2,
            "runEveryHours": 24
          }
        }
      }
    }
  }
}
```

**针对 159K 上下文窗口** 请使用这个调整版：

```json
{
  "agents": {
    "defaults": {
      "contextPruning": {
        "mode": "cache-ttl",
        "ttl": "45m",
        "keepLastAssistants": 5,
        "softTrimRatio": 0.3,
        "hardClearRatio": 0.6,
        "minPrunableToolChars": 15000,
        "softTrim": {
          "maxChars": 15000,
          "headChars": 3000,
          "tailChars": 3000
        },
        "hardClear": {
          "enabled": true,
          "placeholder": "[Outdated tool output pruned to save context space]"
        },
        "tools": {
          "deny": ["memory_search", "memory_get"]
        }
      },
      "compaction": {
        "mode": "safeguard",
        "reserveTokensFloor": 32000,
        "maxHistoryShare": 0.68,
        "recentTurnsPreserve": 5,
        "qualityGuard": {
          "enabled": true,
          "maxRetries": 2
        },
        "identifierPolicy": "strict",
        "memoryFlush": {
          "enabled": true,
          "softThresholdTokens": 8000,
          "prompt": "Write any lasting notes to memory/YYYY-MM-DD.md; include key decisions, findings, and conclusions. reply with NO_REPLY if nothing needs to be stored durably.",
          "systemPrompt": "Session nearing compaction. Extract and store durable memories now."
        }
      },
      "memorySearch": {
        "enabled": true
      },
      "startupContext": {
        "enabled": true,
        "applyOn": ["new", "reset"],
        "dailyMemoryDays": 2,
        "maxFileChars": 1500,
        "maxTotalChars": 3000
      },
      "skills": ["memory-core"]
    }
  },
  "skills": {
    "entries": {
      "memory-core": {
        "enabled": true,
        "config": {
          "dreaming": {
            "enabled": true,
            "startHour": 1,
            "endHour": 6,
            "repairEnabled": true,
            "narrativeConsolidation": true,
            "maxConsolidationPerNight": 3
          },
          "shortTermPromotion": {
            "enabled": true,
            "minScore": 0.75,
            "minRecallCount": 3,
            "minUniqueQueries": 2,
            "runEveryHours": 24
          }
        }
      }
    }
  }
}
```

---

## 四、优化原理

### 为什么这么配置？

1. **提前剪枝，延缓压缩**：通过上下文剪枝提前清理过期大输出，避免频繁全量压缩，保持对话连贯性
2. **利用大窗口，保留更多最近对话**：`recentTurnsPreserve` 让最近对话完整保留，不丢失细节
3. **主动触发压缩**：`maxHistoryShare` 在 68%-72% 占用时就触发压缩，避免临近溢出才处理
4. **适配窗口大小**：根据总上下文调整各参数上限，充分利用空间又避免溢出
5. **自动记忆功能全开**：
   - `memorySearch` 启用，自动搜索相关记忆
   - `startupContext` 启用，`/new`/`/reset` 自动带最近笔记，不会断片
   - `memory-core` 开启自动短期升级 + 凌晨梦境整理，自动沉淀高频知识
6. **当前版本已默认**：`MAX_OVERFLOW_COMPACTION_ATTEMPTS = 3` 默认压缩3次，避免直接重置会话

---

## 五、有用的技能和插件

| 技能/插件 | 作用 | 启用方式 |
|-----------|------|----------|
| `memory-core` | 提供短期记忆自动升级、梦境整理能力 | `agents.defaults.skills: ["memory-core"]` + `skills.entries.memory-core` 配置 |
| （内置） | 上下文剪枝 | 在配置中添加 `contextPruning` 启用 |
| （内置） | 自动内存搜索 | 在配置中添加 `memorySearch` 启用 |

---

## 六、总结

OpenClaw 的设计思路是**分层渐进 + 统计驱动 + 自动化**：

- 从轻到重：从内存轻剪 → 全会话压缩 → 长期沉淀，力度逐级增强
- 自动化：从记录信号到筛选升级再到夜间维护，大部分工作自动完成
- 可预测：压缩触发和保留策略都可通过配置精确控制
- 高适配：针对不同大小的上下文窗口可以调整参数充分利用空间

通过这套机制，可以在保持上下文紧凑的同时，持续沉淀重要信息，长期使用中会越来越"懂"你的知识体系。

---

## 七、已知问题

### TTS 开启导致 token 爆炸
- **现象**：开启 `/tts on` 后，完整音频 base64 数据会保留在上下文中，token 快速增长，容易耗尽压缩次数触发会话重置
- **状态**：issue 已提交，等待官方修复
- **临时方案**：不用 TTS 时关闭 `/tts off`
