---
title: 用 AI 构建应用
description: 使用仓库的 Agent Skill 和脚手架命令创建并检查 Nod 应用。
sidebar:
  order: 9
---

使用 `create-nod-app` Agent Skill，采用与人类贡献者相同的脚手架和检查流程。

该 Skill 位于 [`.agents/skills/create-nod-app/SKILL.md`](https://github.com/n8n-io/nod/blob/main/.agents/skills/create-nod-app/SKILL.md)，使用开放的 Agent Skills 格式。

## 从 Nod 仓库开始

在能发现仓库 Agent Skills 的 Agent 中，输入：

```text
Use $create-nod-app to add an app for <service>.
Use the provider's official documentation. Choose its MCP server, HTTP API, or CLI.
Scaffold the app, add synthetic contract data, and run the required checks.
Report provider checks separately from offline test results.
```

如果 Agent 未发现 `.agents/skills`，让它先读取该 `SKILL.md` 路径。生成文件和运行离线检查无需提供商密钥。

## 该 Skill 做什么

该 Skill 检查支持的接口，读取提供商的官方契约，并运行 `pnpm create:app`。它填充 manifest 和必需的 fixture，然后运行 `pnpm check:apps` 及相关集成检查。

它还会检查生成的公开页面和社交预览。若缺少提供商验收，它会如实报告，而不是编造登录成功。

## 审查结果

检查接口、认证、所需账户套餐、读取操作和示例请求。对于 CLI 应用，检查确切的包或下载来源及凭证标签。确认公开页面没有承诺不支持的功能。

对于 MCP 应用，对照提供商的官方文档检查服务器地址、OAuth 作用域和确切的工具名称。

AI 输出仍需经过[审批审查](/contribute/apps/approval/)。该 Skill 无法授予权限、创建提供商 OAuth 应用或批准贡献。

## 相关资源

- [为 Nod 构建应用](/contribute/apps/)
- [构建你的第一个应用](/contribute/apps/build/)
- [测试应用](/contribute/apps/test/)