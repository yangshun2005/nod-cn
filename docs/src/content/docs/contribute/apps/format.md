---
title: App 格式参考
description: 支持的 Agent Plugins 字段、Nod 扩展以及必需的契约 fixture。
sidebar:
  order: 6
---

每个已发布的 app 都必须通过 Agent Plugins Schema 和 Nod 的 app profile 校验。

## 使用的标准

| 标准                                                                           | 用途                                                              |
| ------------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| [Agent Plugins 1.0.0](https://agent-plugins.org/specification)                 | 文件夹布局、manifest、MCP 配置和客户端扩展                       |
| [Model Context Protocol](https://modelcontextprotocol.io/specification/latest) | 工具发现、调用、响应和 OAuth 设置                                 |
| [Agent Skills](https://agentskills.io/specification)                           | 可选的指令和参考文件                                              |
| [Semantic Versioning](https://semver.org/)                                     | App 定义版本                                                      |

Nod 增加了展示字段、类型化连接绑定、私有设置选项、必需的 fixture 和审批规则。第一版包含 MCP、API 和 CLI 绑定。App 卡片、Connect 流程和公开页面使用同一个 app 模型。面向其他客户端的插件可以使用本 profile 之外的功能。复制 Codex 或 Claude 插件前，请先查阅本参考。

API 和 CLI 绑定使用以下标准和约定：

- [JSON Schema 2020-12](https://json-schema.org/draft/2020-12)，用于严格的编辑器和运行时契约。
- [HTTP 语义，RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)，用于 API 方法和状态码。
- [Bearer token，RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) 和 [OpenAPI 安全方案](https://spec.openapis.org/oas/v3.2.1.html#security-scheme-object)，用于 HTTP 认证术语和请求头。
- [OAuth 安全实践，RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html)、S256 PKCE 和 [RFC 8414 元数据](https://www.rfc-editor.org/rfc/rfc8414.html)，用于浏览器登录。
- CLI 使用独立的参数向量、stdout、stderr 和退出状态。[命令行界面指南](https://clig.dev/)描述了这些约定。

HTTP 和 CLI 绑定是 Nod 扩展字段，不是 Agent Plugins 标准的附加功能。Nod 使用其现有的 API 传输和密封 CLI 运行器。

## 文件夹与包标识

使用 `src/apps/<app-id>/plugin.json`。文件夹名和 manifest 的 `name` 必须一致。Nod app ID 使用 2 到 40 个小写字母、数字或单个连字符。以字母开头，以字母或数字结尾。Agent Plugins 本身允许更宽泛的名称格式。

将 `$schema` 设为 `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`。Nod 还要求语义化的 `version` 和不超过 1,000 个字符的非空 `description`。

将 `author.name` 设为维护者的公开名称或组织。提交前补全所有生成的占位符。

标准根字段为 `$schema`、`name`、`version`、`description`、`author`、`homepage`、`repository`、`license`、`keywords` 和 `extensions`。已发布 app 的检查会拒绝未知根字段。将 Nod 扩展设为以下固定引用：

```json
{
  "io.n8n.nod": { "app": "./io.n8n.nod/app.json" }
}
```

此对象是 `extensions` 的值。Nod 设置位于 `io.n8n.nod/app.json`。标准 manifest 保留其官方 `$schema` 值。

规范 Schema 打包在 `src/server/agent-plugins/` 中。加载器不会下载 Schema。Schema 来源为 [manifest schema](https://agent-plugins.org/schemas/1.0.0/plugin.schema.json) 和 [MCP schema](https://agent-plugins.org/schemas/1.0.0/mcp.schema.json)。

## Nod 扩展

必需的 `io.n8n.nod/app.json` 以 `"$schema": "https://nod.n8n.io/docs/schemas/apps/v1/app.schema.json"` 开头。

[app schema](https://nod.n8n.io/docs/schemas/apps/v1/app.schema.json) 和 [fixture schema](https://nod.n8n.io/docs/schemas/apps/v1/contract.schema.json) 是带版本的 JSON Schema 文档。编辑器可直接读取。其源码为 `src/shared/app-definitions.ts`，该文件同时提供 TypeScript 类型和运行时校验。

| 字段           | 要求                                                              |
| -------------- | ----------------------------------------------------------------- |
| `$schema`      | 必需的 app profile v1 Schema URL                                  |
| `displayName`  | 必需的显示名称，单行，最多 80 个字符                              |
| `icon`         | 可选路径，位于 `./io.n8n.nod/` 下；SVG、PNG 或 WebP，最大 128 KB |
| `categories`   | 可选的分类名称数组，最多 10 个                                    |
| `prompts`      | 2 到 4 个具体示例请求                                             |
| `requirements` | 1 到 8 条账户、套餐、权限范围或版本要求                           |
| `limitations`  | 1 到 8 条不支持或受限行为的说明                                   |
| `connection`   | 必需的类型化 MCP、HTTP API 或 CLI 连接定义                        |

未知字段和不支持的连接组合会导致校验失败。其他客户端扩展命名空间保持各自含义。Profile 版本变更需要显式迁移。

文本字段必须包含可见文本。不得以空白字符开头或结尾。显示名称不能包含控制字符、格式字符或行分隔符，例如换行符或文本方向标记。

已发布的 Schema 文件是生成的。如果与 TypeScript 源码不一致，`pnpm check:apps` 会失败。Profile 变更时，维护者使用 `pnpm generate:app-schemas` 更新它们。

## 固定 MCP 地址

从 `mcp.json` 中选择一个命名服务器：

```json
{
  "type": "mcp",
  "server": "my-app",
  "authentication": ["oauth2"],
  "scopes": ["read"]
}
```

`scopes` 字段可选，仅在 `oauth2` 下有效。其限制见 [OAuth scopes](#oauth-scopes)。固定连接选择一种认证方式：`oauth2`、`bearer` 或 `x-api-key`。Nod 在 `X-API-Key` 中发送 API key。

`mcp.json` 必须匹配对应的 Agent Plugins Schema 版本。它必须恰好包含一个服务器，名称与连接中的 `server` 字段一致，且 `type: "streamable-http"`。其地址必须是公开 HTTPS，不含凭据、查询参数或片段。Nod 连接时还会执行 DNS 和网络检查。

静态请求头、stdio 服务器和旧版 SSE 服务器不在当前 Nod app profile 范围内。Schema 有效的 Agent Plugin 仍可能使用 Nod 不支持的功能。

## 所有者提供的实例

使用以下连接结构，并省略 `mcp.json`：

```json
{
  "type": "mcp",
  "endpoint": {
    "source": "owner",
    "path": "/mcp-server/http"
  },
  "authentication": ["oauth2", "bearer"]
}
```

路径包含以斜杠分隔的字母、数字、下划线和连字符。Nod 将其追加到用户输入的地址后。按所示顺序使用认证元组。此设置不支持固定 scopes。

Nod 在 manifest 之外应用其地址策略。只有 n8n 拥有现有的本地地址例外和固定的 localhost 探测。Token 仅发送到已保存的地址。

## HTTP API 和 CLI 绑定

使用 `type: "http"` 和公开 HTTPS 的 `url`。选择一种认证方式：`oauth2`、`bearer` 或 `x-api-key`。只有 API-key 连接接受 `apiKeyHeader`。只有 OAuth 连接接受 `scopes`、`oauth` 和 `clientIdRequired`。

使用 `type: "cli"`，配合 `command`、固定的 `source`、`authentication: ["env"]` 和 `environment` 标签映射。映射包含 1 到 16 个字段。名称最多 64 个字符。CLI fixture 提供读取检查及其超时。

API 和 CLI 文件夹省略 `mcp.json`。未知字段、额外传输、app 文件夹中的安装脚本或 Hook、静态密钥、控制请求头以及不匹配的读取 fixture 会导致必需的检查失败。密封安装器在添加凭据前，可以从声明的 CLI 源运行包安装脚本。

固定服务器地址和 CLI 下载地址必须使用端口 80 或 443 上的公开 HTTPS。OAuth 端点使用端口 443。所有者提供的 n8n 实例地址遵循单独的实例策略。

参见完整的 [API 和 CLI 示例](/contribute/apps/api-and-cli/)。

## OAuth scopes

使用 `oauth2` 的固定 MCP 和 HTTP API 连接共享相同的 `scopes` 限制：最多 30 个 scope，每个最多 100 个字符，以空格连接后最多 500 个字符。编辑器不检查连接后的长度；`pnpm check:apps` 会检查。

## Connect 表单提示

连接可以添加 `hints`：一行简短文字，最多 200 个字符，显示在 Connect 表单某个字段下方。用提示说明用户在哪里找到该值。

```json
{
  "hints": {
    "token": "Copy this token from Settings → Instance-level MCP in your n8n instance."
  }
}
```

键名对应连接所请求的字段。任何其他键都会导致校验失败。

| 连接                                           | 提示键名                       |
| ---------------------------------------------- | ------------------------------ |
| 所有者提供的实例                               | `address`、`token`             |
| 使用 `bearer` 或 `x-api-key` 的固定 MCP 或 HTTP | `token`                        |
| 使用 `oauth2` 的 HTTP                          | `clientId`                     |
| CLI                                            | 其 `environment` 中的名称      |

提示是 app 定义中的固定文本。它不包含值，Nod 仅对 app 定义的连接显示它。

## 必需的契约 fixture

每个文件夹都包含 `io.n8n.nod/contract.json`：

```json
{
  "$schema": "https://nod.n8n.io/docs/schemas/apps/v1/contract.schema.json",
  "source": "https://provider.example/docs/mcp",
  "tool": {
    "name": "find_records",
    "description": "Find records by a query.",
    "inputSchema": {
      "type": "object",
      "properties": { "query": { "type": "string" } },
      "required": ["query"]
    },
    "annotations": { "readOnlyHint": true }
  },
  "input": { "query": "synthetic example" },
  "output": { "records": [{ "id": "synthetic-record" }] }
}
```

使用有文档记录的读取工具。`input` 必须匹配其 Schema。`output` 必须包含合成 JSON 数据。支持对象、数组、字符串、数字、布尔值和 null。只读提示描述 fixture；它不会绕过 Trust。

工具名称必须为 1 到 100 个字符，且不得以 `replace_` 开头。描述必须为 1 到 2,000 个字符。将 `inputSchema.type` 设为 `object`。框架将其作为 JSON Schema 2020-12 校验，然后根据每个声明的约束（包括模式）检查示例输入。

这是 MCP fixture。在新 fixture 中设置 `type: "mcp"`。不带 `type` 的旧版 v1 MCP fixture 仍然有效。API fixture 使用 `type: "http"` 和 `request`。CLI fixture 使用 `type: "cli"`、`argv`、`format` 和 `timeoutSeconds`。参见 [API 和 CLI 示例](/contribute/apps/api-and-cli/)。

Fixture 必须匹配连接类型。加载器还会用运行时访问路径 Schema 校验规范化后的设置。离线检查不能证明外部可用性。仍需提供商接受。

## 可选 skills

将每个 skill 放在 `skills/<skill-name>/SKILL.md` 中，并带有 Agent Skills frontmatter。链接解析后，文件必须仍位于其 skill 目录内。当前加载器支持 Markdown 指南和参考文件。它不会安装或执行 skill 脚本。

## 相关资源

- [为 Nod 构建 app](/contribute/apps/)
- [测试 app](/contribute/apps/test/)
- [Agent Plugins 规范](https://agent-plugins.org/specification)