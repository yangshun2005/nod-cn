---
title: 配置参考
description: 通过环境变量配置 Nod 服务器，包括访问、模型、渠道、存储和诊断。
sidebar:
  order: 1
---

通过环境变量配置源码安装或自托管服务器。本页列出支持的设置、默认值和优先级。

## 设置如何生效

- 源码安装读取仓库文件夹中的 `.env`。Git 会忽略它。`pnpm start` 会从 `.env.example` 创建它，仅你可读。
- [自托管栈](/deploy/self-host/)在 `deployment/self-host/` 中有自己的 `.env`。请保密并纳入备份。
- 对于直接源码安装，shell 中设置的变量优先于仓库 `.env` 中的同名变量。
- 对于自托管栈，将应用设置放入其私有 `.env`。Compose 通过 `env_file` 传递此文件中所有支持的模型变量，无需修改 `compose.yaml`。它不会转发宿主 shell 中的任意变量。将 `NOD_AUTH_TOKEN`、`NOD_VAULT_KEY` 和 `NOD_POSTGRES_PASSWORD` 保留在 `.env` 中，并在设置或 Compose 之前取消 shell 覆盖。
- Nod 在启动时读取设置。编辑 `.env` 后，[应用配置更改](#应用配置更改)。
- 大多数情况不需要变量。你在应用中连接模型、应用和渠道，Nod 会加密保存它们。
- 桌面应用不读取 `.env`。连接到服务器时，它使用该服务器的配置。其服务器地址和令牌是客户端设置。

```mermaid
flowchart LR
  shell["Direct source:<br/>shell variables"]:::accent -- take precedence over --> file[Repository .env]
  file --> server[Nod server<br/>reads at start]
  compose[Self-host stack .env] --> server
  app[Settings in the app] --> db[(Encrypted<br/>in the database)]
  db --> server
```

## 应用配置更改

对于 Docker 安装，在包含其 `.env` 和 `compose.yaml` 的文件夹中运行：

```sh title="Terminal"
docker compose up -d --wait
```

如果使用捆绑的 HTTPS 代理，请改为运行 `docker compose --profile https up -d --wait`。Compose 会重建配置已更改的容器并保留其数据卷。`docker compose restart` 会保留旧的环境变量值。

对于直接源码安装，停止并启动 Nod 进程。桌面应用不读取 `.env`；它使用所连接服务器的配置。

## 服务器和数据

| 变量                      | 作用                                                                                                                                                                 | 默认值                                              |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| `PORT`                    | 应用和 API 的本地端口。                                                                                                                                              | `4310`                                              |
| `NOD_HOST`                | 服务器监听的地址。在自托管容器内使用 `0.0.0.0`。非回环地址需要 `NOD_AUTH_TOKEN`。                                                                                    | `127.0.0.1`                                         |
| `NOD_AUTH_TOKEN`          | Web 和桌面客户端的访问令牌：至少 43 个字母、数字、`_` 或 `-`。远程绑定或公共 URL 时必需。启动日志中从不打印。                                                        | 未设置；本地安装会生成私有访问密钥                |
| `NOD_DATA_ROOT`           | 本地数据文件夹：会话、工作区文件和访问密钥。                                                                                                                         | `.local`                                            |
| `NOD_POSTGRES_PASSWORD`   | 本地 PostgreSQL 容器的密码。`pnpm start` 会生成并保存一个。你设置的值需要至少 43 个字母、数字、`_` 或 `-`。                                                          | 自动生成                                            |
| `DATABASE_URL`            | PostgreSQL 连接。`pnpm start` 会为 `127.0.0.1:54329` 上的本地容器填入。设置其他 URL 以使用自己的数据库。                                                            | 本地容器                                            |
| `DATABASE_POOL_MAX`       | 服务器打开的最大数据库连接数。                                                                                                                                       | `12`                                                |
| `NOD_PUBLIC_URL`          | 你打开 Nod 的精确源。远程源需要 HTTPS 和 `NOD_AUTH_TOKEN`。不能有路径、查询、片段或用户凭据。回环源可以使用 HTTP。                                                   | `http://localhost:<PORT>`                           |
| `NOD_PRIVACY_NOTICE_FILE` | 在 `/privacy` 提供的 Markdown 隐私声明。                                                                                                                             | 无声明                                              |

应用登录页面和回调使用 `NOD_PUBLIC_URL`，包括通过 SSH 隧道时。参见[在服务器上连接应用](/deploy/self-host/#connect-apps-on-the-server)。`NOD_PUBLIC_URL` 可以带或不带默认端口（HTTPS 为 `:443`，HTTP 为 `:80`）。Nod 使用不带端口的形式。如果 Nod 显示[此主机不被允许。](/deploy/troubleshooting/#this-host-is-not-permitted)，则请求的 `Host` 头与配置的主机不匹配。检查浏览器地址，并确保反向代理保留公共 `Host` 头。

访问令牌授予对此服务器助手的完全访问权限。`setup.sh` 从 32 个加密随机字节生成它。手动设置时，使用 `openssl rand -hex 32`；长单词或重复字符不是安全令牌。请将其与 `NOD_VAULT_KEY` 分开保存。

本地源码配置中未设置 `NOD_AUTH_TOKEN` 和 `NOD_PUBLIC_URL` 时请省略它们。显式空值无效。Docker 设置会填入两者。

更改 `NOD_AUTH_TOKEN` 并[应用配置](#应用配置更改)会撤销之前的令牌。使用新令牌重新连接 Web 和桌面客户端。参见[轮换访问](/deploy/server-operations/#rotate-access)。

对于远程服务器，启动前设置两个值：

```sh title=".env"
NOD_PUBLIC_URL=https://nod.example.com
NOD_AUTH_TOKEN=<your-generated-token>
```

使用[自托管指南](/deploy/self-host/)配置 HTTPS 和私有后端服务。仅设置公共 URL 不会创建代理或证书。

## 模型

在此设置的密钥会成为服务器管理的连接。它们保留在服务器内存中，不会复制到数据库。你也可以在**模型**中添加连接而无需任何变量。参见[模型](/connect/models/)。

| 变量                         | 作用                                                                                                                                                                  | 默认值                                                           |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `LLM_PROVIDER`               | 第一个模型选择的提供商：任何[支持的提供商 ID](/connect/models/#set-connections-in-server-settings)。你在应用中选择的模型优先。                                       | `openai`                                                         |
| `LLM_MODEL`                  | 第一个模型选择。                                                                                                                                                      | [提供商的默认值](/connect/models/#supported-connections)         |
| `OPENAI_API_KEY`             | 添加 OpenAI 连接。还会开启语音转录和语音回复。                                                                                                                        | 空                                                               |
| `ANTHROPIC_API_KEY`          | 添加 Anthropic 连接。                                                                                                                                                 | 空                                                               |
| `ANTHROPIC_WORKSPACE_ID`     | `ANTHROPIC_API_KEY` 的工作区。仅对不限于单个工作区的组织密钥需要。                                                                                                    | 空                                                               |
| `OPENROUTER_API_KEY`         | 添加带 ElevenLabs 和 Kokoro 语音的 OpenRouter 连接。在没有 OpenAI API 连接时也会启用转录。                                                                            | 空                                                               |
| `ELEVENLABS_API_KEY`         | 添加 ElevenLabs 连接，用于账户语音和转录，不含聊天模型。                                                                                                              | 空                                                               |
| `OPENAI_COMPATIBLE_BASE_URL` | 添加[OpenAI 兼容服务器](/connect/local-models/)，例如 `http://localhost:11434/v1` 上的 Ollama。地址必须可从 Nod 服务器访问。                                         | 空                                                               |
| `OPENAI_COMPATIBLE_API_KEY`  | 该服务器的密钥（如果需要）。                                                                                                                                          | 空                                                               |
| `TYPESAFE_API_KEY`           | 选择直接 Jev，用于账户访问邮件和 `decision` 模式下的 Trust 检查。                                                                                                     | 空                                                               |
| `NOD_TRUST_MODEL`            | 选择操作检查器：`selected`、`llm` 或 `decision`。检查器还会检查严格的应用读取和确认回复。                                                                             | `selected`                                                       |
| `TTS_MODEL`                  | 用于语音回复的 OpenAI 语音模型。                                                                                                                                      | `gpt-4o-mini-tts`                                                |
| `STT_MODEL`                  | 用于传入语音消息的 OpenAI 或 OpenRouter 模型。在 OpenRouter 上，不带 `/` 的模型 ID 会加上 `openai/` 前缀。                                                            | `gpt-transcribe`（OpenRouter 上为 `openai/gpt-transcribe`）      |
| `TTS_VOICE`                  | 语音回复的声音。                                                                                                                                                      | `coral`                                                          |

[提供商设置表](/connect/models/#set-connections-in-server-settings)列出了所有支持的密钥，包括 Google Gemini 的 `GEMINI_API_KEY` 和 Vertex AI 的 `GOOGLE_CLOUD_API_KEY`。它还列出了必需的 Bedrock 区域、Azure 端点和模型，以及 Cloudflare 账户和网关设置。你可以同时配置多个提供商；`LLM_PROVIDER` 仅设置初始选择。

没有 `TYPESAFE_API_KEY` 时，账户访问邮件在 OpenAI API 连接上使用 GPT Decisions，或在 OpenRouter 上使用 Jev。其他连接在可用时使用其较小的后台模型。Trust 模式控制确认回复。你选择的文本模型在单独请求中编写和检查大多数审批措辞；永久删除 Gmail 会收到固定的服务器编写问题和按钮标签。参见[决策检查](/connect/models/#decision-checks)了解计费、数据路由和失败行为。

`NOD_TRUST_MODEL=selected` 使用你选择的模型及其最低推理设置。`llm` 使用已知的小型 LLM。`decision` 依次选择直接 TypeSafe Jev 1.14、OpenRouter Jev、通过 OpenRouter 的 Perplexity Decider、OpenAI Decisions。如果都不可用，则在检查开始前选择小型 LLM。查找失败会阻止检查。失败或不确定的决策绝不会将检查器切换为 LLM。没有单独的决策模型覆盖。这些设置不会改变账户访问邮件检查，也不会改变哪个模型编写和检查确认措辞。浏览器确认措辞包含页面可见文本；操作检查器不会收到它。

语音复用**模型**中保存的 OpenRouter 和 OpenAI API 密钥。要连接这些服务或 ElevenLabs，打开**设置 → 语音和音频**，选择**语音提供商**，然后选择旁边的**连接**。**管理**打开现有连接。为服务器管理的 ElevenLabs 连接设置 `ELEVENLABS_API_KEY`；它提供语音而无需添加聊天模型。在密钥上允许文本转语音、语音转文本和 Voices 读取。

选择 ElevenLabs 账户语音会使用 ElevenLabs 进行转录和回复。否则，云转录依次使用 OpenAI、OpenRouter、ElevenLabs，取决于哪个连接可用。你也可以在没有 API 连接的情况下[下载本地语音](#本地语音)。

## 应用和 Composio

Nod 默认通过 n8n 的连接服务路由 Composio 连接。用户在引导流程或**应用**中直接连接每个应用。

| 变量                     | 作用                                                                                              | 默认值                       |
| ------------------------ | ------------------------------------------------------------------------------------------------- | ---------------------------- |
| `NOD_COMPOSIO_PROXY_URL` | 为源码/服务器安装和隔离的桌面开发选择受信任的连接服务。                                            | `https://composio.n8n.cloud` |

使用不带路径、查询、片段或用户凭据的 HTTPS 源。本地开发期间仅允许 `localhost`、`127.0.0.1` 或 `[::1]` 使用 HTTP。打包和普通源码桌面启动使用 Nod 的服务；[隔离的桌面开发](/deploy/desktop-app/)可以覆盖它。

服务运营商配置 Composio 项目和应用程序授权设置。这些凭据永远不会进入 Nod 的客户端配置。Notion、Linear、n8n 和其他[自定义应用](/connect/community-apps/)通过各自的 MCP 服务器连接。参见[应用](/connect/apps/)。

## Vault

| 变量            | 作用                                                                                                                                                 | 默认值                   |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| `NOD_VAULT_KEY` | 用于加密已保存凭据的 base64 32 字节密钥。覆盖源码安装的自动密钥存储。自托管栈在 `.env` 中生成它。                                                   | 源码安装未设置           |

对于显式管理的服务器密钥，使用 `openssl rand -base64 32` 创建。没有它时，macOS 源码安装使用 Keychain，Linux 源码安装使用 `NOD_DATA_ROOT/vault/master-key`（沙箱外）。其他源码平台需要 `NOD_VAULT_KEY`。Linux 密钥目录和文件必须归服务器用户所有且私有。桌面使用其操作系统保护的密钥。

当加密数据已存在时，Nod 绝不会生成替代密钥。如果原始密钥丢失，请恢复它。将私钥与加密数据库分开备份；仅备份数据库无法恢复已保存的凭据。

:::danger[备份 Vault 密钥]
没有它就无法读取已保存的凭据。请将副本保存在仓库外的安全位置。
:::

## 渠道

将渠道的所有变量留空或未设置，以在**渠道**中管理它。应用会检查你的账户并加密保存其设置。

为渠道设置任何非空变量会使整个渠道由服务器管理。其环境配置优先于已保存的设置。应用会显示此状态并阻止配置编辑或移除。

设置 `TELEGRAM_ENABLED=false` 或 `WHATSAPP_ENABLED=false` 可显式禁用渠道。否则，提供渠道设置会启用它。移除或清除该渠道的所有变量以返回之前保存的设置。来自环境的凭据永远不会复制到数据库。

| 变量                            | 作用                                                                                                                                                               | 默认值                                 |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------- |
| `TELEGRAM_ENABLED`              | `true` 启用 Telegram；`false` 禁用它。任一值都会使渠道由服务器管理。                                                                                               | 未设置；遵循提供的配置                 |
| `TELEGRAM_MODE`                 | `polling` 通过出站请求接收消息。`webhook` 需要公共 HTTPS 地址和已注册的 Telegram webhook。                                                                         | 环境管理的设置为 `polling`             |
| `TELEGRAM_BOT_TOKEN`            | 来自 BotFather 的机器人令牌。                                                                                                                                      | 空                                     |
| `TELEGRAM_WEBHOOK_SECRET_TOKEN` | Telegram 随每次 webhook 调用发送的密钥：16 到 256 个字母、数字、`_` 或 `-`。webhook 模式必需。                                                                     | 轮询时在内存中生成                   |
| `TELEGRAM_ALLOWED_USER_ID`      | Nod 唯一回复的 Telegram 用户 ID。                                                                                                                                  | 空                                     |
| `WHATSAPP_ENABLED`              | `true` 启用 WhatsApp；`false` 禁用它。任一值都会使渠道由服务器管理。                                                                                               | 未设置；遵循提供的配置                 |
| `WHATSAPP_MODE`                 | `linked` 通过二维码链接 WhatsApp 账户；早期的 `bot` 和 `self-chat` 值含义相同。`cloud` 使用 Meta Cloud API。                                                       | 环境管理的设置为 `cloud`               |
| `WHATSAPP_POLICY_CONFIRMED`     | `true` 确认你的使用符合 WhatsApp 条款。必需。                                                                                                                      | `false`                                |
| `WHATSAPP_ACCESS_TOKEN`         | 来自 Meta 的 WhatsApp Cloud API 访问令牌。                                                                                                                         | 空                                     |
| `WHATSAPP_APP_SECRET`           | Meta 应用密钥。Nod 用它检查 webhook 签名。                                                                                                                         | 空                                     |
| `WHATSAPP_PHONE_NUMBER_ID`      | 业务发送号码的 ID。                                                                                                                                                | 空                                     |
| `WHATSAPP_VERIFY_TOKEN`         | Meta 验证 webhook 时发送的令牌。                                                                                                                                   | 空                                     |
| `WHATSAPP_ALLOWED_NUMBER`       | 你的个人号码，含国家代码，7 到 15 位数字。Cloud API 必需。使用 `linked` 时，是除**给自己发消息**外可以写入 Nod 的第二部手机。                                      | 空                                     |

对于二维码设置，使用**渠道**扫描代码。`linked` 模式不使用 Meta 访问令牌、应用密钥、业务电话号码 ID 或 webhook 令牌。保存的设备密钥加密存储在数据库中。参见[WhatsApp 设置](/use/channels/#set-up-a-channel)。

最小的 Telegram 配置需要 `TELEGRAM_BOT_TOKEN` 和 `TELEGRAM_ALLOWED_USER_ID`；它使用轮询。

### Telegram webhook

设置 `TELEGRAM_MODE=webhook` 和 `TELEGRAM_WEBHOOK_SECRET_TOKEN`，然后[应用配置](#应用配置更改)。使用 Telegram 的 [setWebhook 方法](https://core.telegram.org/bots/api#setwebhook)注册 webhook，字段如下：

| 字段                   | 值                                                            |
| ---------------------- | ------------------------------------------------------------- |
| `url`                  | 你的公共 HTTPS 源后跟 `/api/webhooks/telegram`                |
| `secret_token`         | 与 `TELEGRAM_WEBHOOK_SECRET_TOKEN` 相同的值                   |
| `allowed_updates`      | `["message", "message_reaction", "callback_query"]`           |
| `drop_pending_updates` | `false`                                                       |

对于现有的环境管理 webhook，在更改公共 URL 或 webhook 密钥后重新注册它。包含 `message_reaction` 以接收反应，包含 `callback_query` 以接收审批按钮。在你启用 `callback_query` 之前，通过直接回复问题来回答审批。使用 [getWebhookInfo](https://core.telegram.org/bots/api#getwebhookinfo) 检查保存的 URL、更新类型和投递错误。

要切换到轮询，使用 Telegram 的 [deleteWebhook 方法](https://core.tele