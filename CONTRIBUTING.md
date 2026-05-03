# Contributing

感谢你帮助维护 AI Agent Tools Map。

这个项目不是普通链接目录。提交新工具时，请尽量说明：

```text
它解决什么痛点？
适合什么场景？
不适合什么场景？
它和同类项目有什么区别？
它有哪些风险？
```

## 提交方式

你可以通过以下方式贡献：

```text
1. 提交新项目
2. 更新项目状态
3. 修正分类
4. 补充风险标签
5. 改进决策指南
6. 补充术语解释
```

## 新项目收录要求

请至少提供：

```text
项目名
官网或 GitHub 地址
一句话定位
解决的痛点
适合场景
不适合场景
同类替代品
项目类型：open_source / commercial / research / plugin / protocol
风险标签
```

推荐同时更新：

```text
data/projects.yaml
project-cards.md
对应 categories/*.md
相关 decisions/*.md
```

## 内容风格

请使用清晰、直接、对新手友好的表达。

推荐：

```text
cc-connect 把钉钉、飞书、Telegram、Slack 等聊天平台接到 Claude Code / Codex。
它适合国内办公平台远程控制 AI coding agent。
```

不推荐：

```text
下一代全栈智能体协议生态革命性工具。
```

## 风险标注

如果项目会执行命令、修改文件、上传代码、保存记忆或要求公网 webhook，请务必标注风险。

可用标签见：

- [risk-tags.md](risk-tags.md)

## Pull Request Checklist

提交 PR 前请确认：

```text
[ ] 项目分类清楚
[ ] 写明解决的痛点
[ ] 写明适合和不适合场景
[ ] 补充风险标签
[ ] 补充替代项目
[ ] 链接可访问
[ ] 没有冒充官方项目
```

