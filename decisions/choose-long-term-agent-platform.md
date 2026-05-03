# OpenClaw、Hermes、Zylos、SwarmClaw 怎么选？

## 1. 先区分它们解决的问题

```text
OpenClaw：多入口个人 AI assistant gateway
Hermes Agent：长期记忆、skills、自学习、跨平台连续性
Zylos：长期记忆、调度、持续任务基础设施
SwarmClaw：多 agent runtime 和编排
```

## 2. 对比表

| 项目 | 你为什么用它 | 不适合 |
|---|---|---|
| OpenClaw | 想把 WhatsApp/Telegram/Slack/Feishu/QQ 等入口统一到 AI 助手 | 只想轻量控制 Claude Code |
| Hermes Agent | 希望 agent 越用越懂你，并沉淀 skills | 只想做消息桥 |
| Zylos | 需要长期记忆、定时任务、持续跟进 | 偶尔短任务 |
| SwarmClaw | 需要多个 agent 分工协作 | 小型单人任务 |

## 3. 推荐路径

```text
想先搭个人 AI 助手：OpenClaw
想要长期记忆和自学习：Hermes Agent
想做持续任务和调度：Zylos
想研究多 agent 编排：SwarmClaw
```

## 4. 重要提醒

这些不是 Claude Code 替代品。  
它们更像 platform/gateway/runtime 层，需要模型、工具、入口一起配合。

