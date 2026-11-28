---
title: Pull Request
description: 为 Pull Request 命名、准备评审、完成合并，并了解 Dependabot 更新如何自动合并。
sidebar:
  order: 4
---

本页说明如何命名和准备 Pull Request、如何评审与合并，以及依赖更新如何流入。

## 编写标题

每个 Pull Request 标题都遵循 [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)：`type(scope): description`。scope 可选。破坏性变更在冒号前加 `!`。**Conventional PR title** 检查会拒绝其他格式的标题。

| 标题                                     | 含义                     |
| ---------------------------------------- | ------------------------ |
| `fix(backend): handle a missing session` | 后端的一个缺陷修复       |
| `feat(web): add keyboard controls`       | Web 客户端的一个新功能   |
| `docs: explain the browser tabs`         | 无 scope 的文档变更      |
| `feat(api)!: remove the old route`       | 一个破坏性变更           |

使用以下类型之一：

| 类型                   | 用途                       |
| ---------------------- | -------------------------- |
| `feat`                 | 新功能                     |
| `fix`                  | 缺陷修复                   |
| `perf`                 | 性能改进                   |
| `refactor`             | 不改变行为的代码变更       |
| `docs`                 | 仅文档                     |
| `test`                 | 仅测试                     |
| `build`、`ci`、`chore` | 构建工具、CI 工作流和维护  |
| `style`                | 仅格式                     |
| `revert`               | 撤销先前的变更             |

标题的意义不止于检查。桌面发布说明会按类型对已合并的变更分组。

## 准备 Pull Request

- **保持聚焦**于一项变更，并填写模板。
- **说明原因**：为什么需要这项变更，以及你如何测试。UI 变更请附截图或短视频。新功能请制作[功能视频](/contribute/feature-videos/)。
- **标明安全敏感变更。** 涉及审批、信任检查、Vault、登录、沙箱或所有者隔离的变更会被更严格地评审，且需要测试。
- **不要包含机密信息。** 代码、测试、日志或截图中不得出现密钥、凭据、真实账号或私密内容。
- **遵循现有风格。** Nod 的代码不写注释和 JSDoc，文档使用简短平实的句子。

模板的检查清单要求你审查变更、对其负责，并列出适用的检查项。无论变更由你还是编码代理编写，都适用此要求。文档和媒体变更不需要应用测试或构建。参见[检查与测试](/contribute/checks-and-tests/)选择检查项。

## 评审与合并

```mermaid
flowchart LR
  open([Open the PR]):::accent --> ci[CI and<br/>title check]
  ci --> review[Maintainer<br/>review]
  review --> merge[Squash merge<br/>to main]:::go
  merge --> after[Next desktop release<br/>or server update]:::muted
```

- 首次贡献者的工作流需维护者批准后才会启动。
- 每项变更都由维护者评审。
- 普通 Pull Request 使用压缩合并（squash merge）。也允许合并提交（merge commit）。变基合并（rebase merge）已关闭。
- 合并时保持 Pull Request 标题作为提交标题。

:::note[致维护者]
在 `main` 的状态检查中要求 **Conventional PR title**。在合并设置中，压缩合并和合并提交都使用 Pull Request 标题和空正文。在 Actions 设置中，保持默认工作流权限为只读；每个工作流自行声明所需权限。
:::

## 从合并到发布

已合并的变更在下一个桌面版本中到达桌面用户。维护者运行 **Release desktop**，合并其版本 Pull Request，CI 发布一个 GitHub release。已安装的 Mac 和 Windows 应用随后自行更新。Linux x64 预览用户安装下一个 Flatpak 包。参见[桌面发布](/contribute/desktop-releases/)。自托管服务器遵循[服务器更新流程](/deploy/server-operations/)；合并不会更新正在运行的服务器。

## 依赖更新

[Dependabot](https://github.com/n8n-io/nod/blob/main/.github/dependabot.yml) 每周一欧洲/里斯本时间 06:00 检查更新。覆盖范围包括应用、桌面应用和文档站点的 npm 包、GitHub Actions、Dockerfile 和 Compose 镜像。

| 规则     | 作用                                                                                                                                                                         |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 冷却期   | 版本更新需等待该版本发布至少三天。安全更新不等待。                                                                                                                           |
| 分组     | 相关的 npm 包一起更新，例如 Pi、Tiptap、聊天 SDK、React 和 Tailwind。同一 Docker 镜像的补丁和次要更新跨文件夹共用一个 Pull Request。                                        |
| 数量限制 | 每个生态系统最多 10 个打开的版本更新 Pull Request。安全更新有 GitHub 设置的单独限制。                                                                                        |
| 自动合并 | 已验证的补丁和次要更新在必需检查通过后自动合并。组内每个依赖都必须符合条件。                                                                                                 |

```mermaid
flowchart TD
  pr[Dependabot PR] --> kind{{Patch or minor,<br/>stable 1.0 or later?}}
  kind -- no --> manual[Manual review]:::stop
  kind -- yes --> checks{{Required checks pass?}}
  checks -- no --> open[Stays open]:::muted
  checks -- yes --> merge[Approve and<br/>squash-merge]:::go
  merge --> main[Run CI on main]
```

主要版本更新、1.0 之前的 npm 版本、npm 预发布版和未分类的更新始终等待人工处理。GitHub Actions 更新也是如此，因为它们会修改工作流文件。CI 通过可降低更新风险，但不保证兼容性。

[合并工作流](https://github.com/n8n-io/nod/blob/main/.github/workflows/dependabot-auto-merge.yml)从不检出 Pull Request 代码。它将批准和合并绑定到一个已签名的 Dependabot 提交，并最多等待检查 60 分钟。如果检查失败或提交发生变化，Pull Request 保持打开。修复或重跑 CI 后，如有需要请重跑合并工作流。

GitHub 不会因使用 `GITHUB_TOKEN` 进行的合并而触发工作流，因此该工作流自行在 `main` 上启动 CI。它验证合并后的源码；不会部署文档或更新正在运行的服务器。如果触发失败，请手动在 `main` 上重跑 CI。

<details>
<summary>仓库设置中自动合并所需的条件</summary>

- `main` 上要求 `Checks, tests and build`、`Secret scanning` 和 `Conventional PR title`，且分支必须是最新的。
- `main` 要求一次批准评审。
- 允许 GitHub Actions 批准 Pull Request。其批准满足一次评审规则。
- `auto-merge` 任务本身不是必需检查，因为它要等待必需检查。

</details>

:::caution[并非所有固定版本都被覆盖]
Dependabot 不会更新 Dockerfile 中内联安装的 Python 包、由固定工作流命令下载的工具，或桌面运行时的自定义构建锁文件。这些需手动更新。它也会跳过 `@composio/client`，该包必须与 `@composio/core` 依赖的确切版本一致：两者需一起修改。
:::

## 相关资源

- [为 Nod 做贡献](/contribute/)
- [检查与测试](/contribute/checks-and-tests/)
- [桌面发布](/contribute/desktop-releases/)
- [编写文档](/contribute/write-docs/)