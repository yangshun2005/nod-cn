---
title: 变更分析
description: 变更产品分析、保护私密内容，并保持 PostHog 仪表盘准确。
sidebar:
  order: 6
---

事件 Schema、采集器、隐私检查和仪表盘要一起改。

[分析](/deploy/analytics/)是与用户之间的采集契约。实现变更时，同步更新它。

## 采集规则

- **两个开关都要遵守。** 新所有者默认共享使用数据；已有选择保持不变。部署开关和所有者保存的偏好必须同时允许采集。
- **使用采集边界。** 服务端事件使用 [`src/server/analytics.ts`](https://github.com/n8n-io/nod/blob/main/src/server/analytics.ts) 中的 `CaptureAnalytics`。UI 事件使用 [`src/web/lib/analytics.ts`](https://github.com/n8n-io/nod/blob/main/src/web/lib/analytics.ts) 中的 `captureAnalytics`，问卷使用其中的 `captureSurvey`。不要直接调用 PostHog。
- **排除私密内容。** 不采集对话、工具参数/结果、姓名、联系方式、私有 ID、URL/域名、文件名/路径、购买金额或原始错误。所有者在[问卷](#surveys)中选择提交的回答是内容例外。问卷文本按输入原样发送，可能包含个人信息。单独征得同意的 onboarding 邮箱是 Nod 唯一索要的联系方式；它写入 PostHog 人员档案，并通过内部工作流发送到 Customer.io，绝不写入事件。
- **使用有界事实。** 优先使用枚举、布尔值、计数和毫秒。公开的模型/应用名称需经目录校验；自定义值记为 `custom`。
- **统计观测到的结果。** 保存/变更事件跟随已提交的写入或成功响应。当点击和请求本身就是测量对象时，单独记录。
- **使用 `<名词>_<过去式动词>`。** 属性使用 `snake_case`；复用名称时保持原有含义。问卷事件保留 PostHog 要求的名称和属性。

在 onboarding、连接、选择、执行和使用事件中，模型提供方统一用 `provider`。保持事件含义：设置/启动时为所选提供方，完成时为最后观测到的主 agent 提供方，每个模型请求为实际提供方。

同一轮次内的服务端事件还包含 trace 边界的匿名 `thread_id` 和 `turn_id`。绝不发送其私有源 ID。用 trace 的 `user_id` 等于 PostHog `distinct_id`，加上两个匿名 ID，将 trace 与这些事件关联。保留现有分析 `run_id` 供当前仪表盘使用。它与 trace 中的 agent `run_id` 不同。轮次是工作单元，不是所有者消息计数。对于已保存的聊天、任务或后台会话，`thread_id` 是其私有会话 ID 的带密钥哈希。它跨空闲间隔保留，并在运行时配置加载其私有会话密钥时重启。密钥加载失败时，回退 ID 会在重启后变化。没有已保存会话的工作，每个作业获得新的辅助 ID。早期版本使用临时会话 ID；比较会话数或成本时，将不同发布版本分组分开。轮次哈希每天变化，重启时也变化。一个活跃轮次在结束前保持其 ID。轮次之外的自主工作也与其 curator 调用共享 trace ID，但没有分析 `run_id`。

不要从对话推断已完成任务或挫败感。执行成功、有用输出和用户满意度是三个独立问题。

有界任务分类器是唯一的分析模型推理。它在启用使用数据共享时分配固定的主要用途；不推断个人特征、敏感主题、满意度或成功。其输入和输出须在[已发布契约](/deploy/analytics/#task-categories)范围内。

## 添加事件

### 服务端事件

1. 在 [`src/server/analytics-events.ts`](https://github.com/n8n-io/nod/blob/main/src/server/analytics-events.ts) 的 `analyticsEvent` 中添加严格成员。
2. 在观测到的操作之后采集，使用通过 `src/server/composition.ts` 提供的 `analytics.forOwner(ownerId)`。
3. 对于简单的成功 API 变更，若现有 `analyticsRoutes` 映射适用，则使用它。
4. 让采集边界附加 Schema、环境、版本和运行时上下文。

轮次内采集的服务端事件携带 `run_id`、`work_type` 和 `owner_requested`，用于模型、工具、服务、源读取和已提交输出的测量。恢复保留原执行的执行模式。`task_type` 是单独推断的用途。按分析 ID 和 `run_id` 关联这些服务端事件。UI 展示和产物事件不携带 `run_id`，无法这样关联。绝不发送私有轮次或消息 ID。

对于用途为 `memory` 的 `model_used`，账本仅从 [`src/server/analytics-events.ts`](https://github.com/n8n-io/nod/blob/main/src/server/analytics-events.ts) 中固定的 `analyticsMemoryOperation` 列表添加 `memory_operation`。Schema 在其他用途上拒绝该字段。不要发送原始操作字符串。在查询中保持缺失操作可见。该字段将回忆选择与保存及其他记忆工作分开，且不采集私密文本。将操作、结果和时长一起比较；仅取消不能证明所有者请求失败。

用 `withSystemWork` 包装自主记忆维护、onboarding 准备、日程想法和写作风格学习。这些操作携带 `work_type=background`、`owner_requested=false` 和有界 `system_activity`，不创建 run。已有轮次上下文优先。没有任一上下文的模型使用携带 `work_type=unclassified`；在成本报告中保持其可见，不要从模型用途猜测其来源。

### 任务分类

[`src/server/task-classification.ts`](https://github.com/n8n-io/nod/blob/main/src/server/task-classification.ts) 在执行后运行，不延迟响应。它在原始分析 run 内发出 `task_classified`。其严格响应只接受固定分类法中的 `task_type`；事件添加 `classification_status` 和 `task_taxonomy_version=1`。开始和完成携带相同的版本标记，以便查询识别受支持的片段。

只有有界的原始所有者请求、已保存任务简报或日程指令会到达分类器：脱敏已知密钥，上限 6,000 字符，排除助手回复和工具历史。观察者/事件工作、onboarding 工作以及已取消、中断或跳过的片段产生 `not_applicable`。不可用的空请求也产生 `not_applicable`。

使用模型服务中的 `hasClassificationModel()` 和 `resolveClassification()`。两者共享同一选择策略：所选连接目录中已批准的小型文本模型、两个模型都有已知正价格，且分类器输入/输出费率不高于所选模型。免费、缺价和可变价格的选择不可用。不要回退到主模型、其他连接或合成的零价格模型。不支持的提供方不可用。Curator 的 `classify` 操作不追踪，使用最低推理强度、10 秒请求截止时间、512 输出 token，应用层和提供方客户端层均零重试。通过账本以 `task_classification` 记录其使用一次；计入总支出。

按拥有的来源、分类法版本和同意修订缓存分类结果。恢复和后续任务会话片段复用结果，但新聊天请求单独分类。保持所有者隔离、退出时取消，以及拒绝来自更早共享周期的回调。结果可能为 `unavailable` 或 `failed`；不要为该来源反复花费重试。

### UI 事件

1. 在 `src/web/lib/analytics.ts` 的 `AnalyticsEvents` 和 `eventProperties` 中添加事件。清理器只保留允许列表中的值。
2. 使用 `captureAnalytics`。对于异步工作，启动前采集 `analyticsForCurrentSession()`，成功后使用它。
3. 让清理器设置 `surface`、`route`、Schema、环境和版本。
4. 对于曝光，通过 `useAnalyticsView` 使用 `observeAnalyticsView`。它检查视口交集和文档可见性，并在采集周期内去重。
5. 对于新页面，在 [`src/web/lib/analytics-privacy.ts`](https://github.com/n8n-io/nod/blob/main/src/web/lib/analytics-privacy.ts) 中添加规范化路由。

共享关闭时触发的事件会丢失。共享开启时不要重放它们。原生设置窗口有自己的首次打开事件，不发出 Web UI 步骤视图。其本地设置状态观测使用 `desktop/main/main.mjs` 中现有的原生采集边界。保持状态值固定，要求已保存的本地共享选择，并在退出、路径变更或关闭后拒绝排队的观测。

### Onboarding 人员属性和更新邮件

当所有者提交 About you 时，在同一分析 ID 下的 PostHog 人员档案上设置其有界固定选择。只要部署开关和 **Share usage data** 启用，就执行此操作，无论所有者之后是否自愿提供邮箱。

每个问题存储一个属性：`onboarding_scope`、`onboarding_roles`、`onboarding_who_for`、`onboarding_company_size` 和 `onboarding_jobs`。角色和任务是固定选择 ID 的数组，输入 **Something else** 回答用 `other`，未回答用 `skipped`。单选属性使用固定的 `skipped` 和 `not_asked` 标记。个人范围保留职业选择，但跳过 who-for 和公司规模；其事件和人员属性为 `not_asked`。设置 `onboarding_profile_completed=true`。绝不发送 **Something else** 下输入的文本。`onboarding_profile_answered` 事件保留其按选项的布尔值，用于事件时分析。新的 About 提交替换任何旧的按选项人员属性；现有档案在重新提交前不变。

如果共享仍启用时人员更新失败，返回可重试错误，而不是确认提交。共享关闭或人员提供方不可用时，本地 About you 记忆仍可保存。普通事件仍不创建或更新档案。它们使用 `$process_person_profile=false`，因此即使档案更新后，其事件时人员属性也为空。改为按**当前**人员属性筛选关联事件。在 PostHog Activity 中，选择 **Property filters → SQL expression**，单选答案用 `pdi.person.properties.onboarding_scope = 'work'`，多选角色用 `has(pdi.person.properties.onboarding_roles, 'freelance')`。PostHog 还支持 `hasAny` 和 `hasAll` 进行多选搜索（[数组筛选指南](https://posthog.com/tutorials/array-filter-breakdown)）。如果这些答案变化，更早的事件会反映档案的当前答案。

只有在所有者输入邮箱地址并勾选同意接收 Nod 及其他 n8n 产品更新的复选框后，Nod 才可设置其 PostHog `email` 人员属性。同时存储 `nod_updates_email_consent` 标志、时间、版本、确切的复选框措辞和隐私政策链接。将措辞和链接保存在 `src/shared/onboarding.ts` 的 `updatesEmailConsent` 中，复选框和保存记录都使用它。任一变化时提升版本。

提交时要求部署开关、已配置的联系工作流和 **Share usage data**。任一开关关闭时不要发送地址。地址在同一安装 ID 下加入现有 PostHog onboarding 档案。

公共 n8n webhook 无法验证邮箱地址的控制权。它按邮箱 upsert 一个未验证的 Customer.io Labs 档案，包含复选框声明、接收时间、版本、确切措辞、隐私政策链接，以及仅成功共享的固定 About you 选择。它标记自己的接收时间，绝不发送输入的 **Something else** 文本，也绝不更改现有退订状态。

提交不发送邮件。在双重选择加入流程确认地址前，不要发送更新。关闭 **Share usage data** 会停止新发送，但已在途的提交仍可能完成。删除已存储在 PostHog 或 Customer.io 中的地址或答案，需向 Nod 团队提出请求。

### 输出

对于成功的原生展示打开/复制，使用 `presentation_action`，带有有界 `kind`、`action` 和消息/抽屉 `location`；缺失或无效字段会丢弃事件。保持其曝光标识在消息和抽屉间共享，不要为展示发出文件产物视图。复制跟随剪贴板成功，并使用异步操作前的采集快照。

已提交输出交付、可见展示、产物视图和产物操作是不同事件。`download_requested` 表示浏览器请求；`download` 跟随成功的原生保存。`open` 和 `reveal` 跟随原生 API 成功。`reuse_requested` 表示应用派发了复用请求，而非附件被接受。答案选择采集器在问题渲染器中运行，并在服务端接受选择后运行。它们报告 `multiple`、`option_count` 和 `selected_count`，计数从一到六；缺失或无效的必填字段会丢弃整个事件。问题 ID 仅是客户端曝光键，绝不进入事件。选项切换、仅输入文本的答案，以及失败、拒绝或不可用的提交不算选择；随选择发送的输入文本只计选择。已接受的选择还发出 `chat_message_sent(source=answer_choice, input=text)`。

## 问卷

问卷在 PostHog 中定义，由 Nod 自己的 [`SurveyCard`](https://github.com/n8n-io/nod/blob/main/src/web/components/survey-card.tsx) 绘制。PostHog 的自动弹窗已禁用。捆绑的问卷扩展提供资格检查。创建类型为 `api` 的问卷，并在发布后检查其内部定向标志处于活动状态。

- 所有者在至少三个不同的 UTC 日历日发送过消息后，服务端启用问卷。计数保留在 Nod 安装中，不发送到 PostHog。
- `watchAnalyticsSurvey` 选择第一个符合条件的问卷，其问题具有 UUID ID 和支持的类型：评分为 3、5、7 或 10 的量表，或开放文本。含不支持问题的问卷不显示。
- 每个问卷，或重复问卷的每次迭代，每位所有者显示一次。卡片首次可见时，应用通过 `POST /api/account/survey-seen` 将问卷 ID（如有迭代则加上迭代）记录到 `account_settings.seen_surveys`。会话将该列表作为 `seenSurveys` 返回，卡片跳过这些问卷。列表保留在所有者 Nod 数据库中，因此跨桌面重启保留，而浏览器存储因引擎端口变化而清空。列表保留最新 100 条。记录是尽力而为：请求失败时，问卷可能在下次启动时再出现一次。
- 卡片一次显示一个问题。选择评分立即发送，即使所有者之后关闭问卷。输入答案仅在点击 **Next** 或 **Send** 时发送。每个 `survey sent` 包含迄今提交的答案和共享提交 ID。`$survey_completed` 仅在最后一道题时为 true。
- 关闭发送 `survey dismissed`，不含答案。任何部分提交后，它还包含提交 ID 和 `$survey_partially_completed`。未提交的文本绝不进入事件。
- 清理器只接受 UUID 问卷 ID、非负迭代、UUID 提交 ID 和事件允许的完成标记。`survey sent` 还携带问题 ID 和措辞、0 到 10 的整数评分，以及上限 2,000 字符的已提交文本。问卷名称、档案更新和记录元数据被排除。
- 符合条件的会话可用项目 token 获取问卷定义，并用 token 和分析 ID 评估仅问卷的定向标志。SDK 在 URL 中添加请求时间戳。通用功能标志和远程配置请求仍被阻止。
- 保持问卷曝光与可见卡片关联。同一安装恢复共享时保留已见问卷标记，同时清除上一共享周期的草稿答案和请求。
- 问卷答案按输入原样发送。不要询问对话、凭证、姓名、账户详情或其他[排除内容](/deploy/analytics/#what-is-excluded)。
- 在卡片上保留 `data-analytics-private`，将其排除在用户触发的反馈截图之外。会话记录保持禁用。

## 保持采集有界

会话记录已禁用。不要加载记录器、采集 DOM 快照，或转发记录标识符或属性。UI 采集边界拒绝快照事件和记录属性。匿名浏览器会话/窗口 ID 仍是文档化 SDK 元数据的一部分；它们的存在不表示有记录。

导航使用规范化的应用路由。保留 `https://app.example` 占位主机；真实主机、私有 ID、查询字符串和片段不得进入分析。

`data-analytics-private` 仍防止在敏感屏幕上进行用户触发的反馈截图。更改私密界面时保留这些标记。

退出必须丢弃排队和重试事件。来自更早账户或共享周期的异步回调不得采集到新周期。

## 变更或移除契约

| 变更                                                       | 操作                                                                              |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 添加可选属性或有界值，不改变含义                           | 更新 Schema、采集器、文档和相关洞察。                                             |
| 在已发布契约中重命名事件/属性或改变其含义                  | 提升 `src/shared/analytics.ts` 中的 `schemaVersion`，并替换受影响的洞察查询。     |
| 移除采集                                                   | 删除采集器和 Schema 条目，然后移除或替换依赖的洞察。                              |

当前契约为 `v4`。它从头开始。没有历史迁移，也不要求保留一对一事件映射。更早的事件可保留在 PostHog 存储中，但当前仪表盘不使用。

## 阅读仪表盘

团队为遥测计划维护概览和专项分析仪表盘：

| 仪表盘               | 问题                                                                                                                                      |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 概览                 | 观测到的安装、首次使用漏斗、首周使用、首日应用连接，以及已连接服务、渠道和模型排名。                                                      |
| Onboarding 答案      | About you 在范围、who-for、公司规模、角色和任务上的答案分布。                                                                             |
| 应用与连接           | 按首次观测日期和版本的首日应用连接、最新观测应用清单、配对渠道状态和服务覆盖。                                                            |
| 使用与留存           | 已接受消息量和来源、首日深度、D3 和 D0–D7 活动、条件 D0→D1 回访，以及 aha 关联。                                                          |
| 产品健康             | 活跃分析 ID、所有者请求的工作、执行结果和回访队列。                                                                                       |
| 可靠性与成本         | 队列/执行延迟、模型成本和定价覆盖、