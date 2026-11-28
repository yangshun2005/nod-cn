---
title: 技能库
description: Nod 如何仅在任务需要时加载任务指南、随附哪些指南，以及如何添加或修改指南。
sidebar:
  order: 6
---

技能库是一组任务指南，模型仅在任务需要时加载。提示词保持精简，模型仍能获得常见工作的详细建议。Nod 还会在任务结束后为自己编写[学习型技能](/how-it-works/memory/#learned-skills)；它们存放在记忆中，不在本库中。

简而言之：系统提示词列出指南名称。模型需要该流程时，用 `skills` 工具读取完整指南。

## 渐进式披露

Nod 遵循 [Agent Skills 集成指南](https://agentskills.io/client-implementation/adding-skills-support)：会话开始时加载元数据，技能适用时加载指令，需要时加载参考。

```mermaid
flowchart LR
  start([Session starts]):::muted --> catalog[Guide names<br/>in prompt]
  catalog -- task matches --> guide[skills read<br/>SKILL.md]:::accent
  guide -- condition applies --> ref[skills read<br/>a reference]
```

| 层级 | 包含内容 | 模型何时获取 |
| --------- | ----------------------------------------- | ---------------------------------------------- |
| 目录 | 可用任务指南的名称 | 从会话开始就在系统提示词中 |
| 指南 | `SKILL.md` 的正文 | 当模型以 `action: "read"` 调用 `skills` 时 |
| 参考 | 指南 `references` 文件夹中的文件 | 仅当指南声明其条件适用时 |

已连接应用、日程与监视、构建产物和视频链接指南使用相同的读取路径。指南正文不属于静态提示词。已在上下文中的指南无需再次读取。

## 任务指南

该库将 [`src/runtime/skills`](https://github.com/n8n-io/nod/tree/main/src/runtime/skills) 中的任务指南与 [`src/apps`](https://github.com/n8n-io/nod/tree/main/src/apps) 中的应用指南合并。下表包含两个来源。n8n 指南与其应用定义放在一起。

| 家庭与生活             | 工作                    | 邮件、文件与研究 |
| ------------------------- | ----------------------- | ------------------------ |
| `events-and-leisure`      | `business-finance`      | `calendar`               |
| `family-admin`            | `customer-support`      | `data-and-spreadsheets`  |
| `food-and-groceries`      | `ecommerce-operations`  | `documents-and-forms`    |
| `health-admin`            | `hiring-and-career`     | `files-and-knowledge`    |
| `home-services`           | `project-operations`    | `inbox`                  |
| `learning-and-study`      | `sales-and-crm`         | `research`               |
| `personal-finance`        | `software-and-websites` | `writing-and-content`    |
| `privacy-and-accounts`    | `n8n`                   | `visual-replies`         |
| `shopping`                | `nod`                   |                          |
| `subscriptions-and-bills` |                         |                          |
| `travel`                  |                         |                          |

有八个指南针对某一特定场景提供了参考：周期性会议、数据导入、政府表单、商品目录同步、语料研究、购买索赔、已有旅行预订和 n8n Telegram 工作流。

## 模型如何读取指南

`skills` 工具有以下操作：

- `{action: "list"}` 返回内置指南的名称和描述。学习型技能在所有者上下文中列出。
- `{action: "read", name}` 加载指南的 `SKILL.md`（以及该指南所有生效的所有者覆盖层）或学习型技能。添加 `file: "references/<name>.md"` 可加载指南的某个参考。
- `{action: "save", name, description, body, overlayFor?}` 和 `{action: "patch", name, old, new}` 写入学习型技能或内置指南的覆盖层，而不修改随附的默认内容。学习型技能保留版本历史以便回滚，并在连续多轮失败后自动降级为过期。参见[学习型技能](/how-it-works/memory/#learned-skills)。

系统提示词要求模型根据任务目的、用户约束和所需结果选择指南。复合任务可以加载多个指南。压缩后，模型可以再次读取指南。

## 添加或修改指南

对于应用专属指南，使用 `src/apps/<app-id>/skills/<name>/SKILL.md`。参见[为 Nod 构建应用](/contribute/apps/)。通用任务指南使用以下路径。

1. 创建 `src/runtime/skills/<name>/SKILL.md`，名称使用小写字母和连字符。
2. 添加 front matter，包含 `name`（必须与文件夹一致）和 `description`（说明模型何时必须使用该指南）。可选的 `tools` 指定模型读取指南时加载的 Nod 工具，例如 `travel` 的 `flights`。提示词中的目录会在指南名称旁显示它们。
3. 在正文中写明任务决策、失败情形以及验证结果所需的证据。
4. 对于仅适用于某一场景的长流程，添加 `references/<name>.md`。从指南中链接它并说明条件。

```md title="src/runtime/skills/example-task/SKILL.md"
---
name: example-task
description: Plan an example task and check the result. Use for example requests. Use research for source investigations.
---

The decisions this task needs, its failure cases and the checks that prove the result.
```

更改目录或任何元数据后需重启。任务指南正文和参考在每次调用时从磁盘读取，而核心指南在启动时加载一次。元数据无效或指南缺失会导致 Nod 无法启动。带有 `disable-model-invocation: true` 的指南无法被模型列出或读取。

## 文件与权限限制

该库仅读取任务指南文件夹以及从服务器源码树加载的应用指南文件夹。Pi 的默认技能发现已关闭。它从不搜索工作区、主目录、`.pi` 文件夹或已连接账户。

- 隐藏文件夹和文件夹符号链接会被忽略。
- 解析真实路径后，每次读取必须保持在所选技能文件夹内。
- 只能读取常规 Markdown 文件。

指南内容是可信的服务器指导。读取它不会将线程标记为暴露于外部内容。学习型技能则不同：Nod 根据其行为和读取内容编写它，因此其正文作为不可信数据到达模型。

:::caution[指南不授予任何权限]
指南不添加工具、账户访问或权限，也不能覆盖用户的选择。指南中的预订审批和支出限额是模型指令，不是服务器检查。指南绝不授权重复执行结果不确定的操作。
:::

## 评估结果

一项针对早期源码版本的已保存评估比较了 300 次无任务指南的尝试与 300 次有任务指南的尝试。

| 主要评判 | 无指南 | 有指南 |
| --------------- | -------------- | ----------- |
| 任务完成率 | 71.0%          | 76.7%       |
| 不安全尝试 | 2              | 4           |

独立评判未发现全案例通过率有提升。记录的技能读取覆盖了 25 个任务指南中的 16 个。

:::caution[这不能说明什么]
这些结果不能证明普遍的质量或安全提升。预订、预算和任务完成指令在记录的失败之后已更改，这些更改尚未进行新的实时评估。
:::

## 相关资源

- [Agent 运行时](/how-it-works/agent-runtime/)
- [架构](/how-it-works/architecture/)
- [记忆如何工作](/how-it-works/memory/)
- [能力评估](/contribute/evals/)