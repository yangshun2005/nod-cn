# n8n 工作流

本文件夹维护 Nod 在内部 n8n 实例上的五个工作流。每个脚本生成或内嵌确切的工作流源码，且各自配有合成契约测试。

| 工作流                 | 源码                             | 作用                                                                                     |
| ---------------------- | -------------------------------- | ---------------------------------------------------------------------------------------- |
| Nod Desktop Releases   | `desktop-releases.mjs`           | 提供已发布的桌面发布版本、运行时包和更新源，且不暴露 GitHub token                        |
| Nod Install            | `install-workflow.mjs`           | 为 Mac Terminal 提供 `install.sh`，为 Windows PowerShell 提供 `install.ps1`              |
| Nod Feedback           | `feedback.mjs`                   | 将应用内反馈转为 Linear Issue，并附上对应报告                                            |
| Nod Traces             | `traces.mjs`                     | 将用户选择加入且已清洗的对话轨迹转发到欧盟区的 `nod` LangSmith 项目                      |
| Nod onboarding updates | `onboarding-updates.workflow.ts` | 在 Customer.io Labs 记录未验证的邮箱注册和固定的 About you 选项；不发送任何邮件          |

```sh
node --test deployment/n8n/*.test.mjs
```

- 发布代理只提供本仓库中已发布的 `nod-v*` 发布版本，按发布版本和资产 ID 固定每个资产，且从不通过 n8n 流式传输归档文件。
- 轨迹代理拒绝缺少 n8n 凭据 `nod traces webhook` 中 `x-nod-traces-token` 请求头的请求，对其余请求返回 202，校验每条轨迹，每自然分钟总共转发约 600 条（尽力而为的成本上限：跨分钟边界的突发或并发运行可能多通过几条），按项目 ID 将每条轨迹固定到该项目，作为一次 `llm` 运行，且不保留执行数据。官方桌面构建从 `NOD_TRACES_TOKEN` 发布密钥获取 token；任何人解包应用都能读到它，因此它只能挡住扫描器，挡不住有决心的发送者。其 LangSmith 服务密钥只存在于 n8n 凭据 `nod LangSmith traces` 中，绝不在 Nod 中。
- onboarding updates 工作流暴露一个公开的 n8n webhook，只接受带版本号的邮件提交（须含同意复选框声明和固定的 About you 选项），并在 n8n 解析后拒绝超过 2 KB 的请求体。任何人都能调用该 webhook，因此该声明无法验证对地址的控制权。工作流在服务端打上接收时间戳，并在 Customer.io Labs 中按规范化邮箱识别人，其中邮箱已启用为标识符。Customer.io 会更新已有档案，若地址是新的则创建档案。请在 Labs 中保持邮箱识别启用；否则该地址可能变成单独的 ID。该工作流使用与 Nod Waitlist 相同的 Track API 凭据，保留退订状态，且不发送任何消息。发布前请应用 `onboarding-updates.settings.json` 中的保留设置。在双重选择加入确认流程就绪前，不要发送更新邮件。
- 反馈请求在 `src/ports/feedback.ts` 中带版本号。工作流在接触 Linear 前校验每个哈希，相同 ID 的重复提交不会创建第二个 Issue。执行数据保留保持关闭。它通过 n8n 凭据 `Nod Feedback Linear app`（Linear OAuth2 API，Actor: Application）以 **Nod Feedback** Linear 应用身份访问 Linear，因此 Issue 不会以个人名义创建。
- 较旧的私有构建使用发布代理。请先发布它，再发布依赖它的安装程序；替换前请导出当前工作流版本，以便回滚。
- 公开构建和安装程序直接获取 GitHub Releases。发布版本前，请确认其安装程序、运行时包和更新资产均可解析。n8n 代理仍可供较旧的私有构建使用。

面向用户的行为记录在 [Install the desktop app](../../docs/src/content/docs/get-started/install-desktop.mdx) 和 [Your data and privacy](../../docs/src/content/docs/trust/privacy.md) 中。