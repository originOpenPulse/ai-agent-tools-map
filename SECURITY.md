# Security Policy

AI Agent 工具可能具有较高权限，例如读取代码、执行 shell、修改文件、上传上下文或保存长期记忆。

本项目不会直接运行这些工具，但会尽量标注风险，帮助用户安全选型。

## 风险标签

请查看：

- [risk-tags.md](risk-tags.md)

常见风险包括：

```text
requires_api_key
executes_shell
modifies_files
uploads_code
stores_memory
requires_public_webhook
needs_admin_permission
unclear_license
experimental
low_maintenance
self_hosting_required
```

## 报告安全风险

如果你发现某个收录项目存在明显风险，例如：

```text
冒充官方项目
疑似钓鱼
窃取 API key
恶意上传代码
隐藏执行命令
license 或来源不清
```

请通过 GitHub issue 提交安全风险报告，或提交 PR 添加风险标签。

## 安全使用检查清单

试用任何 AI agent 工具前：

```text
先阅读源码和安装脚本
不要把工作目录设成整个磁盘
不要把 API key 写进聊天记录或公开配置
先用只读任务测试
高风险命令保持人工确认
团队使用前先做权限和审计设计
```
