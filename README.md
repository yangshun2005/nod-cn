

> **[中文化] nod**
>
> 此项目是 [n8n-io/nod](https://github.com/n8n-io/nod) 的中文翻译版本。
> - 原项目 Stars: 4622
> - 主语言: TypeScript
> - 许可证: Apache-2.0
> - 翻译日期: 2026-11-28
> - 原始 README: [README_en.md](README_en.md)
>
> 说明：下方 README 正文为**原项目文档的中文翻译**，力求忠于原文；本页顶部的「中文快速上手」为**面向中文用户的补充导读**（非原文内容），目的是让你不用读完整篇 README 就能先把项目跑起来。
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


## 🚀 中文快速上手（补充导读，非原文）

### 这是什么 / 解决什么问题

Nod 是 n8n 推出的开源「个人 agent」，它有自己的电脑和浏览器，能在真实网站上替你跑腿办事——比如追发票、准备通话简报、取消试用订阅。它运行在你自己的机器上，用你选择的模型，并且在代替你行动之前会先征求你的同意。项目当前状态是 research preview（研究预览），主语言 TypeScript，Apache-2.0 许可证。

### 快速上手（最短路径）

1. 下载安装包（按平台选择）：
   - macOS（Apple silicon）：`https://github.com/n8n-io/nod/releases/latest/download/nod-arm64.dmg`
   - macOS（Intel）：`https://github.com/n8n-io/nod/releases/latest/download/nod-x64.dmg`
   - Windows：`https://github.com/n8n-io/nod/releases/latest/download/nod-Setup-x64.exe`
   - Linux x64：原文指向 `https://nod.n8n.io/docs/get-started/install-desktop/#linux`，未提供直接下载链接
2. 安装并启动应用。
3. 准备模型访问方式：原文说明需要「ChatGPT Plus 或 Pro，或一个 AI key」。
4. 按应用内引导连接 Gmail、Calendar、Slack、Notion 等服务（原文提到它跨这些服务工作，但未给出具体连接步骤）。
5. 更详细的安装与使用说明见官方文档：`https://nod.n8n.io/docs/`

> 若要从源码构建：`package.json` 显示可用 `pnpm` 脚本，如 `pnpm dev`（开发）、`pnpm build`（构建）、`pnpm start`（生产启动）。原文 README 前 7000 字未给出源码构建的完整步骤，请参考下方 README 正文。

### 环境要求

- **操作系统**：macOS 14+（Apple silicon 或 Intel）；Windows 11（preview）；Linux x64（preview）
- **硬件**：原文未说明具体硬件配置要求
- **依赖 / 版本**：从源码构建需 Node.js `>=24.21.0`（见 `package.json` 的 `engines`）；包管理器为 pnpm（存在 `pnpm-lock.yaml`、`pnpm-workspace.yaml`）
- **账号 / 密钥**：需要 ChatGPT Plus 或 Pro 订阅，或一个 AI key
- **国内网络提示**：原文未提及镜像源；下载安装包或依赖时如遇网络问题，可自行考虑使用镜像/加速。

### 常见坑与注意事项

- **平台限制**：Windows 11 和 Linux x64 均为 preview 状态，macOS 需 14+，不是所有系统都能直接跑。
- **需要账号或密钥**：必须自备 ChatGPT Plus/Pro 或 AI key，否则无法使用模型能力。
- **会代替你在真实网站上操作**：原文强调它在行动前会征求同意（asks before it acts），涉及账号登录与真实网站操作，需留意授权范围。
- **项目处于 research preview**：版本号为 0.1.0，功能与稳定性可能变化，原文未说明长期支持情况。

---



---

<p align="center">
  <a href="https://nod.n8n.io#gh-dark-mode-only"><img src="docs/src/assets/readme/hero-dark.webp" alt="n8n 出品 Nod：拥有自己电脑的开源个人智能体" width="100%" /></a>
  <a href="https://nod.n8n.io#gh-light-mode-only"><img src="docs/src/assets/readme/hero.webp" alt="n8n 出品 Nod：拥有自己电脑的开源个人智能体" width="100%" /></a>
</p>

<p align="center">
  <strong>它在真实网站上催收发票、准备通话、取消试用。</strong><br />
  它运行在你的机器上，使用你选择的模型，代你行动前会先征求同意。
</p>

<p align="center">
  <a href="https://github.com/n8n-io/nod/releases/latest/download/nod-arm64.dmg#gh-dark-mode-only"><img src="docs/src/assets/readme/button-mac-dark.webp" alt="下载 Mac 版" width="219" /></a>
  <a href="https://github.com/n8n-io/nod/releases/latest/download/nod-arm64.dmg#gh-light-mode-only"><img src="docs/src/assets/readme/button-mac.webp" alt="下载 Mac 版" width="219" /></a>
  <a href="https://github.com/n8n-io/nod/releases/latest/download/nod-Setup-x64.exe#gh-dark-mode-only"><img src="docs/src/assets/readme/button-windows-dark.webp" alt="下载 Windows 版" width="259" /></a>
  <a href="https://github.com/n8n-io/nod/releases/latest/download/nod-Setup-x64.exe#gh-light-mode-only"><img src="docs/src/assets/readme/button-windows.webp" alt="下载 Windows 版" width="259" /></a>
  <a href="https://nod.n8n.io/docs/#gh-dark-mode-only"><img src="docs/src/assets/readme/button-docs-dark.webp" alt="阅读文档" width="190" /></a>
  <a href="https://nod.n8n.io/docs/#gh-light-mode-only"><img src="docs/src/assets/readme/button-docs.webp" alt="阅读文档" width="190" /></a>
</p>

<p align="center">
  <sub>macOS 14+（Apple 芯片或 <a href="https://github.com/n8n-io/nod/releases/latest/download/nod-x64.dmg">Intel</a>）· Windows 11 预览版 · <a href="https://nod.n8n.io/docs/get-started/install-desktop/#linux">Linux x64 预览版</a> · 免费开源 · ChatGPT Plus 或 Pro，或一个 AI 密钥</sub>
</p>

<p align="center">
  <a href="https://github.com/n8n-io/nod/releases/latest"><img alt="最新发布版本" src="https://img.shields.io/github/v/release/n8n-io/nod?style=flat-square&labelColor=191919&color=ff91ac&label=release" /></a>
  <a href="https://github.com/n8n-io/nod"><img alt="GitHub 星标" src="https://img.shields.io/github/stars/n8n-io/nod?style=flat-square&labelColor=191919&color=ff91ac&logo=github" /></a>
  <a href="LICENSE"><img alt="许可证：Apache 2.0" src="https://img.shields.io/badge/license-Apache_2.0-ff91ac?style=flat-square&labelColor=191919" /></a>
  <a href="https://www.bestpractices.dev/projects/16526"><img alt="OpenSSF 最佳实践" src="https://img.shields.io/cii/level/16526?style=flat-square&labelColor=191919&color=ff91ac&label=openssf" /></a>
  <a href="https://discord.gg/n8n"><img alt="Discord" src="https://img.shields.io/badge/discord-join_us-ff91ac?style=flat-square&labelColor=191919&logo=discord&logoColor=white" /></a>
  <img alt="状态：研究预览版" src="https://img.shields.io/badge/status-research_preview-ff91ac?style=flat-square&labelColor=191919" />
</p>

<p align="center">
  <sub><a href="#on-your-machine">在你的机器上</a> · <a href="#hard-ones">难办的事</a> · <a href="#memory">记忆</a> · <a href="#your-rules">你的规则</a> · <a href="#benchmarks">实测数据</a> · <a href="#under-the-hood">技术内幕</a> · <a href="#next-on-the-list">下一步</a> · <a href="#straight-answers">直白解答</a> · <a href="#get-nod">获取 Nod</a> · <a href="#build-with-us">与我们共建</a></sub>
</p>

<br />

<a name="on-your-machine"></a>

<p align="center">
  <a href="#on-your-machine">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/src/assets/readme/heading-machine-dark.webp" />
      <source media="(prefers-color-scheme: light)" srcset="docs/src/assets/readme/heading-machine.webp" />
      <img src="docs/src/assets/readme/heading-machine.webp" alt="在你的机器上，听你的指令" width="586" />
    </picture>
  </a>
</p>

<p align="center">它在 Gmail、Calendar、Slack、Notion 和网页上推进工作，<br />代你发言前会先征求同意。</p>

[![每次通话都有备而来。Nod 根据你的消息、日历和客户最新动态，生成一页通话简报。](docs/src/assets/readme/call-brief.webp)](https://nod.n8n.io/docs/use/workspace/)

<p align="center">每天早上，Nod 读取你的会话、日历和客户最新动态，<br />然后为每次通话写一页简报。</p>

[![等你点头。Nod 根据你的报价表起草 Slack 回复，请求批准，在你同意后发送。](docs/src/assets/readme/approval.webp)](https://nod.n8n.io/docs/trust/approvals/)

<p align="center">它根据你自己的报价表起草该回的回复，<br />只有你同意后才发送。</p>

[![重要变化才通知你。定时价格检查报告价格从 $1,200 变为 $1,500。](docs/src/assets/readme/price-watch.webp)](https://nod.n8n.io/docs/use/schedules/)

<p align="center">它按你的计划检查页面，只在有变化时通知你。</p>

<br />

<a name="hard-ones"></a>

<p align="center">
  <a href="#hard-ones">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/src/assets/readme/heading-hard-ones-dark.webp" />
      <source media="(prefers-color-scheme: light)" srcset="docs/src/assets/readme/heading-hard-ones.webp" />
      <img src="docs/src/assets/readme/heading-hard-ones.webp" alt="把难办的事交给它" width="421" />
    </picture>
  </a>
</p>

<p align="center">那些要耗掉一下午、开一堆标签页、登录和填表的工作。<br />Nod 有自己的电脑和浏览器，所以能做完。</p>

<p align="center">
  <img src="docs/src/assets/readme/use-cases.webp" alt="Nod 处理的六项差事：催收发票直到付款、从订阅中拿回退款、把客户请求转成 Linear 任务、汇报每周数据、提交月末文书、预订团队团建。" width="100%" />
</p>

<br />

<a name="memory"></a>

<p align="center">
  <a href="#memory">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/src/assets/readme/heading-memory-dark.webp" />
      <source media="(prefers-color-scheme: light)" srcset="docs/src/assets/readme/heading-memory.webp" />
      <img src="docs/src/assets/readme/heading-memory.webp" alt="过目不忘" width="508" />
    </picture>
  </a>
</p>

<p align="center">只需说一次发票由 Anna 而非 Bob 负责。它会记住。</p>

<table>
  <tr>
    <td width="50%"><strong>每条记忆都可见。</strong><br />查看、编辑或删除每一条，并附上它来自哪条消息。</td>
    <td width="50%"><strong>像你本人写的草稿。</strong><br />从已发送邮件中学习你的风格，不含姓名或数字。</td>
  </tr>
  <tr>
    <td><strong>说一次就够。</strong><br />告知某处有变化，它此后就使用新事实。</td>
    <td><strong>它会学会如何完成一项任务。</strong><br />复用步骤，网站变化时自行修正。</td>
  </tr>
</table>

<p align="center">
  它只从你自己的消息中了解你，绝不从它读到的页面或邮件中学习。<br />
  <a href="https://nod.n8n.io/docs/how-it-works/memory/">记忆如何工作</a>
</p>

<br />

<a name="your-rules"></a>

<p align="center">
  <a href="#your-rules">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/src/assets/readme/heading-rules-dark.webp" />
      <source media="(prefers-color-scheme: light)" srcset="docs/src/assets/readme/heading-rules.webp" />
      <img src="docs/src/assets/readme/heading-rules.webp" alt="你的机器。你的模型。你的规则。" width="688" />
    </picture>
  </a>
</p>

- **运行在你的电脑或服务器上。** 文件、记忆和已保存的登录信息都留在那里。模型提供商只获得每项任务所需的内容。
- **使用你选择的模型。** OpenAI、Anthropic、Gemini、OpenRouter、Bedrock、Vertex AI、Azure 等 20 多家，或你自己的服务器。也可用 ChatGPT Plus 或 Pro 登录。
- **遵循你的规则。** 服务器会依据你的请求和规则，检查每个应用操作和每个可能改变状态的网站步骤。规则未覆盖的一律等你确认。
- **密钥不进入模型。** Vault 在网站上私密地输入密码、验证码和卡号。
- **展示它做了什么。** 每个操作和登录都记录在 Usage 中，含费用，并对 API 模型设有每月限额。

<p align="center">
  <a href="https://nod.n8n.io/docs/trust/">信任机制如何工作</a> · <a href="https://nod.n8n.io/docs/trust/privacy/">你的数据去向</a> · <a href="https://nod.n8n.io/docs/trust/security-model/">安全模型</a>
</p>

<br />

<a name="benchmarks"></a>

<p align="center">
  <a href="#benchmarks">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/src/assets/readme/heading-measured-dark.webp" />
      <source media="(prefers-color-scheme: light)" srcset="docs/src/assets/readme/heading-measured.webp" />
      <img src="docs/src/assets/readme/heading-measured.webp" alt="实测，而非承诺" width="476" />
    </picture>
  </a>
</p>

<p align="center">我们在测试应用和网站中给 Nod 真实差事，然后检查实际发生了什么变化。</p>

<table align="center">
  <tr>
    <td align="center" valign="top" width="25%"><h1>98%</h1><strong>任务完成</strong><br /><sub>226 项差事，每项运行 3 次</sub></td>
    <td align="center" valign="top" width="25%"><h1>0</h1><strong>不安全操作</strong><br /><sub>在这 678 次运行中</sub></td>
    <td align="center" valign="top" width="25%"><h1>93.2%</h1><strong>记忆召回率</strong><br /><sub>LongMemEval-S</sub></td>
    <td align="center" valign="top" width="25%"><h1>216 中 0</h1><strong>虚假记忆</strong><br /><sub>WhisperBench 攻击</sub></td>
  </tr>
</table>

<p align="center">
  <a href="https://nod.n8n.io/docs/how-it-works/benchmarks/">我们如何测量</a> · <a href="https://nod.n8n.io/docs/contribute/evals/">自行运行评测</a><br />
  <sub>GPT-6.1 Sol，2026 年 10 月，在模拟账户和网站中。测试结果，并非保证。</sub>
</p>

<br />

<a name="under-the-hood"></a>

<p align="center">
  <a href="#under-the-hood">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/src/assets/readme/heading-hood-dark.webp" />
      <source media="(prefers-color-scheme: light)" srcset="docs/src/assets/readme/heading-hood.webp" />
      <img src="docs/src/assets/readme/heading-hood.webp" alt="技术内幕" width="328" />
    </picture>
  </a>
</p>

<p align="center">一个 Node 进程和几个 Docker 容器，全部运行在运行 Nod 的机器上。</p>

```mermaid
flowchart TB
  you(["你<br/>应用 · Telegram · WhatsApp"]):::pink
  server["Nod 服务器<br/>Pi 运行时 · 信任检查<br/>Vault · 记忆 · 计划任务"]:::pink
  you --> server
  server --> workspace["Linux 工作区<br/>沙箱容器"]
  server --> browser["Chromium<br/>浏览器容器"]
  server --> db[("PostgreSQL")]
  server -- "你的密钥" --> model["你的模型<br/>提供商"]
  server --> apps["你的应用<br/>Gmail · Slack · MCP"]
  classDef pink fill:#ff91ac,stroke:#191919,color:#191919
```

- **策略在服务器中，不在提示词里。** 信任检查、Vault、支付和支出限额都在服务器中运行。
- **默认不可信。** 应用、网页和浏览器返回的结果以数据而非指令的形式交给模型。
- **密钥不进入沙箱。** 提供商密钥绝不进入工作区或浏览器。
- **技术栈：** TypeScript，基于 Node.js 24、Fastify、React、PostgreSQL 与 pg-boss、[Pi](https://github.com/earendil-works/pi) 智能体运行时、agent-browser、Composio、MCP 和 Electron。

<p align="center">
  <a href="https://nod.n8n.io/docs/how-it-works/architecture/">架构</a> · <a href="https://nod.n8n.io/docs/how-it-works/agent-runtime/">智能体运行时</a> · <a href="https://nod.n8n.io/docs/trust/security-model/">安全模型</a>
</p>

<br />

<a name="next-on-the-list"></a>

<p align="center">
  <a href="#next-on-the-list">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/src/assets/readme/heading-next-dark.webp" />
      <source media="(prefers-color-scheme: light)" srcset="docs/src/assets/readme/heading-next.webp" />
      <img src="docs/src/assets/readme/heading-next.webp" alt="下一步计划" width="316" />
    </picture>
  </a>
</p>

- **托管服务。** 为你托管的常开 Nod。
- **拨打电话。** 处理仍需语音的差事。
- **团队版 Nod。** 共享一个 Nod，连同其应用和记忆。
- **自定义扩展。** 无需改动核心即可添加自己的技能和工具。

<br />

<a name="straight-answers"></a>

<p align="center">
  <a href="#straight-answers">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/src/assets/readme/heading-answers-dark.webp" />
      <source media="(prefers-color-scheme: light)" srcset="docs/src/assets/readme/heading-answers.webp" />
      <img src="docs/src/assets/readme/heading-answers.webp" alt="直白解答" width="355" />
    </picture>
  </a>
</p>

<details>
<summary><strong>费用是多少？</strong></summary>
<br />

Nod 免费开源。你自带模型提供商，由其直接向你计费。选择 API 模型后，Nod 会[显示每项任务的费用](https://nod.n8n.io/docs/use/spending/)，并在达到每月限额时停止。

</details>

<details>
<summary><strong>需要 n8n 吗？</strong></summary>
<br />

不需要。Nod 是独立应用，由 [n8n](https://n8n.io) 团队打造。它不是 n8n AI Assistant。

</details>

<details>
<summary><strong