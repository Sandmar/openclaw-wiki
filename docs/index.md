# OpenClaw 技术 Wiki

本 Wiki 基于 **OpenClaw 版本 2026.4.14** 编写。

## 关于 OpenClaw

OpenClaw 是一个多渠道 AI 网关，支持可扩展的消息集成。它允许你将多个 AI 模型聚合到一个统一的接口，并通过各种聊天渠道（如 WhatsApp、Telegram、Discord 等）访问。

**主要特性：**

- 多渠道支持：WhatsApp、Telegram、Discord、Slack、Matrix 等
- 多 AI 模型提供商支持：OpenAI、Anthropic、Google、Minimax 等
- 灵活的配置和路由
- 沙箱支持，安全执行代码
- 内置工具支持：文件操作、网页搜索、浏览器自动化等
- 子代理支持，多代理协作

## 目录

### 第一部分：核心概念

- [01 - OpenClaw 运行流程介绍](./01-openclaw-runflow.md)
- [02 - openclaw.json 完整配置项参考](./02-openclawjson-config.md)
- [03 - 梦境（Dreaming）后台记忆巩固系统](./03-dreaming.md)

### 第二部分：配置详解

- [04 - Agent 配置详解](./04-agent-config-detailed.md)
- [05 - Channel 配置详解](./05-channel-config-detailed.md)
- [06 - Models 配置详解](./06-models-config-detailed.md)
- [07 - Skill 配置详解](./07-skill-config-detailed.md)
- [08 - Plugins 插件配置详解](./08-plugins-config-detailed.md)
### 第三部分：会话与记忆详解  
- [01 - 会话与记忆工作流程](./session-and-memory/01-session-and-memory-workflow.md)
- [02 - OpenClaw 上下文记忆优化](./session-and-memory/02-OpenClaw-Context-Memory-Optimization.md)

### 后续更新计划

- 各渠道配置详解
- 各 AI 提供商配置
- 工具使用详解
- 沙箱配置
- 多代理路由
- 插件开发

## 版本信息

- 当前 OpenClaw 版本：**2026.4.14**
- Wiki 创建日期：**2026-04-22**
- 当 OpenClaw 版本更新后，请重新安排更新本 Wiki。

