---
title: 检查与测试
description: 为你的改动选择合适的检查，使用 Git 钩子，并了解适用的测试与 CI 检查。
sidebar:
  order: 2
---

选择与你改动的文件和行为相匹配的检查。本页说明可用的命令、Git 钩子、测试策略和 CI 检查。

## 选择检查

从针对性检查开始。只有当改动影响共享行为，或针对性检查无法验证时，才运行更广泛的检查。

| 如果你改动了 | 检查 |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| README、贡献者说明或媒体文件 | 格式化改动的文本文件，检查链接，并审阅渲染后的文本和媒体。无需应用 lint、测试和构建。 |
| 文档站点页面、配置或代码 | 运行 `pnpm --dir docs build` 并审阅受影响的页面。 |
| 应用代码 | 运行针对性测试，以及受影响行为所需的类型、导入、格式化或构建检查。 |

例如，用以下命令检查 README 格式：

```sh title="Terminal"
pnpm exec prettier --check README.md
```

开发时运行单个测试文件：

```sh title="Terminal"
pnpm exec tsx --test tests/approvals.test.ts
```

## 可用的应用检查

应用连接器改动必须通过 `pnpm check:apps`。必需的 CI 工作流始终运行此命令。fixtures 和独立的提供商验收见[测试应用](/contribute/apps/test/)。

需要验证应用改动时使用以下命令。它们不是打开每个 Pull Request 的前提条件。

```sh title="Terminal"
pnpm run check
pnpm test
pnpm run test:integration
pnpm run build
```

`pnpm run check` 检查类型、lint 规则、导入边界和格式化。`pnpm run typecheck` 使用固定版本的 Bun 类型检查器。`pnpm run lint` 运行 Oxlint 和导入检查。`pnpm install` 安装这两个工具。应用及其测试仍在 Node.js 上运行。`pnpm test` 运行确定性测试，在没有 `TEST_DATABASE_URL` 时跳过数据库用例。集成命令在 Linux 中运行所有测试，使用一次性 PostgreSQL 和 Chromium fixtures。构建命令检查类型并构建应用。

## Git 钩子

`pnpm install` 通过 [Lefthook](https://github.com/evilmartians/lefthook) 设置 Git 钩子。

| 钩子 | 运行内容 |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Pre-commit | Prettier 格式化暂存的文件。如果安装了 [Gitleaks](https://github.com/gitleaks/gitleaks)，它会扫描这些文件中的密钥。 |
| Pre-push | `pnpm run typecheck` 和 `pnpm run lint` 并行运行。 |

密钥扫描在测试和 fixtures 中跳过通用关键词检查。已知密钥格式在任何地方都会失败，因此测试值请保持为合成数据。

## 受影响区域的检查

| 如果你改动了 | 还需运行 |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `desktop/` | `pnpm run desktop:test` |
| `deployment/self-host/` | [Self-host bundle](https://github.com/n8n-io/nod/blob/main/.github/workflows/self-host-bundle.yml) 中的服务器和独立包检查 |
| `evals/` | `pnpm --dir evals run check` 和 `pnpm --dir evals test` |
| 文档站点页面、配置或代码 | `pnpm --dir docs build` |

Linux 发布打包请在 Actions 中运行 **Build Linux desktop**。它构建 x64 运行时和 Flatpak，安装包，并检查其中的引擎。它还通过已安装的沙箱向私有 D-Bus 服务发送并释放睡眠阻止请求。移除任一电源服务权限都必须阻止其请求。这些检查不会挂起运行器。工作流将检查过的包保存为 `desktop-linux-x64`。桌面发布工作流需要此构建。完整的 KVM 启动和桌面集成仍需 Linux 桌面检查。见 [Linux 构建](/contribute/desktop-releases/#build-a-linux-flatpak)。

[能力评估](/contribute/evals/)调用实时模型，因此不属于这些检查。它们每晚和按需运行。

评估框架变更时，CI 会为其数据库检查启动 PostgreSQL。这些检查使用合成数据和一次性 Schema。

## 安全检查

**Security analysis** 工作流在 Pull Request、`main` 上以及每周运行。Semgrep 在仓库上运行其 `p/ci` 规则。错误级别的发现会使任务失败。指标和版本检查已关闭。请审阅解析器警告，因为部分解析可能导致代码未被检查。本地运行相同检查：

```sh
semgrep scan --config p/ci --severity ERROR --metrics off --disable-version-check --error .
```

仓库公开时，CodeQL 检查 JavaScript、TypeScript 和 Python。仓库私有时如需使用，请启用 GitHub Code Security 并将 `NOD_PRIVATE_CODEQL` 设为 `true`。该工作流不改变仓库访问权限或分支保护。

CI 还会对所有获取的 Git 引用和检出内容运行 Gitleaks。它通过已认证的 GitHub API 下载固定版本的扫描器，并在解压前校验其 SHA-256。`.gitleaks.toml` 中的例外指定了确切的公开值、源哈希或合成 fixtures。不要为有效凭据添加例外。

Windows CI 通过已认证的 GitHub API 下载 Electron。下载、缓存归档、原生 fixtures 和发布构建使用固定 Electron 包附带的校验和。下载令牌仅限其准备步骤使用，不会传给测试应用。

Windows CI 从发布者处下载 NSIS 3.13，并在安装前校验固定的 SHA-256。两个 Windows 任务都使用此编译器。它们不需要 Chocolatey 包源。

原生 Mac 更新 fixtures 也使用固定 Electron 包附带的校验和。它们无需单独下载校验和即可验证归档。

检查各包的依赖公告：

```sh
pnpm audit
pnpm --dir desktop audit
pnpm --dir docs audit
```

工作区镜像使用 `--require-hashes` 从 `src/providers/docker/workspace-artifacts.txt` 和 `workspace-video.txt` 安装 Python 包。其 `.in` 文件保存直接依赖。更新文件时，修改其 `.in` 文件并用 `uv` 编译：

```sh
uv pip compile src/providers/docker/workspace-artifacts.in --python-version 3.11 --python-platform x86_64-manylinux_2_28 --generate-hashes --no-header --no-annotate --output-file src/providers/docker/workspace-artifacts.txt
```

对 `workspace-video.in` 使用相同命令。检查 Linux AMD64 和 ARM64 两种安装。桌面运行时指纹包含两个锁文件，因此变更需要新的运行时包。

更改仓库可见性前，扫描所有分支和标签。审阅现有发布版本、Actions 日志和可下载构建产物中的私有内容。GitHub 会随仓库公开现有 Actions 历史和日志。发布前轮换任何已暴露的凭据；删除其当前文件不会移除 Git 历史。

## 集成测试

`pnpm run test:integration` 在 Linux 中运行所有测试文件，使用 Chromium 和一次性 PostgreSQL 数据库。它绝不使用你的本地数据库或凭据。

```mermaid
flowchart LR
  build[构建 Web 包<br/>和浏览器镜像] --> net[创建内部<br/>Docker 网络]:::muted
  net --> db[(一次性<br/>PostgreSQL)]
  net --> run[用 Chromium<br/>运行所有测试]:::accent
  run --> clean[移除容器<br/>和网络]
```

该网络无互联网访问，源文件夹以只读方式挂载。任何测试被跳过则运行失败。

将独立的浏览器用例放在匹配的测试文件中，以便在独立进程中运行。在检查重试结果的 fixtures 中使用短重试间隔，而非延迟。保持相同的请求次数和失败检查。

不要让测试真实等待实时窗口，例如超时、退避、速率限制或刷新间隔。通过选项传入短值、移动存储的截止时间，或使用测试运行器的模拟计时器。仅等待的测试会让所有人的每次运行都变慢。

审批应用用例共享一个应用并按顺序运行，因此无法在一个进程内并行运行。[`tests/approvals-application-cases.ts`](https://github.com/n8n-io/nod/blob/main/tests/approvals-application-cases.ts) 将用例分为三部分，三个小测试文件各自在独立进程中运行一部分。将用例添加到其所属部分。运行全部：

```sh title="Terminal"
pnpm exec tsx --test tests/approvals-application-*.test.ts
```

检查旧控件绑定时，等待受控帧加载完成。导航挂起时，重新加载仍可能显示之前的文档。

## 端到端测试

[`tests/e2e.test.ts`](https://github.com/n8n-io/nod/blob/main/tests/e2e.test.ts) 检查用户发送多条消息、引导和停止工作、或 Nod 重启时的感受。它在子进程中启动真实的 Nod：服务器、线程 worker、Pi 运行时、任务会话、调度和信任检查，使用 `TEST_DATABASE_URL` 指向的 PostgreSQL 数据库中的一次性 Schema。只有模型是脚本化的。没有记忆或信任模型，因此外部操作会询问，审批场景除外：它们添加脚本化检查器，仅当先前的所有者消息要求暂停合成调度时才允许调度暂停，以检查请求在从简短回复启动的任务中仍能到达信任检查，以及无人请求的步骤仍等待审批卡片。运行无需密钥，每次结果相同。测试像 Web 应用一样通过 HTTP API 与 Nod 通信，并在真实 `SIGKILL` 后重启它。

```mermaid
flowchart LR
  test([场景]):::accent -- 消息、回复、停止 --> nod[子进程中的<br/>真实 Nod]
  nod --> pi[Pi 运行时]
  pi -- 每个请求 --> model[脚本化模型]:::muted
  nod --> db[(一次性<br/>Schema)]
  test -- 不变量 --> db
```

脚本化模型在框架关心的方面表现得像真实模型。它从请求数据中读取每条所有者消息，并在开始工作前用反应确认每条新消息，因此被引导的消息会像实时模型一样堆积。其工具通过 `codemode` 执行。

| 消息开头 | 脚本化模型的行为 |
| ------------------- | --------------------------------------------------------------------------------------- |
| `task:` | 为该消息启动任务。任务以 `Done:` 及其指令结束 |
| `hold:` | 等待场景用相同文本调用 `release`，或轮次停止 |
| 其他 | 回答 `Answer:` 和该消息。定时运行通过 `send_message` 发送答案 |

同时包含 `linger:` 的 `task:` 消息会在启动任务后保持聊天轮次工作，直到场景用相同文本调用 `release`。添加 `hold:` 可同时保持任务工作，例如 `task: linger: hold: book the venue`。两者结合可在聊天及其新任务运行时中断 Nod。

每个场景后，`nod.violations()` 检查用户依赖的不变量：

- 没有轮次保持排队或运行，没有任务保持打开。
- 除场景预期的之外，没有轮次失败。
- 每个任务的首个轮次从其服务的所有者消息开始，其标题与该消息匹配。
- 每条所有者消息都得到回复、反应或任务。
- 没有所有者消息运行多次。

添加场景时，在 `tests/e2e.test.ts` 中添加子测试。用 `send`、`release`、`stopTask`、`stopAll`、`crash` 和 `restart` 驱动 Nod，检查用户可见结果，然后断言 `nod.violations()` 为空。场景必须在没有其保护的修复的代码上失败：依赖前先在 `main` 上运行一次。设置 `NOD_E2E_KEEP=1` 可在运行后保留包含已保存 Pi 会话的数据文件夹。

将 `TEST_DATABASE_URL` 指向一次性 PostgreSQL，绝不要指向你正常的本地数据库：

```sh title="Terminal"
docker run -d --rm --name nod-e2e-db -p 127.0.0.1:55432:5432 -e POSTGRES_USER=nod -e POSTGRES_PASSWORD=nod postgres:17-alpine
TEST_DATABASE_URL=postgres://nod:nod@127.0.0.1:55432/nod pnpm exec tsx --test tests/e2e.test.ts
```

当改动到达其导入的代码时，CI 会与其他测试一起运行它。能力评估每晚用真实模型评分相关结果，例如连续两个请求的 `two-requests-flight-then-tickets`，以及无需二次提问的发送的 `send-it-after-a-draft`。见[评估](/contribute/evals/)。

## 手动验收框架

[`scripts/e2e-nod.ts`](https://github.com/n8n-io/nod/blob/main/scripts/e2e-nod.ts) 使用已配置的模型密钥、一次性本地数据库 Schema 以及隔离的浏览器和工作区容器运行手动场景。框架提供记忆和分类策展器。其引导和信任审阅使用所选模型的 `medium` 级别，与生产一致；若模型不支持 `medium`，则使用其首个公布的级别。你可以通过已配置的应用路径检查带类型的审批、拒绝和过期。没有 `nod-workspace` 容器时，将 `NOD_E2E_NETWORK` 设为你为框架创建的 Docker 网络，将 `NOD_E2E_WORKSPACE_IMAGE` 设为工作区镜像，例如 `nod-eval-workspace:latest`。自动化测试使用合成策展器和操作。它们绝不调用实时模型或已连接账户。

## Mac 客户机保护

在运行 Docker 的 Mac 上运行此检查。它从准备好的运行时包创建一次性 Lima VM。它测试正常启动、堆叠的 AppArmor 信号、挂载限制，以及恢复旧配置文件后重启的 PostgreSQL 数据。它不使用你的 Nod 配置文件或已连接账户。该检查需要 3 GiB VM 内存。它在删除文件前停止 VM。如果 VM 无法停止，检查会保留其控制文件以便恢复。

```sh title="Terminal"
pnpm run desktop:prepare
NOD_TEST_GUEST_ASSETS="$PWD/.local/desktop-runtime-assets" node --test --test-name-pattern='guest repair' desktop/test/runtime-assets.test.mjs
```

当 `NOD_TEST_GUEST_ASSETS` 缺失或主机不是 macOS 时，常规桌面测试会跳过此检查。

## 编写能捕获真实回归的测试

仅当测试能捕获以下领域之一的真实回归时才添加。扩展该领域的现有文件，而不是新增文件。

| 领域 | 例如 |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 核心框架 | 每个所有者一个线程、保存的聊天和任务会话、每个会话一次一个轮次、停止、中断、重置和会话变基 |
| 沙箱隔离 | 主机上无内容、沙箱中无密钥、受限路径 |
| 安全 | 审批、不确定操作、Vault 和登录防护、引导任务卡片 |
| 所有者隔离 | 所有者作用域、本地访问、URL 防护、脱敏 |
| 集成契约 | 渠道投递、调度触发、下载、OAuth 完成 |

省略同义反复的测试、返回预设值的 mock，以及 UI 文案、措辞、CSS、常量或配置的测试。对于 `src/web` 中的改动，请在运行中的应用里检查。

## 保持测试数据为合成数据

- 使用虚构名称、如 `example.com` 的地址和假密钥。
- 使用一次性数据库 Schema。绝不要重置或写入你正常的本地数据库。
- 测试中绝不调用实时模型、已连接账户或真实收件人。
- 将密钥、真实账户和私有内容排除在 fixtures、日志和截图之外。

## RTK 工作区检查

工作区镜像包含 [RTK](https://github.com/rtk-ai/rtk)，它缩短模型看到的命令输出。此检查测量其节省量，并确认导出和文件搜索保持未过滤。它在关闭网络的一次性容器中运行 15 个合成用例。它不调用模型或已连接账户。

```sh title="Terminal"
docker build -f Dockerfile.workspace -t nod-eval-workspace:latest .
pnpm exec tsx scripts/eval-rtk.ts --smoke
```

`--smoke` 每个用例运行一次。省略它则运行三次。结果保存到 `.local/rtk-eval/candidate`。

要与未包含 RTK 构建的镜像比较，使用相同的用例版本和重复次数运行 `--phase baseline --baseline <commit> --image <baseline-image>`。然后运行 `node scripts/eval-rtk-report.mjs` 获取图表和摘要。

## CI 检查内容

CI 在 Pull Request、合并队列检查和推送到 `main` 时读取改动的文件。格式化、CI 选择测试和密钥扫描始终运行。格式化检查改动的文件。格式化设置或根依赖的改动检查所有文件。运行摘要列出选中的检查和集成测试文件数量。

必需的 **Checks, tests and build** 结果保持现有名称。一个 Linux 运行器安装一次依赖。它并行运行格式化、Oxlint、类型检查、桌面契约、评估契约和应用测试。命令失败则结果失败。检查选择失败或不完整也会使结果失败。无需更改分支保护。

运行器在应用测试前构建客户端。它使用运行器的 Google Chrome 和将数据保存在内存中的一次性 PostgreSQL 服务。仅当缺少 Google Chrome 时 CI 才使用 Chromium。每个测试文件有自己的进程。运行器处理器数量的一半决定同时运行的文件数，CI 上为八。独立的原生浏览器控制用例和界面用例也在其文件内并行运行，使用独立的配置文件、服务器和进程。记录的文件时间将最慢的文件排在前面。没有记录时间时，按文件大小排序。成功运行会缓存文件路径和时间。测试结果和私有内容不进入此缓存。

Pull Request 和合并队列检查运行选中的 Linux 检查和安全扫描。原生 Mac、Windows 安装程序和容器部署验收在其输入变更时于 `main` 上运行。每日和手动运行使用所有检查。桌面发布预演也在 Pull Request 和合并队列之外运行。其他选中的桌面契约保留在 PR 路径上。发布打包要求确切源修订的 CI 成功。发布工作流还会在发布前检查打包的应用。

在 Pull Request 上，Vitest 用 `--changed` 针对