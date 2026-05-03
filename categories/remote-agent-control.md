# Remote Agent Control

## 这个类别解决什么

AI coding agent 很强，但通常运行在电脑终端或本地项目目录里。  
Remote Agent Control 解决的是：

```text
人不在电脑前，怎么继续控制 agent？
agent 请求权限时，怎么远程批准？
团队在钉钉、飞书、Slack 里，怎么把 agent 接进去？
多个项目、多个会话怎么路由？
```

## 代表项目

| 项目 | 最适合 | 不适合 |
|---|---|---|
| cc-connect | 国内办公平台远程控制 Claude Code / Codex | 长期记忆和多 agent 编排 |
| OpenACP | Telegram / Discord / Slack 多 agent bridge | 钉钉/飞书/企业微信优先场景 |
| HAPI | 手机/Web/PWA 遥控本地 agent | 企业聊天平台工作流 |
| ccgram | Telegram 单入口控制 Claude Code | 多平台团队治理 |
| Topix Relay | Telegram topic 管理多项目 | 非 Telegram forum 用户 |

## Selection Guide

```text
用钉钉、飞书、企业微信：cc-connect。
用 Telegram、Discord、Slack：OpenACP。
只想手机遥控本地终端：HAPI。
只用 Telegram：ccgram。
Telegram 多项目隔离：Topix Relay。
```

## 风险提醒

这类工具常见风险：

```text
requires_api_key
executes_shell
modifies_files
requires_public_webhook
```

不要把工作目录设成整个磁盘，不要把 bot 暴露给不可信用户。
