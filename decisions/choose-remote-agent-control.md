# 我想远程控制 Claude Code / Codex，怎么选？

## 1. 先判断你的入口

```text
我用钉钉/飞书/企业微信：cc-connect
我用 Telegram/Discord/Slack：OpenACP
我只想手机/Web 遥控本地终端：HAPI
我只用 Telegram：ccgram
我用 Telegram forum 管多个项目：Topix Relay
```

## 2. 候选对比

| 项目 | 强项 | 代价 |
|---|---|---|
| cc-connect | 国内办公平台支持强，多平台多 agent | 需要配置平台凭证 |
| OpenACP | 海外聊天平台和协议化 bridge | 国内平台不是重点 |
| HAPI | Web/PWA 体验好，像手机遥控器 | 不主打聊天平台生态 |
| ccgram | Telegram 轻量简单 | 单平台能力为主 |
| Topix Relay | Telegram topic 多项目隔离 | 依赖 Telegram forum 使用习惯 |

## 3. 推荐路径

```text
个人国内用户：cc-connect -> HAPI
个人海外用户：HAPI -> ccgram -> OpenACP
团队 Slack/Discord：OpenACP
团队钉钉/飞书：cc-connect
Telegram 多项目：Topix Relay
```

## 4. 风险提示

远程控制 coding agent 时，至少注意：

```text
不要把工作目录设成整个磁盘
不要把 bot 暴露给不可信用户
API key 不进聊天记录
危险命令保持人工确认
先从只读任务测试
```

