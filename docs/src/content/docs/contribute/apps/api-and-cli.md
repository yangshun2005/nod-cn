---
title: API 和 CLI 示例
description: 通过相同的应用格式、私有设置和必需的测试来添加 API 或 CLI。
sidebar:
  order: 5
---

每种方式都使用标准的 `plugin.json` 和应用元数据。只需更改带类型的 `connection` 和必需的读取测试夹具。

示例使用虚构的提供商数据。提交前请替换为真实的提供商契约。API 和 CLI 文件夹省略 `mcp.json`。

## 使用私钥的 API

在 `io.n8n.nod/app.json` 中设置：

```json
{
  "type": "http",
  "url": "https://api.provider.example/v1",
  "authentication": ["x-api-key"],
  "apiKeyHeader": "X-Access-Key"
}
```

此对象即 `connection` 字段。使用提供商的确切请求头名称。`apiKeyHeader` 可选，默认为 `X-API-Key`。`Host`、`Cookie` 等请求控制头会被拒绝。

使用 bearer 令牌时，设置 `"authentication": ["bearer"]` 并省略 `apiKeyHeader`。Nod 发送 `Authorization: Bearer <token>`。用户在私有设置中输入该值。

添加此 `io.n8n.nod/contract.json`：

```json
{
  "$schema": "https://nod.n8n.io/docs/schemas/apps/v1/contract.schema.json",
  "type": "http",
  "source": "https://provider.example/docs/api",
  "request": { "method": "GET", "path": "account" },
  "annotations": { "readOnlyHint": true },
  "output": { "id": "synthetic-account" }
}
```

路径相对于保存的基础地址。此示例检查 `/v1/account`。调用不能离开该地址前缀。Nod 仅通过保存的连接发送凭据。

运行时支持 GET、POST、PUT、PATCH 和 DELETE 应用调用。连接验证使用有文档记录的 GET 读取或 POST 读取。

## GraphQL 读取检查

使用 API 基础地址，如 `https://api.provider.example`。将测试夹具的 `request` 设为：

```json
{
  "method": "POST",
  "path": "graphql",
  "body": { "query": "query { viewer { id } }" }
}
```

保持 `annotations.readOnlyHint` 为 true。对照提供商文档审查完整查询。GraphQL 变更绝不能用作连接检查。

## 使用浏览器登录的 API

使用 `"authentication": ["oauth2"]`。Nod 使用带 S256 PKCE 的授权码登录、签发者检查、存储的刷新令牌及其现有 OAuth 客户端。

可用时使用提供商发现。当提供商记录了端点但无发现时，添加 RFC 8414 元数据：

```json
{
  "type": "http",
  "url": "https://api.provider.example/v1",
  "authentication": ["oauth2"],
  "scopes": ["records:read"],
  "clientIdRequired": true,
  "oauth": {
    "issuer": "https://auth.provider.example",
    "authorization_endpoint": "https://auth.provider.example/authorize",
    "token_endpoint": "https://auth.provider.example/token"
  }
}
```

Nod 在私有设置中要求客户端 ID。使用此处显示的回调 URL 注册公共 OAuth 客户端。应用文件不包含客户端密钥或账户凭据。

当提供商支持动态客户端注册时，在 `oauth` 中设置 `registration_endpoint` 并省略 `clientIdRequired`。Nod 注册客户端并私下存储其状态。

支持的元数据声明 `response_types_supported: ["code"]`、`code_challenge_methods_supported: ["S256"]` 和 `token_endpoint_auth_methods_supported: ["none"]`。这些是默认值。当提供商要求响应签发者参数时，复制 `authorization_response_iss_parameter_supported: true`。OAuth 端点必须使用 443 端口上的公共 HTTPS。

登录后，Nod 在保存已连接账户前运行 API 读取检查。后续 API 调用使用与 MCP 相同的凭据刷新和账户检查。

## 使用私有凭据的 CLI

在 `io.n8n.nod/app.json` 中设置：

```json
{
  "type": "cli",
  "command": "providercli",
  "source": { "npm": "@provider/cli@1.2.3" },
  "authentication": ["env"],
  "environment": {
    "PROVIDER_TOKEN": "Access token",
    "PROVIDER_ACCOUNT_ID": "Account ID"
  }
}
```

环境对象将提供商变量名映射到面向用户的标签。它不包含值。私有设置表单要求填写这些字段。值可以是短账户标识符或长令牌。

名称使用大写字母、数字和下划线。必须以 `TOKEN`、`KEY`、`SECRET`、`PASSWORD`、`_ID`、`_SID`、`USERNAME`、`USER`、`EMAIL` 或 `URL` 结尾。`LD_PRELOAD` 等运行时控制变量会被拒绝。

添加此测试夹具：

```json
{
  "$schema": "https://nod.n8n.io/docs/schemas/apps/v1/contract.schema.json",
  "type": "cli",
  "source": "https://provider.example/docs/cli",
  "argv": ["account", "view", "--json"],
  "format": "json",
  "timeoutSeconds": 30,
  "annotations": { "readOnlyHint": true },
  "output": { "id": "synthetic-account" }
}
```

参数保持独立。不要写 shell 命令字符串、将凭据放入参数，或使用 shell 或解释器作为服务命令。

对于有文档记录的文本读取，使用 `format: "text"` 和字符串 `output`。JSON 是默认值。JSON 检查将 stdout 与 stderr 分开读取。非零退出、缺少输出、无效 JSON 或超时都会阻止 Connected 结果。

读取超时为一到 120 秒。Nod 在用户选择 **Connect** 后检查读取。CLI 必须能在无交互终端的情况下工作。

### 固定安装源

只选择一个源：

```json
{ "npm": "@provider/cli@1.2.3" }
```

```json
{ "pypi": "provider-cli==1.2.3" }
```

```json
{
  "url": "https://downloads.provider.example/providercli-linux",
  "sha256": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```

使用下载文件的真实 SHA-256 摘要。直接可执行文件和支持的 tar 或 zip 归档必须包含声明的命令，且适用于私有工作区的 Linux 架构。`latest` 等标签、版本范围和缺少下载哈希都会导致验证失败。

Nod 通过其现有的密封 CLI 运行器安装声明的源。凭据仅到达该安装。普通工作区中的代码无法替换它或更改其环境。

## 以相同方式检查所有方式

```sh
pnpm check:apps my-app
```

此命令检查 Schema 并为你的应用运行合成契约。单独运行共享集成套件：

```sh
pnpm test:integration
```

集成套件检查私有设置、验证失败、重新连接、账户所有权、凭据移除、错误和 Stop。API OAuth 用例还检查 PKCE、注册、所有者客户端 ID、刷新和签发者不匹配。

合成测试夹具通过不能证明真实安装源或服务可用。批准前完成[提供商验收](/contribute/apps/test/#provider-acceptance-is-separate)。

## 相关资源

- [构建你的第一个应用](/contribute/apps/build/)
- [格式参考](/contribute/apps/format/)
- [测试应用](/contribute/apps/test/)