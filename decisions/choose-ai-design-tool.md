# Claude Design 类工具怎么选？

## 1. 先判断你的目标

```text
我要本地开源 Claude Design 替代：Open CoDesign
我要多 agent 设计环境：Open Design
我要在 IDE 里生成 UI mock：SuperDesign
我要可视化改真实代码：MoldUI
我要提取网站设计系统：design-extract
我要自托管 Artifacts 体验：open-artifacts
```

## 2. 对比表

| 项目 | 强项 | 不适合 |
|---|---|---|
| Open CoDesign | 本地优先、多模型、多格式导出 | 真实代码可视化编辑 |
| Open Design | 多 agent、多 design system | 极简用户 |
| SuperDesign | IDE 内设计生成 | 云端多人设计协作 |
| MoldUI | 点选真实 UI 并生成代码 diff | 从零生成大原型 |
| design-extract | 提取设计系统和 tokens | 直接生成完整产品 |

## 3. 推荐路径

```text
产品经理做原型：Open CoDesign
前端开发者做 UI：SuperDesign
已有项目微调 UI：MoldUI
想参考某网站风格：design-extract
想搭开放设计工作台：Open Design
```

## 4. 不要混淆

```text
Claude Design 类：解决设计产物生成
cc-connect 类：解决远程控制 agent
OpenClaw/Hermes 类：解决长期 agent 平台
Claude Mythos 类：解决深度推理和研究方向
```

