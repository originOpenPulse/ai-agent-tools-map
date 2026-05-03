# 术语表

## Agent

能根据目标调用工具、读取上下文、执行多步任务的 AI 系统。  
它不只是聊天模型，而是会“做事”。  
相关项目：OpenClaw、Hermes Agent、Zylos、SwarmClaw。

## Runtime

真正执行任务的运行时环境。  
例如 Claude Code、Codex、Gemini CLI 可以读文件、改代码、跑命令。  
相关风险：`executes_shell`、`modifies_files`。

## Gateway

把多个入口、模型、工具和 agent 管起来的中间层。  
它负责路由、权限、会话、记忆和插件。  
相关项目：OpenClaw、Hermes Agent、Zylos。

## Bridge

把一个平台的消息转换给另一个系统。  
例如把钉钉消息转给 Claude Code。  
相关项目：cc-connect、OpenACP、ccgram。

## MCP

Model Context Protocol，用于让模型或 agent 连接外部工具和数据源。  
它像是 AI 工具生态里的连接协议。  
相关场景：文件系统、浏览器、数据库、设计工具、GitHub。

## Webhook

平台主动把事件推送到你的服务地址。  
常用于 GitHub、Stripe、Slack、钉钉事件通知。  
风险：需要验签、幂等、日志和重试。

## OAuth

用户授权第三方应用访问平台数据的标准流程。  
常用于 Google、GitHub、Slack、Shopify、钉钉等开放平台。  
它解决“谁允许这个应用访问什么数据”的问题。

## BYOK

Bring Your Own Key，用户使用自己的模型 API Key。  
优点是灵活，缺点是要保护 key。  
相关风险：`requires_api_key`。

## PWA

Progressive Web App，可以像 App 一样安装到手机或桌面。  
相关项目：HAPI。

## Latent Reasoning

让模型在内部连续空间中推理，而不是只输出文字思维链。  
相关方向：COCONUT、Claude Mythos 类研究。

## Test-time Compute

模型在推理阶段花更多计算来提升答案质量。  
相关方向：Recurrent Transformer、Looped Transformer、Tree of Thoughts。

