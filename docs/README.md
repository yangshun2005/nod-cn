# Nod 文档

[Nod 文档](https://nod.n8n.io/docs/)的源码，使用 [Astro Starlight](https://starlight.astro.build) 构建，托管在 Cloudflare Pages 上。**Docs** 工作流负责构建并检查站点，在 `main` 分支上将其与落地页一起部署到 nod.n8n.io；参见[发布文档](src/content/docs/contribute/write-docs.mdx#publish-the-docs)。

```sh
pnpm --dir docs install --frozen-lockfile
pnpm --dir docs dev
pnpm --dir docs build
```

开发服务器在 `http://localhost:4321/docs/` 打开。构建时遇到失效链接会失败。

从[创建你自己的连接器](src/content/docs/contribute/apps/index.md)开始添加应用。[自定义应用目录](src/content/docs/connect/community-apps.mdx)和可分享页面使用与 Nod 相同的应用文件夹。

| 路径                                | 内容                                                                                          |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `src/content/docs/`                 | 编写的指南和参考页面。文件夹和文件名构成 URL。                             |
| `src/pages/connect/community-apps/` | 应用落地页和社交图片，由仓库根目录的 `src/apps/` 生成。                 |
| `src/assets/`                       | Logo 和截图，仅含合成数据。                                                       |
| `src/styles/theme.css`              | Nod 主题，源自 n8n 品牌配色。                                                             |
| `src/pages/waitlist.astro`          | `/waitlist/` 的等候名单页面。注册信息进入 n8n 上的等候名单工作流，再传给 Customer.io。      |
| `src/pages/next.astro`              | `/next/` 的落地页，也是 nod.n8n.io 的根页面，包含 `src/scripts/` 和 `src/styles/nod.css`。 |
| `astro.config.mjs`                  | 侧边栏分区、插件和站点地址。                                                        |

阅读[编写文档](src/content/docs/contribute/write-docs.mdx)了解写作风格、页面模板、组件和图表。