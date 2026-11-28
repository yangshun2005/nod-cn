---
title: 对话追踪
description: 开启对话追踪后，Nod 会向 Nod 团队发送什么、发送前会移除什么，以及追踪如何假名化。
sidebar:
  order: 12
---

对话追踪让 n8n 的 Nod 团队看到 Nod 如何处理真实请求，以便发现并修复问题。追踪默认关闭，需手动开启。发送追踪前，Nod 会遮蔽它已知的至少八个字符的密钥值、已知密钥格式以及它能识别的个人详细信息。较短的密钥值和其他私密内容可能保留。

Nod 还会遮蔽文本赋值、对象字段和名称/值数组中可识别密钥字段名下的值。例如 `GITHUB_TOKEN`、`db_password` 和 `authToken`。`pwd`、`otp` 等短名称需要完整名称或词边界，如 `db_pwd` 和 `authOTP`。"Enter your password" 这样的句子不会将数组标记为密钥字段。这些检查使用遮蔽任何值之前的原始名称。

本页介绍 n8n 的追踪服务，官方桌面版使用该服务。服务器运营者可配置其他接收方；该接收方控制访问和保留。

![设置 → 隐私与数据，已开启共享使用数据和共享对话追踪，标题旁有 Nod 如何使用你的数据。](../../../assets/screens/conversation-traces-setting.png)

## 开启或关闭追踪

1. 打开 **设置 → 隐私与数据**。
2. 开启 **共享对话追踪**。

点击标题旁的 **Nod 如何使用你的数据** 可查看两个开关的简短说明。

关闭开关会立即停止发送。已在途的追踪仍可能到达。已发送的追踪在到达 14 天后过期删除。

该开关独立于 **共享使用数据**，可单独开启任一开关。它仅出现在官方本地桌面助手中。源码安装或自托管服务器需要 `NOD_TRACES_TOKEN` 和非空接收方 URL。`NOD_TRACES_URL` 默认为 n8n 的服务（见[配置](/deploy/configuration/#analytics-and-feedback)）。已连接的桌面客户端使用服务器的追踪配置。

## 追踪包含什么

开关开启期间，Nod 对模型的每次请求都会成为一条追踪，包括聊天、任务、助手和后台检查。

每条追踪在脱敏后可包含：

- 模型看到的消息和工具结果，包括 Nod 从[本地文件](/connect/local-files/)读取的文本。
- Nod 的指令，不含你保存的记忆、学到的技能和格式。
- 模型可用的工具名称。
- 模型的回复、名称、token 计数和成本。
- 请求来自聊天、任务、助手还是后台检查。

Nod 排除：

- 追踪元数据中的原始 Nod 会话 ID。
- 图像，替换为 `[image]`。
- 可能授予账户访问权限的邮件检查。
- 对决策服务的请求。
- 对写入你的记忆、写作风格或学到技能的模型的单独请求。
- 在消息中查找日程想法的请求。
- 对小型模型的请求，该模型在聊天状态栏中写入关于你请求的短句。
- 注意和审查任务。
- Codemode 脚本和结果。
- 使用事件，它们有独立开关。

当有有效的发布版本或源码修订时，每条追踪在 `app_version` 元数据中包含 Nod 版本。

### ID、错误和成本

`user_id`、稳定 `thread_id` 和扩展错误类的首个桌面版本：**v0.9.1**。旧数据和回退 ID 见[发布覆盖范围](/deploy/analytics/#event-properties)。

当 Nod 无法加载分析 ID 时，追踪可能缺少 `user_id`。Nod 仍会发送该追踪。仅在此字段存在时统计分析 ID。旧版本也可能省略它。

| 元数据                    | 含义                                                                                                                         |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `user_id`                 | 分析 ID（`local:<UUID>`）。等同于 PostHog 的 `distinct_id`。标识运行时配置文件，而非已验证的个人。                           |
| `thread_id`               | 对于已保存会话，为密钥哈希，私钥加载后保持稳定。无保存会话的工作为每个作业分配新的辅助 ID。                                   |
| `turn_id`                 | Nod 一个工作单元的假名 ID：用户请求、日程触发、观察者批次或延续。不是用户消息计数。                                           |
| `run_id`、`parent_run_id` | 假名代理执行 ID（如可用）。将助手调用连接到其父级。                                                                           |
| `error_type`              | 请求失败时的固定错误类。见下方值。                                                                                           |
| `cost_usd`                | Nod 对此模型调用的已知成本估算，以美元数字表示。已知零保持为零。未知成本则缺失。                                             |

一个轮次内的 Curator 请求共享其对话和轮次 ID。轮次外的 Curator 请求使用 `turn_id` 作为辅助工作。重试保留该 ID。因隐私排除的请求保持排除。

使用共享开启期间，轮次内的服务器事件携带相同的 `thread_id` 和 `turn_id`。按分析 ID（`user_id`）匹配 PostHog 的 `distinct_id`，加上相同的 `thread_id` 和 `turn_id` 进行连接。这些键标识轮次的来源和任务类型。任务分类可能在轮次结束后到达。PostHog 的 `run_id` 是独立分析 ID；不等于追踪的代理 `run_id`。

错误详情经过与消息相同的移除步骤。固定错误类为：

| `error_type`           | 含义                                                                     |
| ---------------------- | ------------------------------------------------------------------------ |
| `auth`                 | HTTP 401、无效 API 密钥或过期认证令牌。                                  |
| `billing`              | HTTP 402 或明确的提供商计费原因，如要求正余额。                          |
| `provider_unavailable` | HTTP 503、模型需求过高或提供商过载。                                     |
| `quota`                | 免费层、每日或订阅使用限制，包括 ChatGPT 计划限制。                      |
| `rate_limit`           | 短期请求或 token 限制。                                                  |
| `model_config`         | 本地设置失败，如缺少成本估算。                                           |
| `connection`           | 连接失败、超时或流终止。                                                 |
| `aborted`              | 模型运行时报告请求中止。                                                 |
| `unknown`              | 可用原因不匹配其他类。                                                   |

在失败率报告中，将 `aborted` 与提供商故障分开。此类跟随运行时的停止原因。它可能包含本地截止时间取消，因此不能证明你选择了停止。

成本也保留在 token 使用数据中。计划请求使用其 API 价格估算。未知价格不是免费使用；报告必须保持其覆盖范围分开。模型调用成本必须只求和一次，不要将助手成本再次加到父级总计中。

如可用，追踪还记录观察到的请求阶段。已准备的载荷不能证明请求到达了提供商。此字段不含传输头或请求内容。

`request_kind` 字段区分单 token 缓存预热请求（`cache_warm`）和常规请求（`regular`）。常规请求包括后台检查。两种都不能证明所有者收到了有用结果。缺少该字段的旧追踪类型未知。

n8n 的服务在收到追踪时看到发送机器的 IP 地址。对于自托管助手，即服务器地址。它不会将地址添加到追踪中。

## Nod 首先移除什么

每条追踪在发送前都会在运行助手的机器上经过这些层。

| 层                 | 移除什么                                                                     | 如何判断                                             |
| ------------------ | ---------------------------------------------------------------------------- | ---------------------------------------------------- |
| 已知密钥           | 你保存的密钥、模型和应用密钥、Nod 自己的令牌，以及形似密钥、令牌或密码的文本 | 至少八个字符的已知值，加上已知密钥格式               |
| 密钥字段           | 工具参数和应用数据中 `password`、`token` 或 `api_key` 等字段的值             | 字段名                                               |
| 你的姓名           | 你连接的每个应用账户（如 Gmail 或 Slack）上的姓名，全部或部分                | 精确匹配                                             |
| 你的主文件夹       | 用户文件夹路径（常含你的姓名）变为 `~`                                       | 精确匹配                                             |
| Nod 的 ID          | 消息和工具结果中的任务、消息、连接和文件 ID                                  | ID 格式；每个获得每日变化的密钥哈希                  |
| 电子邮件地址       | 每个地址及旁边写的姓名，如 `Jane Doe <jane@example.com>`                     | 地址格式                                             |
| 电话号码           | 在国家编号计划中有效的号码，本地格式使用你的地区                             | Google libphonenumber 规则                           |
| 支付卡             | Visa、Mastercard、American Express 及其他发卡机构的卡号                     | 发卡机构前缀和 Luhn 校验和                           |
| 银行账户           | IBAN                                                                         | 国家长度和 IBAN 校验和                               |
| 加密钱包           | Bitcoin 和 Ethereum 地址                                                     | Bitcoin 地址校验和，或 Ethereum 地址格式             |
| 身份证号           | 美国社会安全号、西班牙 DNI 和 NIE、英国国民保险号、巴西 CPF 和印度 Aadhaar  | 各格式的校验位或规则                                 |
| 网络地址           | IPv4、IPv6 和 MAC 地址                                                       | 地址验证                                             |
| 应用数据中的个人字段 | `first_name`、`displayName`、`birthday`、`address` 或 `phone` 等字段的值   | 字段名，无论值类型                                   |

以下是一位西班牙所有者 Marta 的合成请求在清洗前后的示例：

```text title="模型看到的内容"
Tell Jordi Serra <jordi.serra@example.com> I paid invoice 2026-114 with card 4111 1111 1111 1111.
He can call me on 612 345 678 or at the office, 203.0.113.42. Thanks, Marta
```

```text title="追踪包含的内容"
[name] <[email]> I paid invoice 2026-114 with card [card].
He can call me on [phone] or at the office, [ip]. Thanks, [owner]
```

发票号保留，因为它不匹配这些脱敏规则。

:::caution[移除是自动的]
Nod 移除它能识别的内容。追踪仍可能以其他形式包含私密内容，如短小或未识别的密钥、账户或设备 ID、他人姓名、送货地址或 Slack 等应用中他人的消息。仅在你对此感到放心时才开启追踪。
:::

## 追踪如何假名化

- **稳定分析 ID。** 每条追踪携带与使用分析相同的分析 ID，即使使用共享关闭。它不会跨对话、天数或重启轮换。它链接同一运行时配置文件的追踪。此 ID 可将追踪链接到早期使用数据、关于你选择以及为更新提交的电子邮件。追踪开关控制发送追踪。使用开关控制发送使用事件。两个开关都不删除已存储数据。
- **会话元数据。** Nod 从追踪元数据中移除原始会话 ID，并用密钥哈希替换其轮次和运行 ID。对话文本或应用结果中的账户或设备 ID 可能保留。
- **稳定对话 ID。** 对话是一个已保存的聊天、任务或后台会话。其 `thread_id` 是私有会话 ID 的密钥哈希。私钥加载后，它在空闲间隔、天数和重启间保持不变。它随时间链接该已保存会话的追踪。新会话（如重置聊天或单独的日程触发）获得不同 ID。无保存会话的工作为每个作业分配新的辅助 ID。密钥保存在运行时配置文件的私有 `trace-key` 文件中。删除或替换该密钥会改变对话 ID。早期版本使用的 ID 在空闲 30 分钟或重启后改变；这些早期 ID 无法与新 ID 连接。
- **其他执行 ID。** 轮次和代理运行 ID，以及消息和工具结果内的 ID，保留其现有密钥哈希。这些哈希每日和重启时变化。一个活动轮次保持其追踪 ID 直到结束。重复哈希可链接同一运行时和 UTC 日内的记录。其他内容也可连接追踪，如网站地址或账户句柄。
- **无所有者上下文。** Nod 将你保存的记忆、学到的技能和格式偏好替换为 `[owner context omitted]`，包括它用工具读取的记忆笔记和学到的技能。为请求选择的记忆替换为 `[memory omitted]`。这些读取仅保留其操作（如 `memory_read`），不保留笔记路径、搜索词或技能名。读取你保存记忆的注意和审查任务完全不被追踪，codemode 步骤既不保留脚本也不保留结果，因为脚本可读取记忆或连接的账户。
- **无图像。** 图像替换为 `[image]`。

这些步骤减少私密内容。追踪是假名化的，不是匿名的。共享的分析 ID 和对话中的细节可识别你。

## 追踪去向

```mermaid
flowchart LR
  Nod[Nod on your computer or server<br/>scrubs each trace]:::accent -- "HTTPS, with Nod's token" --> broker["Nod Traces service (n8n)<br/>checks and forwards"]
  broker -- write-only key --> langsmith[LangSmith, EU<br/>deleted after 14 days]
```

1. Nod 将每条清洗后的追踪发送到 n8n 的 **Nod Traces** 服务。官方 Nod 构建中，该服务拒绝无令牌的请求。它检查追踪的形状和大小，归档到 Nod 的追踪项目，不保留请求副本。它从所有发送方合计每分钟转发约 600 条追踪，这是限制滥用成本的最佳努力上限。
2. 服务使用可写不可读的追踪密钥将追踪写入 n8n 在欧盟的 LangSmith 工作区。Nod 本身从不持有 LangSmith 密钥。
3. LangSmith 在每条追踪到达 14 天后删除。在此之前，n8n 中有该工作区访问权限的人员可读取追踪。

n8n 使用追踪发现并修复 Nod 中的问题。不用于训练 AI 模型。

:::note[令牌对你不是秘密]
任何解包桌面应用的人都能读取它发送的令牌。令牌阻止扫描器和杂散请求。真正的保护是发送前的清洗、服务中的检查和只写密钥。
:::

## 面向运营者

如果私有对话密钥无法加载，Nod 记录 `trace_conversation_key_unavailable` 并用临时运行时密钥继续发送追踪。这些对话 ID 在空闲间隔后存活但重启时改变。此故障不会停止 Nod。密钥本身从不进入追踪。

接收方最多接受 20 个输入元数据键。契约检查通过接收方发送完整生产者载荷，接受 20 个键，拒绝 21 个。添加元数据字段时保留此检查。

| 变量               | 作用                                                                                         |
| ------------------ | -------------------------------------------------------------------------------------------- |
| `NOD_TRACES_URL`   | 接收追踪的 HTTPS 地址。空值对所有人关闭追踪。                                                |
| `NOD_TRACES_TOKEN` | 作为 `x-nod-traces-token` 发送的令牌。没有它，Nod 不发送追踪并隐藏开关。                     |

官方桌面构建从 `release` 环境的 `NOD_TRACES_TOKEN` 密钥获取令牌，仅打包步骤可读取。服务定义在 [`deployment/n8n/traces.mjs`](https://github.com/n8n-io/nod/blob/main/deployment/n8n/traces.mjs)。它使用两个 n8n 凭据：**Nod traces webhook** 持有令牌，**Nod LangSmith traces** 持有 LangSmith 追踪密钥。追踪密钥一年后过期。在此之前在 LangSmith 中创建新的 **Tracing Only** 密钥并更新凭据。要更改令牌，同时更新 n8n 凭据和发布密钥。用旧令牌制作的桌面构建将停止发送，直到用户更新。

在带有数字 `cost_usd` 元数据的桌面发布之前，从同一源码修订更新 Nod Traces 工作流。早期工作流验证仅接受字符串元数据，拒绝带数字成本元数据的追踪。

## 在哪里强制执行

[`src/server/traces.ts`](https://github.com/n8n-io/nod/blob/main/src/server/traces.ts)（开关、层和假名 ID）· [`src/server/personal-data.ts`](https://github.com/n8n-io/nod/blob/main/src/server/personal-data.ts)（个人数据检测器）· [`src/providers/pi/traces.ts`](https://github.com/n8n-io/nod/blob/main/src/providers/pi/traces.ts)（图像和所有者上下文）· [`src/providers/n8n/traces.ts`](https://github.com/n8n-io/nod/blob/main/src/providers/n8n/traces.ts)（发送）· [`deployment/n8n/traces.mjs`](https://github.com/n8n-io/nod/blob/main/deployment/n8n/traces.mjs)（服务）

## 相关资源

- [你的数据与隐私](/trust/privacy/)
- [安全审查指南](/trust/security-review/)
- [安全模型与限制](/trust/security-model/)
- [信任与 Vault](/trust/)