# 为 Nod 做贡献

感谢你帮助改进 Nod。完整指南见文档：[为 Nod 做贡献](docs/src/content/docs/contribute/index.mdx)。本页只讲要点。

所有参与者都须遵守[行为准则](CODE_OF_CONDUCT.md)。

## 参与方式

- **创建应用连接器。** 按[创建自己的连接器](docs/src/content/docs/contribute/apps/index.md)操作，其中说明了 MCP、HTTP API 和 CLI 格式、AI 构建器技能、必需的测试和审批流程。示例见[自定义连接](https://nod.n8n.io/docs/connect/community-apps/)。
- **改进文档。** 按[编写文档](docs/src/content/docs/contribute/write-docs.mdx)操作。无需运行 Nod 即可预览和构建文档站点。
- **报告 Bug**，使用 [Bug 报告表单](https://github.com/n8n-io/nod/issues/new/choose)。
- **提问或分享想法**，请到 [Discussions](https://github.com/n8n-io/nod/discussions)。
- **报告漏洞**，请按[安全策略](SECURITY.md)私下报告，绝不要发在公开 Issue 中。
- **提交 Pull Request。** 使用受支持配置的纯应用贡献按应用指南操作。其他工作若超出小修复范围，请先开 Issue 或发起讨论。

## 仅文档改动

仅改文档时，无需安装或运行 Nod，无需启动 Docker，也无需连接模型。你需要安装 Node.js 24.21.0 或更高版本，以及 pnpm 10.34.5。在仓库根目录安装文档依赖并启动站点：

```sh
pnpm --dir docs install --frozen-lockfile
pnpm --dir docs dev
```

打开 `http://localhost:4321/docs/` 预览改动。提交 Pull Request 前，先构建站点并检查内部链接：

```sh
pnpm --dir docs build
```

写作风格和页面规范见[编写文档](docs/src/content/docs/contribute/write-docs.mdx)。

## 环境搭建与检查

应用改动请按[从源码安装](docs/src/content/docs/get-started/install-from-source.mdx)操作，然后用自动重载运行 Nod：

```sh
pnpm run dev
```

使用你自己的模型密钥和账号。运行与你改动文件和改动行为相匹配的检查。文档和媒体改动只需格式、链接和视觉检查，无需应用测试或构建。文档页面、配置或代码变更时，需构建文档站点。

应用改动先从针对性测试开始。仅在需要验证受影响行为时运行更大范围的检查。见[检查与测试](docs/src/content/docs/contribute/checks-and-tests.md)。

## Pull Request

- 标题使用 [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) 格式，例如 `fix(backend): handle a missing session`。
- 每个 Pull Request 只做一处改动，填写模板，并说明改动原因和测试方式。
- 用户可见的功能需附一段简短的[功能视频](docs/src/content/docs/contribute/feature-videos.md)。
- 明确说明对审批、信任检查、Vault、登录、沙箱或所有者隔离的改动。
- 密钥、凭据和私密内容不得出现在代码、测试、日志和截图中。
- 安装或行为变化时，更新 [`docs/`](docs/README.md) 中的文档。

每处改动都由维护者审核。审核、合并和发布细节见 [Pull Request](docs/src/content/docs/contribute/pull-requests.md)。

## 许可证

Nod 采用 [Apache License 2.0](LICENSE) 许可。你提交的贡献按相同条款许可，详见许可证第 5 节。