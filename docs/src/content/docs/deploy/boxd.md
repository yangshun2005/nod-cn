---
title: 在 boxd 上部署
description: 使用社区部署指南在 boxd 上运行 Nod，具备托管 HTTPS、持续运行和外部备份。
sidebar:
  label: boxd（社区指南）
  order: 6
---

本社区指南介绍如何在具有独立 HTTPS 地址的持久化 [boxd](https://boxd.sh/) 虚拟机上运行 Nod。

:::note[贡献者测试过的配置]
一位参与 boxd 开发的贡献者于 2026-11-11 报告了安装和访问检查。
该报告不能证明长期可靠性，也未完成下述运行检查。
:::

boxd 机器使用 Ubuntu 24.04，内置 Docker Engine、Compose 和 100 GB 持久化磁盘。此配置初始为 2 个 vCPU 和 8 GiB 内存。浏览器任务和本地模型可能需要更多容量。

## 检查费用

计费信息核查于 2026-11-12。创建机器前请查看当前的[费率与计算器](https://boxd.sh/pricing)。

boxd 按活跃 CPU、已用内存和写入磁盘空间计费。此配置禁用自动休眠，以便 Nod 随时运行计划任务。在计算器中选择每天运行 24 小时。

按核查时的费率，boxd 估算 0.2 活跃 vCPU、2 GiB 已用内存和 20 GiB 写入磁盘每月 €24.38。2 vCPU、8 GiB 内存和 100 GiB 磁盘的机器标价上限为每月 €132.86。以上数字不含增值税，并非实测的 Nod 费用。模型提供商另行收费。

机器停止或休眠时，boxd 仍对写入磁盘空间收费。停止 Nod 不会终止托管费用。

添加支付方式可获得 €30 额度。额度用尽后，自动充值会从银行卡扣款 €20。进行一次性测试前，请在 **Billing** 中查看或关闭自动充值。

## 安装 Nod

1. 在电脑上[安装 boxd CLI](https://docs.boxd.sh/cli/installation)，并用 `boxd auth login` 登录。
2. 选择一个唯一的机器名。将每条命令中的 `<name>` 替换为该名称。创建一台 2 vCPU、8 GiB 内存的机器：

   ```sh title="Your computer"
   boxd machine new <name> --vcpu=2 --isolated --auto-suspend-timeout=0 --auto-hibernate-timeout=0
   ```

   `--isolated` 使机器上不含 boxd 的 CLI 和凭据，并移除其对你其他 boxd 机器的默认访问权限。两个超时参数禁用自动挂起和休眠，使 Nod 在没有客户端打开时也能运行。

   命令会以 `url` 形式输出机器地址：`<name>.boxd.sh`，在纽约为 `<name>.nyc.boxd.sh`。`boxd machine get <name>` 可再次显示该地址。

3. 运行 `boxd connect <name>`，并按[从源码构建](/deploy/self-host/#build-from-source)的第 1、2 步操作。在第 3 步之前，在 `.env` 中设置以下值。将 `<machine-url>` 替换为 boxd 输出的确切 `url`：

   ```sh title=".env"
   PORT=8000
   NOD_BIND_ADDRESS=0.0.0.0
   NOD_PUBLIC_URL=https://<machine-url>
   ```

   然后运行第 3 步。跳过第 4 步的 SSH 隧道。

4. 打开机器的 HTTPS 地址，输入 `.env` 中的 `NOD_AUTH_TOKEN`。完成引导以连接模型。

boxd 的 [HTTPS 代理](https://docs.boxd.sh/guides/https)会检测 8000 端口上的服务，并在机器地址上提供该服务。保持 Nod 的 `https` profile 关闭。此配置无需单独域名或入站防火墙规则。

该地址是公开的。Nod 的服务器令牌控制访问。请保持 PostgreSQL、浏览器、工作区和 Docker API 私有。不要为它们添加公开端口转发。

## 贡献者检查了什么

[贡献者的报告](https://github.com/n8n-io/nod/pull/733)指明了 Nod 提交 `d82e06ef` 和两台不同名称的机器。报告内容：

- 源码构建完成，容器状态正常。
- 每个 HTTPS 地址都能打开 Nod。无令牌的 API 访问返回 HTTP 401。
- 每台机器只接受自己的服务器令牌。一台机器的令牌无法打开另一台。
- 一个模型连接完成了一条工作区命令。
- 公网 IP 上的 8000 端口无响应。

报告不包含下述运行检查。

## 检查无人值守运行

在依赖无人值守工作之前，用合成数据检查服务器：

1. 运行一个浏览器任务，确认任务运行时聊天输出能到达。
2. 创建一个测试计划。关闭所有客户端，确认它在空闲数小时后仍会运行。
3. 重启虚拟机。确认容器重新启动，且对话历史、文件和计划仍然可用。
4. 按 Nod 的[备份流程](/deploy/server-operations/#back-up)操作，并恢复到全新安装中。检查恢复的数据和计划时，保持原服务器停止。

在机器之外保留加密备份。仅靠持久化磁盘无法提供可恢复的备份。

## 移除一次性安装

移除前先做备份并复制到机器之外。确认备份可以恢复。

在电脑上，仅在确定要删除机器及其磁盘时运行此命令：

```sh title="Your computer"
boxd machine remove <name> -y
```

移除不再需要的单独保留资源。在 **Billing** 中查看剩余费用和自动充值设置。

## 相关资源

- [选择云服务器](/deploy/providers/)
- [自托管服务器](/deploy/self-host/)
- [备份和更新服务器](/deploy/server-operations/)