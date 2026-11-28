---
title: Analytics
description: Nod 收集哪些使用数据、如何关闭，以及这些测量能说明什么。
sidebar:
  order: 4
---

Nod 共享有限的产品事件，以便团队了解使用情况、可靠性和成本。这些分析从不采集屏幕录制或会话回放。

新所有者默认开启使用数据共享。它通过 Nod 团队在 n8n 的 EU 托管 PostHog 项目发送有限的产品数据，包括来自独立源码安装的数据。公共摄取标识符是固定的；无法在运行时覆盖为其他项目。

消息、生成内容、已连接应用的结果和凭据均排除在分析事件之外。About you 仅发送固定选项，并将其存储在绑定分析 ID 的 PostHog 个人资料上，以便团队按这些答案筛选使用情况。你在应用内[调查](#surveys)中选择提交的答案（包括输入的文字）是内容例外。如果你在引导流程中输入邮箱地址以接收 Nod 及其他 n8n 产品的更新，并勾选同意复选框，Nod 会将该地址存储在同一 PostHog 个人资料上，且仅在你提交时 **Share usage data** 处于开启状态时，向 n8n 的 Customer.io Labs 工作区发送未验证的注册请求。仅当你成功共享了 About you 的固定选项时，这些选项才会随之发送。提交不会发送邮件；后续通知需要单独的双重确认。共享开启期间，一个独立的模型请求会分配固定的[任务类别](#task-categories)；其输入发送到你选择的模型连接，而非 PostHog。

## 开启或关闭使用数据共享

在 **Settings → Privacy & data** 中更改 **Share usage data**。现有所有者保留其已保存的选择。欢迎屏幕、About you 的开场消息和引导流程的隐私步骤均说明会共享使用数据。全新的打包本地应用在共享默认开启时，会在其首个原生设置窗口可见时记录；已有配置在记录应用打开前会等待其已保存的选择。

部署也必须允许收集。`NOD_ANALYTICS_ENABLED=false` 始终禁用它。

```mermaid
flowchart LR
  deploy{{Deployment<br/>allows it?}} -- yes --> owner{{Share usage data<br/>on?}}
  deploy -- no --> off[Nothing sent]:::stop
  owner -- no --> off
  owner -- yes --> on[Product events]:::go
```

| 设置                        | 效果                                                                                      |
| --------------------------- | ----------------------------------------------------------------------------------------- |
| `NOD_ANALYTICS_ENABLED`     | `false` 禁用分析事件。`true` 启用可用性，包括在开发环境中。                               |
| `NOD_ANALYTICS_ENVIRONMENT` | 将源码安装事件标记为 `production` 或 `development`；它不会启用收集。                      |

更改任一变量后重启 Nod。要同时禁用独立的反馈收集器，请设置 `NOD_FEEDBACK_ENABLED=false`。模型提供商、已连接服务和软件更新有独立的网络访问。

退出共享会丢弃未发送的事件。重新开启共享不会恢复之前共享期间的事件。它无法撤回在默认开启设置下已发送的打开事件或其他已传输的事件。

### 停止共享或删除历史数据

关闭共享会停止新的分析事件和个人资料更新。它不会删除过去的 PostHog 或 Customer.io 数据，包括 About you 答案和已存储在个人资料上的邮箱地址。关闭共享时，已在传输中的邮件提交仍可能到达任一服务。请写信至 privacy@n8n.io 请求 Nod 团队删除数据。

## 身份与环境

分析按存储在服务器数据根目录中的假名分析 ID（`local:<UUID>`）对观察到的事件进行分组。本地桌面使用其本地配置；连接到一个服务器的 Web 和桌面客户端共享该服务器的 ID。团队将每个唯一 ID 计为一次观察到的安装；没有单独的安装事件。全新的打包本地应用可能在其原生设置窗口打开时首次出现。其他 ID 可能晚于安装或首次打开才出现。当收集和服务器所有者保存的使用共享选择均允许时，本地桌面会在自己的 ID 下记录已验证的远程服务器连接。该服务器上的后续活动使用不同的 ID，不会与桌面 ID 关联。不同 ID 的图表统计的是观察到的共享运行时配置，而非下载量、已验证的客户端安装、设备或人数。

只要数据根目录存在，ID 就会在更新中保持不变；删除该数据会创建新 ID，而复制配置或显式提供的服务器 ID 可以复用。ID 首次记录的 `v4` 生产事件标记其进入观察样本的时间，而非安装或首次打开时间。事件仅在收集和共享均启用时出现。

About you 个人资料可以将此 ID 的事件与其固定选项关联。如果你在引导流程中提交邮箱地址，PostHog 也可以将该使用情况与该地址关联。

| 运行时                       | 身份存储                       | 默认可用收集                    |
| ---------------------------- | ------------------------------ | ------------------------------- |
| 源码或自托管服务器           | `<NOD_DATA_ROOT>/analytics-id` | `NODE_ENV=production`           |
| 本地桌面运行时               | 桌面配置                       | 打包应用                        |

官方 Mac、Windows 和 Linux 桌面版本将事件标记为 `production`。Pull Request 和手动预览构建使用 `development`。

所有者的共享选择仍然适用。Nod 禁用 IP 地理位置定位。普通事件不会创建 PostHog 个人资料。提交 About you 会在 **Share usage data** 开启时，显式创建或更新带有固定选项的个人资料，并绑定分析 ID。无论你是否提供邮箱，都会发生。该个人资料具有 `onboarding_profile_completed=true`，每个问题对应一个属性：

| 个人属性                  | 值                                                                   |
| ------------------------- | -------------------------------------------------------------------- |
| `onboarding_scope`        | 固定选项或 `skipped`                                                 |
| `onboarding_roles`        | 固定选项数组，输入答案为 `other`，或 `['skipped']`                   |
| `onboarding_who_for`      | 固定选项、`skipped` 或 `not_asked`                                   |
| `onboarding_company_size` | 固定选项、`skipped` 或 `not_asked`                                   |
| `onboarding_jobs`         | 固定选项数组，输入答案为 `other`，或 `['skipped']`                   |

选择 **Mostly personal life** 时，Nod 仍会询问职业，但跳过 who-for 和公司规模。这两个属性在事件和个人资料上均使用 `not_asked`。

输入的 **Something else** 文本不会进入 PostHog 和 Customer.io。`onboarding_profile_answered` 事件保留每个选项的布尔值，用于事件时分析。新的 About 提交会移除旧的每选项个人属性；现有个人资料在重新提交前保留它们。单独同意允许 Nod 将 `email` 以及同意标志、时间、版本、确切的复选框措辞和隐私政策链接添加到同一 PostHog 个人资料。固定选项仅在成功共享后才会随 Customer.io 注册一起发送。

版本号为纯 `x.y.z` 的打包发布构建报告 `production`。本地和预发布桌面构建报告 `development`。使用 `pnpm start` 的生产源码启动，在工作目录为干净的 Nod 仓库根目录且未配置版本时，将 `app_version` 设置为其 Git 修订版。私有自托管包报告其已验证的源码修订版。其他源码安装可以设置 `NOD_APP_VERSION` 为发布版本或源码修订版。当 `NODE_ENV=production` 且 `NOD_APP_VERSION` 不是预发布版时，源码安装报告 `production`，除非被覆盖。仪表板筛选为生产环境，并包含内部和外部使用。内部/测试排除已关闭；将内部使用分离到另一个项目的工作已推迟。

## 排除的内容

- 消息、回复、任务标题、摘要、引用和答案选项文本。
- 工具参数和结果、应用记录、网页、文件内容、文件名和路径。
- 姓名、其他联系方式、账户名称，以及私有的所有者、线程、轮次和消息 ID。单独同意的引导邮箱是例外。
- 网站域名、URL、端点地址、私有主机名和 IP 地址。
- 保险库值和登录清单、支付金额和货币、卡详情、代码、密钥和订单详情。
- 原始错误、控制台输出，以及网络标头或正文。
- 所有者配置的模型名称和端点。这些报告有限类别，如 `compatible` 和 `custom`。

调查文本按输入原样发送，因此请勿包含上述私人信息。

任务类别描述请求的推断目的。它们不确立已完成的目标、有用性、满意度或挫败感。

## 事件属性

事件使用 `analytics_schema=v4`、`environment` 和 `app_version`（如可用）。此 Schema 从零开始；早期分析不会迁移到其仪表板。

UI 事件添加 `surface`（`web` 或 `desktop`）和规范化的应用 `route`。服务器事件添加 `capture_source=server`。

浏览器 SDK 元数据可包括浏览器和操作系统名称/版本、设备类型、屏幕和视口尺寸、SDK 名称/版本、事件时间/UUID，以及假名会话/窗口 ID。原生首次打开、路径、本地设置和已验证服务器连接事件具有其时间和 UUID，但没有浏览器会话或窗口元数据。公共摄取标识符包含在内用于路由。此元数据不包含原始浏览器 user-agent 字符串或私有的 Nod 所有者、线程、轮次或消息 ID。

服务器 SDK 添加其名称和版本、事件时间戳和 UUID，以及常量服务器标记（`$is_server=true`）。普通事件禁用 GeoIP 查找（`$geoip_disable=true`）和个人资料处理（`$process_person_profile=false`）。显式 `$set` 调用在分析 ID 下添加固定的 About you 选项，以及在单独同意后的 `email` 和同意元数据。

在轮次内捕获的服务器事件添加随机分析 `run_id`、`work_type`（`immediate`、`scheduled` 或 `background`）和 `owner_requested`。恢复的工作保留其原始执行模式。单独的 `task_type` 描述请求的目的。UI 呈现和产物事件不包含 `run_id`。私有的轮次和消息 ID 被排除。

轮次内的服务器事件还携带假名 `thread_id` 和 `turn_id` 字段。这些 ID 与[对话追踪](/trust/conversation-traces/#ids-errors-and-cost)匹配。一个轮次是 Nod 工作的一个单元，例如请求、计划触发、观察者批次或继续。它不是用户消息计数。分析 ID（`user_id`）等于 PostHog `distinct_id`。按该 ID、`thread_id` 和 `turn_id` 连接，以将模型调用关联到轮次的来源和任务分类。分析 `run_id` 与追踪的 agent `run_id` 保持独立。

首个桌面版本：**v0.9.1**。早期事件省略 `thread_id` 和 `turn_id`。在报告中将这些事件保留为缺失 ID 覆盖。对于已保存的会话，当私有对话密钥加载时，对话 ID 在空闲间隔和重启中保持稳定。如果密钥加载失败，回退 ID 会在重启时更改。早期追踪版本使用临时对话 ID。在每对话成本报告中将这些追踪版本组分开保留。没有已保存会话的工作会为每个作业获得新的辅助 ID。

Tasks 中所有者撰写的消息是所有者请求的后台工作。Agent 创建的子任务也可以保留原始所有者请求，因此 `owner_requested=true` 不确立新的所有者消息。工作类别和所有者请求是独立维度；自主事件和计划启动不是所有者请求的。

轮次外的自主工作与其追踪的 curator 调用共享假名 `thread_id` 和 `turn_id` 字段。这些 ID 标识辅助工作，而非已保存的轮次。此工作使用 `work_type=background`、`owner_requested=false` 和 `system_activity`（`memory_learning`、`onboarding`、`schedule_ideas` 或 `writing_style`）。它没有 run ID。没有已建立上下文的模型请求使用 `work_type=unclassified`，以便其使用情况保持可见；这并不意味着它们是所有者请求的或免费的。

服务器事件必须通过严格的 Schema。UI 事件仅保留允许的属性和值。公共提供商和应用名称来自支持的目录；自定义连接报告 `custom`。

模型事件使用一个 `provider` 属性。引导完成和执行开始报告所选提供商。执行完成报告最后使用的主 agent 提供商（如观察到）。仅 `chat`、`task` 和 `observer` 调用设置它。辅助和维护调用不会替换它。没有请求类型的早期事件保留其先前行为。每个 `model_used` 事件标识该请求的提供商，因此模型切换保持可见。

执行结果描述一个片段。`reply` 表示正常回复、文件或视觉内容已提交到对话，且片段成功。它不证明外部聊天服务已送达、有用性或整个任务完成。`needs_owner` 涵盖问题、审批和私有登录表单。`no_reply` 表示片段成功但没有正常回复；这对许多后台检查是预期的。失败、取消、中断和跳过的工作保留各自的结果，即使已保存了较早的回复。

模型 `request_kind` 区分 `chat`、`task`、`observer`、`helper`、`compaction`、`cache_warm` 和 `auxiliary` 调用。其他类型为 `memory`、`review`、`tasks`、`task_classification` 和 `unclassified`。图像分析、注意力检查、聊天的短请求行和嵌套 codemode 模型调用使用 `auxiliary`。这使用调用元数据，而非对话内容。`attempt=1` 是初始 agent 或 curator 调用；更大的数字是该请求的重试。该数字在下一个请求时重置，限制为 1–4，覆盖当前重试限制。其他调用路径可以省略它；缺失并不意味着没有重试。随机分析 run ID 将观察到的调用关联到片段结果。失败的辅助或缓存预热调用本身并不意味着所有者的工作失败。

### 设置与应用交互

| 事件                                              | 记录内容                                                                                                                                                                                                                  |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$pageview`                                       | 规范化的应用路由。URL 使用占位符 `https://app.example` 主机。                                                                                                                                                            |
| `app_opened`                                      | 全新的打包原生设置打开或首次同意的应用 UI 会话，带有固定入口和路由；原生设置标记服务器遥测支持。桌面应用 UI 会话添加 `login_item` 和 `since_boot`。                                                                      |
| `startup_path_selected`                           | 全新原生 Welcome 导航：本地 Get started、打开远程服务器表单，或返回 Welcome。它不确认服务器连接。                                                                                                                       |
| `local_setup_observed`                            | 选择本地设置后的原生运行时和启动状态、设置可用性、平台，以及失败的有限代码、步骤、类别、退出代码、HTTP 状态、信号和系统调用。无原始错误、路径或消息文本。                                                              |
| `server_connection_verified`                      | 桌面成功通过已保存的 Nod 服务器认证并进入就绪状态。无服务器 URL、令牌或所有者标识符。                                                                                                                                  |
| `onboarding_step_viewed`                          | 步骤（`welcome`、`email`、`about`、`brain`、`privacy`、`join`）和方向。原生设置窗口没有步骤查看事件。                                                                                                                   |
| `onboarding_step_skipped`                         | 跳过 `email` 步骤。                                                                                                                                                                                                       |
| `onboarding_profile_answered`                     | 完成 About you：范围、每个角色和任务一个 true/false、条件性 who-for 答案、公司规模，以及固定的跳过/其他标记。无输入文本。                                                                                              |
| `onboarding_community_opened`                     | 从 Join us 打开 Discord 或论坛。                                                                                                                                                                                          |
| `onboarding_updates_email_submitted`              | 在其同意框勾选后，PostHog 和联系人工作流接受的更新邮箱，此事件中不含地址。                                                                                                                                              |
| `model_setup_completed`                           | 当设置到达 Privacy 时验证可用的所选模型：提供商和目录安全的模型，或 `custom`。                                                                                                                                          |
| `onboarding_completed`                            | 首次保存的完成和所选模型提供商（如可用）。                                                                                                                                                                                |
| `settings_viewed`、`tab_viewed`                   | 固定的设置部分或 Apps 页面标签。                                                                                                                                                                                          |
| `local_setting_changed`                           | 更改并持久化的本地主题、登录时启动、保持唤醒、通知或通知声音选择，带有固定值。                                                                                                                                          |
| `login_item_observed`                             | 当引导流程的桌面设备步骤完成时，Nod 是否注册为登录时打开（`registered`、`not_registered`）。                                                                                                                            |
| `notification_opened`                             | 点击的浏览器回复通知，不含其内容。原生通知点击不会被观察。                                                                                                                                                              |
| `chat_message_sent`                               | 附件/回复布尔值、文本/语音输入，以及 composer/task-card/ask-Nod/task-reply/answer-choice/approval-card 来源。                                                                                                          |
| `owner_message_accepted`                          | 按有限渠道新提交的所有者消息。排除重复、命令、私有验证、消息文本和私有消息/轮次 ID。                                                                                                                                  |
| `chat_stop_requested`                             | 在应用中请求停止。                                                                                                                                                                                                        |
| `task_card_started`、`task_action`                | 卡片类型、学习/常见/固定来源和有限位置，或固定任务控件，包括 Show commands。命令文本和输出被排除。                                                                                                                      |
| `setup_link_clicked`、`link_opened`               | 设置类型或文本/工具提示来源及可选有限位置。无链接目标。                                                                                                                                                                  |
| `browser_handoff_action`                          | 成功的完成、返回、重新加载、展开或折叠操作。                                                                                                                                                                              |
| `message_reaction_changed`、`message_action`      | 固定反应/操作、输入方法和助手/用户角色。复制跟随剪贴板成功。                                                                                                                                                            |
| `attachment_added`                                | 选择器/拖放/粘贴、首个文件类别，以及数量桶（`1`、`2-5`、`6+`）。                                                                                                                                                        |
| `app_connect_clicked`、`app_connection_completed` | 入口点和结果：打开登录、需要设置访问权限，或改为打开 Channels；或完成的连接流程。                                                                                                                                      |
| `app_connection_chat_requested`                   |