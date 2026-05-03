# 风险标签体系

## 为什么需要风险标签

AI agent 工具可能会读取代码、执行命令、上传上下文、保存长期记忆。  
小白用户需要在试用前知道风险在哪里。

## 标签

| 标签 | 含义 |
|---|---|
| `requires_api_key` | 需要输入 OpenAI、Anthropic、GitHub 等 API key |
| `executes_shell` | 可以执行 shell 命令 |
| `modifies_files` | 可以修改本地文件或代码库 |
| `uploads_code` | 可能上传代码或上下文到远程模型/服务 |
| `stores_memory` | 保存长期记忆或用户偏好 |
| `requires_public_webhook` | 需要公网 webhook 或内网穿透 |
| `needs_admin_permission` | 需要平台管理员授权 |
| `unclear_license` | license 不明确 |
| `experimental` | 实验性质，生产使用要谨慎 |
| `low_maintenance` | 维护不活跃 |
| `cloud_dependency` | 强依赖云端服务 |
| `self_hosting_required` | 需要自行部署和维护 |

## 使用原则

```text
风险标签不是劝退用户，而是帮助用户正确使用。
高风险工具也可以很有价值，但必须让用户知道边界。
```

