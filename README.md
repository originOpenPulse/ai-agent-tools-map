# AI Agent Tools Map

AI Agent Tools Map 是一个面向开发者、技术团队和 AI 产品探索者的工具选型地图。

它不是普通 AI 工具导航站，而是按痛点、场景、架构层和风险边界整理 AI Agent 生态，帮助你快速看懂：

```text
这个工具是做什么的？
它解决什么问题？
适合什么场景？
不适合什么场景？
和同类工具有什么区别？
优先查看哪个？
使用它有什么风险？
```

## Overview

This map organizes AI agent tools by:

```text
Pain point
Use case
Architecture layer
Project type
Selection decision
```

## Start Here

Recommended reading order:

1. [项目卡片总览](project-cards.md)
2. [我想远程控制 Claude Code / Codex，怎么选？](decisions/choose-remote-agent-control.md)
3. [OpenClaw、Hermes、Zylos、SwarmClaw 怎么选？](decisions/choose-long-term-agent-platform.md)
4. [Claude Design 类工具怎么选？](decisions/choose-ai-design-tool.md)
5. [使用指南](user-guide.md)

## Find Tools By Problem

| 你想解决的问题 | 推荐入口 |
|---|---|
| 我想用手机控制 Claude Code / Codex | [Remote Agent Control](categories/remote-agent-control.md) |
| 我想把 AI 接入钉钉、飞书、Slack、Telegram | [Remote Agent Control](categories/remote-agent-control.md) |
| 我想搭一个长期 AI 助手 | [Agent Platform](categories/agent-platform.md) |
| 我想让 agent 长期记住我、沉淀 skills | [Agent Platform](categories/agent-platform.md) |
| 我想生成 UI、页面、原型、设计系统 | [AI Design](categories/ai-design.md) |
| 我想研究 Claude Mythos 类深度推理方向 | [Reasoning Research](categories/reasoning-research.md) |
| 我想理解开放平台、OAuth、Webhook、权限治理 | [Open Platform](categories/open-platform.md) |

## Categories

- [Remote Agent Control](categories/remote-agent-control.md)  
  远程控制 Claude Code、Codex、Gemini CLI 等 AI coding agent。

- [Agent Platform](categories/agent-platform.md)  
  长期运行、带记忆、skills、调度和多入口的 agent 平台。

- [AI Design](categories/ai-design.md)  
  UI 原型、设计系统、可视化编辑和设计生成工具。

- [Reasoning Research](categories/reasoning-research.md)  
  高阶推理、Claude Mythos 类方向、latent reasoning 和推理搜索。

- [Open Platform](categories/open-platform.md)  
  开放平台、OAuth、Webhook、API、应用市场和开发者生态。

## Decision Guides

- [我想远程控制 Claude Code / Codex，怎么选？](decisions/choose-remote-agent-control.md)
- [OpenClaw、Hermes、Zylos、SwarmClaw 怎么选？](decisions/choose-long-term-agent-platform.md)
- [Claude Design 类工具怎么选？](decisions/choose-ai-design-tool.md)

## Included Projects

当前收录：

```text
cc-connect
OpenACP
HAPI
ccgram
Topix Relay
OpenClaw
Hermes Agent
Zylos
SwarmClaw
NadirClaw
Open CoDesign
Open Design
SuperDesign
MoldUI
design-extract
mythos-skill
COCONUT
Tree / Graph of Thoughts
```

## Data

结构化数据：

- [projects.yaml](data/projects.yaml)
- [categories.yaml](data/categories.yaml)
- [pain-points.yaml](data/pain-points.yaml)
- [risk-tags.yaml](data/risk-tags.yaml)

## Reference

- [术语表](glossary.md)
- [风险标签体系](risk-tags.md)
- [收录与审核标准](CURATION.md)
- [贡献指南](CONTRIBUTING.md)
- [使用指南](user-guide.md)
- [安全说明](SECURITY.md)

## Scope

This repository focuses on tools and projects around:

```text
AI coding agent control
Long-running agent platforms
AI design tools
Reasoning research
Open platform integration
Model routing and cost control
```

## Contributing

欢迎补充新项目、修正分类、更新维护状态或补充风险提示。

提交前请先阅读：

- [收录与审核标准](CURATION.md)
- [贡献指南](CONTRIBUTING.md)

## License

This project is released under the [MIT License](LICENSE).
