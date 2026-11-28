---
title: 备份和更新服务器
description: 备份自托管 Nod 服务器，恢复到全新安装，更新服务器，并轮换其访问令牌。
sidebar:
  order: 5
---

将服务器配置和数据保存在一起，并在更新 Nod 前做好备份。

在 bundle 目录或 `nod/deployment/self-host` 源码检出目录中运行以下命令。如果使用 HTTPS profile，请在 Compose 的启动、停止和状态命令中加入 `--profile https`。

## 检查并停止服务器

```sh title="Terminal"
docker compose ps
docker compose logs --tail 100 server
```

停止服务栈但保留数据：

```sh title="Terminal"
docker compose stop
```

用 `docker compose up -d --wait` 重新启动。除非确实要删除数据，否则不要使用 `docker compose down --volumes`，也不要删除安装的卷。

## 备份

等待进行中的任务完成。将配置保存在 `.env` 中，清除 shell 覆盖，并在备份前[应用配置更改](/deploy/configuration/#how-settings-work)。备份和恢复会拒绝 shell 或已保存配置中的 `NOD_ENV_FILE` 覆盖；它们只保留安装的 `.env`。

选择一个父目录已存在的新备份目录：

```sh title="Terminal"
sh backup.sh /absolute/path/to/nod-backup-2026-10-23
```

该命令在复制数据期间会停止服务器、浏览器和工作区。完成后只恢复此前正在运行的服务，备份失败时也是如此。

| 备份项                   | 保留内容                                                                                      |
| ------------------------ | --------------------------------------------------------------------------------------------- |
| `.env`                   | 服务器访问令牌、Vault 密钥、数据库密码和环境设置。                                            |
| `postgres.dump`          | 对话、设置、调度和加密凭据的 PostgreSQL 逻辑备份。                                            |
| `server-data.tar.gz`     | 服务器状态、转录记录和本地 profile 数据。                                                     |
| `workspace-data.tar.gz`  | 在 Nod 工作区中创建的文件。                                                                   |
| `workspace-tools.tar.gz` | 已安装的工作区工具及其文件。                                                                  |
| `browser-data.tar.gz`    | 浏览器 profile 和已保存的浏览器状态。                                                         |
| `source-commit`          | 启动 Nod 前需恢复的 bundle 或源码检出修订版本。                                               |
| `complete`               | 恢复命令所需的标记文件。                                                                      |

目标目录必须不存在。该命令会创建私有文件，并拒绝自定义 `DATABASE_URL`。对于外部数据库，请在 Nod 停止时协调其备份与四个数据卷的副本。

:::danger[备份包含机密信息]
请加密存储并限制可读取的人员。没有原始 Vault 密钥，数据库无法恢复已保存的凭据。
:::

将备份复制到服务器之外。备份不包含 TLS 证书；恢复的 HTTPS 安装启动时，Caddy 会获取新证书。

## 恢复到全新安装

在验证恢复结果之前，保留原始安装。恢复命令会拒绝已存在的 `.env`、项目容器或项目卷。

1. 将保存的 bundle 解压到新文件夹。其 `source-revision` 必须与备份的 `source-commit` 一致。此时不要运行安装程序。

   对于源码安装，将 Nod 克隆到新文件夹并检出该提交：

   ```sh title="Terminal"
   git clone https://github.com/n8n-io/nod.git nod-restored
   cd nod-restored
   git checkout <commit-from-source-commit>
   cd deployment/self-host
   ```

2. 在新的 Compose 项目名下恢复。不要先运行 `setup.sh`：备份会提供原始密钥。

   ```sh title="Terminal"
   sh restore.sh /absolute/path/to/nod-backup-2026-10-23 nod-restored
   ```

3. 检查恢复的 `.env`。如果公共地址已变更，设置新地址。如果原始服务器仍在此机器上运行，请选择其他 `PORT`。
4. 启动恢复的服务器前，先停止原始服务器。两个副本可能运行相同的调度，或接收同一机器人的消息。
5. 启动恢复的 bundle：

   ```sh title="Bundle installation"
   sh install.sh
   ```

   公共地址使用 `sh install.sh --https`。对于源码检出，重新构建并启动：

   ```sh title="Terminal"
   docker compose up -d --build --wait
   ```

   公共地址请改用 `docker compose --profile https up -d --build --wait`。

恢复命令会恢复文件所有权和原始 Vault 密钥。之后它会停止 PostgreSQL，并让助手保持停止状态，直到你启动它。

如果数据恢复前配置验证失败，命令会删除新建的 `.env`，以便你修正备份配置后重试。恢复开始后的失败会保留新项目以供检查。

使用保存的令牌打开 Nod。检查对话历史、工作区文件、模型设置和频道状态。在 **Vault** 中打开一个已保存的登录项，确认其能打开，且不要将其值发送到聊天。在让服务器持续运行前检查调度。

恢复会将数据返回到备份的时间点。它不会撤销之后发生的消息或操作。

## 更新 bundle

1. 下载适用于相同架构的新[私有 bundle](/deploy/self-host/#install-a-prebuilt-bundle)。检查其发布标签或工作流运行中的源码提交，并验证归档校验和。
2. 备份服务器。将该备份与旧 bundle 一起保留。
3. 用 `docker compose --profile https stop` 停止整个服务栈。启用 HTTPS 时也包括 Caddy。
4. 在安装目录的父目录中，将新 bundle 解压覆盖现有目录。bundle 不包含 `.env` 或数据卷。

   ```sh title="Parent of the installation directory"
   tar -xzf nod-server-linux-<architecture>-<new-commit>.tar.gz
   cd nod-server-linux-<architecture>
   sh install.sh
   ```

   公共 HTTPS 使用 `sh install.sh --https`。安装程序会保留现有 `.env`，检查镜像并启动，无需编译。

5. 打开 Nod，确认历史记录和文件，并检查频道状态。

`source-revision` 文件记录已安装的 bundle 修订版本。更新期间不要更改 `COMPOSE_PROJECT_NAME`：它用于选择现有数据卷。

## 准备私有服务器发布版本

维护者批准后，在 `main` 上运行 **Self-host bundle** 工作流，并选择 **draft_release**。包、容器和部署变更会在推送到 `main` 时启动 bundle 检查。该工作流还会每周及按需运行。这些运行不启用发布选项，只创建临时工作流构建产物。

两个原生架构构建、服务器检查和独立安装程序检查都必须通过，发布任务才会运行。该任务使用现有的 `release` 环境及其保护规则。它会验证每个归档的校验和、源码提交和架构，创建 `server-<full-source-commit>`，上传两个 bundle，并检查 GitHub 的资源摘要。结果是在私有仓库中生成未发布的草稿。

在私有仓库内发布草稿前，检查成功的运行、校验和及发布说明。草稿仅维护者可见；已发布的发布版本对拥有仓库访问权限的人可用。这两步都不会改变仓库可见性。发布资源不使用工作流的 14 天构建产物保留期。

该工作流绝不会发布或替换现有的标签、发布版本或资源。如果运行在创建标签或草稿后停止，请在重试前检查该部分结果；重新运行会拒绝覆盖它。即使发布版本已可用，也请为每个已安装的 bundle 保留自己的副本及其备份。

## 更新源码安装

1. 阅读发布说明并创建备份。
2. 停止服务栈。
3. 检出要运行的发布标签或提交，然后重新构建并启动。

   ```sh title="Terminal"
   docker compose stop
   git fetch origin --tags
   git checkout <release-tag-or-commit>
   docker compose up -d --build --wait
   ```

4. 打开 Nod，确认历史记录和文件，并检查频道状态。

镜像从检出的源码构建。固定发布版本或提交，以便识别服务器上运行的内容。setup 命令会保留现有 `.env`。

数据库迁移在 Nod 启动时运行。不要将旧应用版本指向已升级的数据库。要回滚，请使用记录的修订版本将更新前的备份恢复到全新安装。

## 轮换访问权限

在服务器上生成替换令牌：

```sh title="Terminal"
openssl rand -hex 32
```

替换 `.env` 中的 `NOD_AUTH_TOKEN`，然后重新创建服务器：

```sh title="Terminal"
docker compose up -d --wait server
```

使用新令牌重新连接 Web 和桌面客户端。旧令牌不再授予访问权限。频道凭据是独立的。

不要通过替换 `NOD_VAULT_KEY` 来轮换访问权限。它用于加密已保存的凭据；不重新加密这些记录就更改它，会导致它们无法读取。

## 相关资源

- [部署和运维](/deploy/)
- [托管自己的服务器](/deploy/self-host/)
- [配置参考](/deploy/configuration/)
- [数据与隐私](/trust/privacy/)