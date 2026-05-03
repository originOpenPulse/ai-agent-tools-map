# 使用指南

## 1. 先从问题开始

选择工具前，先明确当前问题：

```text
我现在要解决什么问题？
```

例如：

```text
我想用手机控制 Claude Code。
我想把 AI 接进钉钉或 Slack。
我想搭一个长期 AI 助手。
我想生成 UI 原型。
我想研究更强的推理方法。
```

确定问题后，进入对应类别页查看候选工具。

## 2. 看项目卡片

每个项目卡片重点看这些字段：

```text
一句话
解决
适合
不适合
风险
替代
链接
```

这些字段用于快速判断项目是否符合当前需求。

## 3. 看风险标签

AI agent 工具可能会：

```text
执行 shell
修改文件
读取代码
上传上下文
保存长期记忆
需要公网 webhook
需要管理员授权
```

试用前请查看 [风险标签体系](risk-tags.md)。

## 4. 看决策指南

常用决策入口：

- [我想远程控制 Claude Code / Codex，怎么选？](decisions/choose-remote-agent-control.md)
- [OpenClaw、Hermes、Zylos、SwarmClaw 怎么选？](decisions/choose-long-term-agent-platform.md)
- [Claude Design 类工具怎么选？](decisions/choose-ai-design-tool.md)

## 5. 不要混淆不同层级

常见工具层级：

```text
cc-connect / OpenACP：
  解决消息入口和远程控制。

OpenClaw / Hermes / Zylos：
  解决长期 agent 平台、记忆、skills 和调度。

Claude Code / Codex：
  是真正执行代码任务的 runtime。

Open CoDesign / SuperDesign：
  解决 UI、原型和设计生成。

mythos-skill / COCONUT：
  解决推理流程或研究方向。
```

先判断层级，再比较同类工具。

## 6. 阅读顺序

```text
1. README.md
2. project-cards.md
3. decisions/choose-remote-agent-control.md
4. categories/agent-platform.md
5. glossary.md
6. risk-tags.md
```
