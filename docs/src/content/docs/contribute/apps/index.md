---
title: 为 Nod 构建应用
description: 为 Nod 创建、测试并提交应用连接。
sidebar:
  label: 概述
  order: 2
---

添加应用文件夹，运行必需的检查，然后提交 Pull Request。

本指南面向社区贡献者和合作伙伴。应用是 **Apps** 中列出的服务。连接是该服务的一个账户或实例。Nod 将账户凭据与应用文件分开存储。

应用文件夹使用 [Agent Plugins 1.0.0](https://agent-plugins.org/specification)。`io.n8n.nod` 扩展指向一个设置文件，其中包含 Nod 的显示和设置字段。版本化 Schema、TypeScript 类型、运行时校验和必需检查共用同一来源。版本一支持 MCP 服务器、HTTP API 和命令行工具。每种方式都使用相同的 Apps 条目、私有设置、账户控制和公开页面。应用文件夹包含元数据和可选指南。CLI 应用使用 Nod 现有的密封安装器和运行器。

## 开始之前

- 完成[源码安装](/get-started/install-from-source/)。
- 选择提供商支持的 MCP 服务器、HTTP API 或 CLI。检查其认证、权限和限制。
- 为必需的合成测试数据和连接检查找到一个有文档记录的读取操作。
- 在[应用目录](/connect/community-apps/)中检查是否已有应用条目。

受支持的连接无需编写 TypeScript。API 和 CLI 可直接连接。用户选择应用并完成其私有设置。

使用此配置的纯应用贡献可以从一个文件夹和一个 PR 开始。如果应用需要改动 Nod 运行时，请先开 Issue 或讨论，再实施改动。

## 当前限制

版本一仅支持部分 Agent Plugins 功能。创建应用文件夹前请检查以下限制：

- 每个应用描述一个服务和一种连接方式。固定连接使用一种认证方式。
- MCP 应用使用 Streamable HTTP。应用格式不支持 stdio 服务器、旧版 SSE 服务器或静态 MCP 请求头。
- 固定 MCP 地址、HTTP API 地址和 CLI 下载地址必须使用公网 HTTPS，端口为 80 或 443。OAuth 端点必须使用 443 端口。只有 n8n 的应用设置允许本地或私有实例地址。
- CLI 应用必须在所有宿主平台的 Nod Linux 工作区中无交互运行。
- 应用文件夹不能添加安装脚本或 Hook。捆绑的技能可以包含 Markdown 指南和参考资料，但 Nod 不执行其中的脚本。

每个应用还必须在 `limitations` 中列出一到八条关于不支持或受限行为的说明。

连接要求见[规划应用](/contribute/apps/plan/)，完整的字段和传输规则见[格式参考](/contribute/apps/format/)。

## 构建与提交

| 步骤                     | 指南                                                  |
| ------------------------ | ----------------------------------------------------- |
| 选择访问方式和范围       | [规划应用](/contribute/apps/plan/)                    |
| 生成并完善应用文件夹     | [构建你的第一个应用](/contribute/apps/build/)         |
| 查看 API 和 CLI 示例     | [API 和 CLI 示例](/contribute/apps/api-and-cli/)      |
| 检查每个字段             | [格式参考](/contribute/apps/format/)                  |
| 运行必需的离线检查       | [测试应用](/contribute/apps/test/)                    |
| 满足审核要求             | [让应用通过审核](/contribute/apps/approval/)          |
| 使用 AI 编码代理         | [使用 AI 构建](/contribute/apps/build-with-ai/)       |

## 贡献会创建什么

文件夹提供应用卡片和连接设置。同一份元数据还会生成公开文档页面和社交预览图。文档构建会自动将应用加入目录。

Nod 的 n8n、Linear 和 Notion 文件夹是可用的源码示例。它们使用与社区贡献相同的加载器和检查。

## 相关资源

- [为 Nod 做贡献](/contribute/)
- [浏览自定义应用](/connect/community-apps/)
- [MCP 服务器、API 和 CLI](/connect/mcp-api-cli/)