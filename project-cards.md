# 项目卡片总览

## Remote Agent Control

### cc-connect

```text
一句话：多聊天平台到 AI coding agent 的消息桥接器。
解决：把人的移动办公入口和本地 coding agent 执行现场连接起来。
适合：国内办公平台远程控制 Claude Code / Codex。
不适合：复杂长期记忆和多 agent 编排平台。
风险：requires_api_key, executes_shell, modifies_files
替代：OpenACP, HAPI, ccgram
链接：https://github.com/chenhg5/cc-connect
```

### OpenACP

```text
一句话：自托管多平台 agent bridge。
解决：统一 Telegram、Discord、Slack 和多个 coding agent 的接入协议。
适合：海外聊天平台接入 Claude Code、Codex、Gemini 等 agent。
不适合：钉钉、飞书、企业微信优先的国内办公场景。
风险：requires_api_key, executes_shell, modifies_files, self_hosting_required
替代：cc-connect, HAPI, ccgram
链接：https://github.com/Open-ACP/OpenACP
```

### HAPI

```text
一句话：本地 coding agent 的 Web/PWA/手机遥控器。
解决：离开电脑后仍然能查看、输入和批准本地 agent 任务。
适合：手机或 Web 遥控本地 Claude Code / Codex。
不适合：企业聊天平台工作流和多平台机器人生态。
风险：requires_api_key, executes_shell, modifies_files
替代：cc-connect, OpenACP
链接：https://github.com/tiann/hapi
```

### ccgram

```text
一句话：Telegram 控制 Claude Code 的轻量工具。
解决：个人开发者只想用 Telegram 控制 Claude Code。
适合：Telegram 单入口远程控制。
不适合：多平台、多团队、多租户治理。
风险：requires_api_key, executes_shell, modifies_files
替代：OpenACP, HAPI, claude-code-telegram
链接：https://github.com/jsayubi/ccgram
```

## Agent Platform

### OpenClaw

```text
一句话：本地运行的个人 AI assistant gateway。
解决：单个 bot 太散，需要统一管理入口、skills、模型和工具。
适合：搭建常驻个人 AI 助手。
不适合：只想轻量远程控制 Claude Code 的场景。
风险：requires_api_key, stores_memory, self_hosting_required
替代：Hermes Agent, Zylos, SwarmClaw
链接：https://github.com/openclaw/openclaw
```

### Hermes Agent

```text
一句话：带记忆、skills、自学习循环和消息网关的长期 agent。
解决：普通 agent 每次会话都像重新开始，经验难以沉淀。
适合：需要长期记忆、skills 沉淀和跨平台连续性的个人 agent。
不适合：只想做轻量消息转发的场景。
风险：requires_api_key, stores_memory, executes_shell
替代：OpenClaw, Zylos, SwarmClaw
链接：https://github.com/NousResearch/hermes-agent
```

### Zylos

```text
一句话：带记忆、调度和通信能力的 agent 基础设施。
解决：长周期任务需要跨会话记忆和持续跟进。
适合：长期记忆、定时任务和持续协作 agent。
不适合：偶尔远程控制一次 Claude Code。
风险：requires_api_key, stores_memory, executes_shell, experimental
替代：OpenClaw, Hermes Agent, SwarmClaw
链接：https://github.com/zylos-ai/zylos-core
```

### SwarmClaw

```text
一句话：自托管多 agent runtime 和编排系统。
解决：一个 agent 难以完成复杂工程分工。
适合：多 agent 协作和多 provider runtime。
不适合：小型个人单 agent 任务。
风险：requires_api_key, stores_memory, executes_shell, experimental
替代：Zylos, OpenClaw, Hermes Agent
链接：https://github.com/swarmclawai/swarmclaw
```

## AI Design

### Open CoDesign

```text
一句话：本地优先的 Claude Design 替代品。
解决：不想被 Claude Design 云端和单模型锁定。
适合：本地生成页面、slides、PDF、HTML 原型。
不适合：直接修改已有前端代码的视觉编辑场景。
风险：requires_api_key
替代：Open Design, SuperDesign, open-artifacts
链接：https://github.com/OpenCoworkAI/open-codesign
```

### Open Design

```text
一句话：本地优先、多 agent 的 AI design environment。
解决：设计生成需要多模型、多 agent、多格式和设计系统。
适合：用 Claude Code、Codex、Cursor 等 agent 生成设计产物。
不适合：只想要极简 artifacts 预览的场景。
风险：requires_api_key, self_hosting_required
替代：Open CoDesign, SuperDesign
链接：https://github.com/nexu-io/open-design
```

### SuperDesign

```text
一句话：IDE 内 AI 产品设计 agent。
解决：设计工具离代码太远，开发者需要在 IDE 内生成 UI mock。
适合：Cursor、Windsurf、Claude Code、VS Code 内做 UI 探索。
不适合：云端多人设计协作平台。
风险：requires_api_key
替代：Open CoDesign, Open Design
链接：https://github.com/superdesigndev/superdesign
```

### MoldUI

```text
一句话：浏览器里可视化编辑真实代码。
解决：纯 prompt 很难表达“把这个按钮挪一点”这类视觉修改。
适合：对已有前端应用做可视化 UI 调整。
不适合：从零生成完整产品原型。
风险：requires_api_key, modifies_files, experimental
替代：SuperDesign, design-extract
链接：https://github.com/Manavarya09/moldui
```

## Reasoning / Model Router

### mythos-skill

```text
一句话：Claude Code 的 Mythos 风格推理 skill。
解决：复杂工程任务容易过早动手、缺少审查和验证闭环。
适合：复杂代码分析、审计、规划和多方案比较。
不适合：直接替代 Claude Mythos 模型。
风险：experimental
替代：Tree of Thoughts, Reflexion
链接：https://github.com/chitinlabs/mythos-skill
```

### COCONUT

```text
一句话：连续潜空间推理研究项目。
解决：文本 chain-of-thought 不一定能表达所有内部推理。
适合：学习 latent reasoning 和前沿推理研究。
不适合：生产可用 agent 工具。
风险：experimental
替代：Tree of Thoughts, Recurrent Transformer
链接：https://github.com/facebookresearch/coconut
```

### NadirClaw

```text
一句话：OpenAI-compatible 模型路由和成本优化代理。
解决：所有请求都打高级模型会导致成本过高。
适合：Claude Code、Codex、Cursor、OpenClaw 的模型成本控制。
不适合：远程控制或消息平台接入。
风险：requires_api_key, experimental
替代：LiteLLM
链接：https://github.com/NadirRouter/NadirClaw
```

