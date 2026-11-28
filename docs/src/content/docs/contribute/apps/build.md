---
title: 构建你的第一个应用
description: 使用脚手架创建 MCP、API 或 CLI 应用，并补全其必需文件。
sidebar:
  order: 4
---

用脚手架命令创建应用文件夹，然后补全其中未完成的字段。

## 生成文件

选择一种方式，在仓库根目录运行对应命令。将示例地址、包名和凭据名称替换为提供方的值。

### MCP 服务器

```sh
pnpm create:app my-app --type mcp --name "My App" --url https://mcp.example.com/mcp --auth oauth2
```

省略 `--type` 时默认为 MCP。认证方式可选 `oauth2`、`bearer` 或 `x-api-key`。

### HTTP API

```sh
pnpm create:app my-app --type http --name "My App" --url https://api.example.com/v1 --auth bearer
```

认证方式可选 `oauth2`、`bearer` 或 `x-api-key`。自定义密钥请求头、OAuth 元数据和 GraphQL 读取检查请参考 [API 示例](/contribute/apps/api-and-cli/)。

### 命令行工具

```sh
pnpm create:app my-app --type cli --name "My App" --command mycli --npm @provider/cli@1.2.3 --env PROVIDER_TOKEN --auth env
```

选择一个固定来源：`--npm <package@version>`、`--pypi <package==version>` 或 `--download <binary-url> --sha256 <digest>`。每个必需凭据都要重复一次 `--env`。在生成的应用文件中为每个字段设置清晰的标签。

该命令会拒绝无效选项、不安全地址和未固定版本的 CLI 来源。它只写入文件，不联系提供方，也不安装命令。示例地址为保留地址，运行命令前必须替换。

所有方式都使用以下目录结构。只有固定 MCP 应用包含 `mcp.json`：

```text
src/apps/my-app/
  plugin.json
  mcp.json
  io.n8n.nod/
    app.json
    contract.json
```

该命令不会替换已存在的目录。生成的占位内容在你补全之前会故意无法通过校验。

## 补全清单

在 `plugin.json` 中设置维护者、描述和版本。保持其 Nod 引用不变。

编辑 `io.n8n.nod/app.json`：

1. 设置显示名称。
2. 在 `prompts` 中添加具体的示例请求。
3. 说明账户、套餐、权限范围和提供方版本要求。
4. 在 `limitations` 中说明不支持的行为。
5. 补全所选方式对应的类型化连接字段。仅在提供方要求时添加 OAuth 权限范围。

如需图标，添加 `io.n8n.nod/icon.svg`，并将 `icon` 设为 `./io.n8n.nod/icon.svg`。也支持 PNG 和 WebP。图片须小于 128 KB。资源名称只能使用字母、数字、下划线或连字符。

保留生成的 `$schema` 值。支持 JSON Schema 的编辑器会用它完成字段补全和错误检查。CI 使用相同的定义。

不要在这些文件中放入令牌、密码、私有服务器地址或客户数据。

## 补全必需的测试夹具

编辑 `io.n8n.nod/contract.json`。将 `source` 设为提供方文档。补全读取工具、HTTP 请求或 CLI 参数数组。使用合成响应数据。

API 和 CLI 应用在设置期间使用同一读取操作验证访问权限。离线框架使用合成响应或受控子进程，绝不调用真实提供方。参见[测试应用](/contribute/apps/test/)。

## 按需添加指南

对于模型无法从接口推断的流程，使用 `skills/<app-id>/SKILL.md`。API 和 CLI 应用应描述支持的操作并链接到提供方参考。保留必需的 `name` 和 `description` front matter。详细流程放入 Markdown 参考文件。

应用技能与 Nod 的其他指南一同加载。技能名称在整个库中必须唯一。凭据和权限保留在运行时中。

## 检查与预览

```sh
pnpm check:apps my-app
pnpm dev
```

打开 **Apps** 找到新条目。在不连接私有账户的情况下检查设置。运行文档构建并预览其目录页：

Nod 在启动时读取应用定义。更改应用文件夹后需重启开发服务器。

```sh
pnpm --dir docs install --frozen-lockfile
pnpm --dir docs build
pnpm --dir docs preview
```

页面位于 `/docs/connect/community-apps/my-app/`。其社交图片为该地址下的 `social.png`。

## 使用实例地址

当用户提供自己的服务器地址时，参照 n8n 的连接形式。在 Nod 扩展中使用所有者提供的端点，并省略 `mcp.json`。参见[格式参考](/contribute/apps/format/)。

目前只有 n8n 使用私有或本地实例地址。新应用无法通过其清单启用私有网络访问。

## 相关资源

- [为 Nod 构建应用](/contribute/apps/)
- [API 和 CLI 示例](/contribute/apps/api-and-cli/)
- [格式参考](/contribute/apps/format/)
- [测试应用](/contribute/apps/test/)