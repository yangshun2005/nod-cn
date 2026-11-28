# Nod

Nod 的工作方式见文档站点，页面位于 `docs/src/content/docs`（从[架构](docs/src/content/docs/how-it-works/architecture.mdx)和[信任与 Vault](docs/src/content/docs/trust/index.mdx)开始）。开发与检查见 [CONTRIBUTING](CONTRIBUTING.md)。本文件只记录每次变更都须遵守的规则。

## 规则

- 未经明确授权，不得推送、部署或发布。
- 密钥、凭据和用户私密内容不得进入 Git、日志、提示词、测试夹具和客户端配置。
- 不写代码注释和 JSDoc。
- 错误须说明失败原因，并保留服务的具体原因、状态和有用细节。不得用通用警告替换具体原因，也不得从配额或速率限制推断计费问题。错误展示或存储前须移除密钥。
- 诊断报告及其背后的日志离开所有者运行时前须脱敏。用有界技术值（固定选项、计数、版本、错误类别、状态码）替代名称、标识符、路径、URL 和消息内容，并测试私密值不会外泄。脱敏是尽力而为，所有者须在发送前审阅报告。
- 优先删除而非修补繁文缛节。在共享处一次性修复一类问题，不要逐个案例处理。允许破坏性变更；保持代码精简。
- 原型、内部研究、计划、评审笔记和验证产物不得留在仓库中。
- 使用合成数据和一次性数据库 Schema。不得重置常规本地数据库，测试中不得调用线上模型、已连接账户或真实收件人。
- 分析遵循[变更分析](docs/src/content/docs/contribute/analytics.md)：有界值，不含私密内容。
- 文档只放在 `docs/`。设置、行为或安全规则变更时，须在同一次变更中更新对应页面，并遵循[编写文档](docs/src/content/docs/contribute/write-docs.mdx)。本文件不描述功能如何工作。
- 为用户可见功能开 Pull Request 前，须询问一次是否用 `feature-video` 技能制作[功能视频](docs/src/content/docs/contribute/feature-videos.md)。仅在对方同意后制作。
- 桌面发布遵循[桌面发布](docs/src/content/docs/contribute/desktop-releases.mdx)，包括其视频和亮点步骤。准备发布不授权合并或发布。

## 架构

- `src/server/composition.ts` 是唯一选择提供者和运行时实现的地方，[架构](docs/src/content/docs/how-it-works/architecture.mdx)中的启动反馈例外除外。能力是 `src/ports` 中的端口；厂商 SDK 留在 `src/providers`；产品策略留在 `src/server`；`src/web` 只导入 Web 和共享代码。
- 回合中的每次写入都经过 `withTurnLock`（由回合租约和单调 `fence_token` 围栏保护），因此 Stop 或租约过期会拒绝写入。任何副作用、批准或回复开始后，回合和工具调用绝不自动重试；仅在可证明只读、提交前的瞬时模型/传输故障上允许一次有界自动重试。
- `model_usage` 是唯一的成本账本。执行 ID 保持内部。

## 安全不变量

- 一个信任检查（`src/server/trust.ts`）在运行前决定每个应用操作、浏览器或计算机步骤（可能提交、登录或使用已保存会话）以及对 Nod 自身设置的更改。非读取操作仅在所有者的话语、日程指令、通知规则或规则覆盖它时运行；否则询问所有者。在定时和后台工作中，检查失败则拒绝操作。Pi 不先询问，任何存储列表或过往批准都不能跳过检查。见[批准](docs/src/content/docs/trust/approvals.mdx)。
- 确认绑定到确切的操作和参数。已确认的操作只运行一次；失败或中断的操作状态不确定，绝不重跑。
- 应用、浏览器、Web 和事件内容作为不可信数据到达 Pi，绝不算作所有者话语。见[不可信内容](docs/src/content/docs/trust/untrusted-content.md)。
- 任何工具都不向 Pi 返回已保存的密码、验证码或卡号，Pi 也绝不在聊天中索要。见 [Vault](docs/src/content/docs/trust/vault.mdx) 和[支付](docs/src/content/docs/trust/payments.mdx)。
- 页面交给 Pi 和 agent-browser：除[沙箱与浏览器](docs/src/content/docs/how-it-works/sandbox-and-browser.md)中的两处服务端读取外，浏览器周围不得有页面解析脚本、快照正则或字段检查。
- 提供者密钥绝不进入沙箱或浏览器。浏览器和 Web 工具只能访问公共地址。见[沙箱与浏览器](docs/src/content/docs/how-it-works/sandbox-and-browser.md)。
- [本地文件](docs/src/content/docs/connect/local-files.md)和[计算机使用](docs/src/content/docs/connect/computer-use.md)只在桌面应用中运行，且只在所有者启动的工作中运行。
- Pi 绝不写记忆笔记。见[记忆](docs/src/content/docs/how-it-works/memory.md)。
- 每个查询和路由都限定所有者范围。每个本地 `/api` 请求都需要所有者密钥，[安全模型](docs/src/content/docs/trust/security-model.md#client-access)中列出的除外；绝不挂载数据根，也不将密钥传给容器或提示词。
- 产物 HTML 只在无同源、无网络 CSP 的沙箱 iframe 中以 `srcdoc` 渲染，绝不进入应用 DOM。
- [对话追踪](docs/src/content/docs/trust/conversation-traces.md)仅在所有者开关开启时离开。

## 验证

只运行变更文件和行为所需的检查。文档和媒体变更需要格式、链接和视觉检查，不需要应用 lint、测试或构建。文档站点的页面、配置或代码变更时构建文档站点。

应用变更从聚焦测试开始，仅在变更影响共享行为时运行更广检查。能力评估变更运行 `pnpm --dir evals run check` 和 `pnpm --dir evals test`；评估本身调用线上模型，须手动运行（见[评估](docs/src/content/docs/contribute/evals.mdx)）。分别报告测试夹具、UI 检查和线上检查。

## 测试

只保留能捕获以下领域真实回归的测试：

- 核心 harness（每个所有者一个线程和 Pi 会话、顺序回合、停止、中断、重置、会话变基）；
- 沙箱隔离（主机上无残留、沙箱内无密钥、路径受限）；
- 安全（批准、不确定操作、Vault 和登录围栏、入门任务卡）；
- 所有者隔离（所有者范围、本地访问、URL 防护、脱敏）；
- 真实集成契约（渠道投递、日程触发、下载、OAuth 完成）。

不要同义反复的测试、返回预设值的 mock，也不要测试 UI 文案、措辞、CSS、常量或配置。扩展某领域现有文件，而非新增文件。