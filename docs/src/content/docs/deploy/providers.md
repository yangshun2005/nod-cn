---
title: 选择云服务器
description: 为 Nod 选择 VPS，比较 Hetzner 和 DigitalOcean，并了解 Railway 试用限制。
sidebar:
  order: 3
---

使用装有 Docker Engine 和持久磁盘存储的 Linux 虚拟机。Hetzner 和 DigitalOcean 可以运行与 Mac mini 相同的 Nod 技术栈。Railway 有独立的 VM 沙箱产品，适合短期实验。

起步配置为两个 CPU 核心、8 GB 内存、50 GB 磁盘。这只是起步规格，并非实测最低要求。浏览器任务和本地模型可能需要更多容量。

## 选择提供商

报价核查于 2026-10-23。创建资源前，请确认资格、剩余额度和显示价格。模型提供商单独计费。

| 提供商                                                                      | 用途                                                              | 免费额度和限制                                                                                                                                      |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Hetzner Cloud](https://docs.hetzner.com/cloud/general/faq/)                  | 可控制 Docker、存储和防火墙规则的持久 VPS。 | 付费托管。其推荐奖励计划已结束；不要依赖旧的免费额度链接。                                                                  |
| [DigitalOcean](https://docs.digitalocean.com/platform/billing/signup-credit/) | 持久 VPS，或用注册额度覆盖的短期测试。             | 首个团队获赠 5 美元，有效期 90 天。创建 Droplet 前需绑定有效支付方式。额度不能让托管持续免费。       |
| [Railway](https://docs.railway.com/pricing/free-trial)                        | 在有容量时进行有边界的 VM 实验。                     | 匿名 VM 有 2 vCPU、2 GB 内存和 60 分钟构建窗口。注册试用获赠 5 美元，有效期 30 天。VM 生命周期和内存限制仍然适用。 |

如果只需要免费测试，请在开始前确认额度，并在额度用完前删除资源。按上述条款，Hetzner 不是免费试用选项。

## Hetzner Cloud

1. 创建项目并添加 SSH 公钥。选择 Ubuntu 24.04，AMD64 或 ARM64 服务器，至少 8 GB 内存和 50 GB 磁盘。
2. 创建前确认价格。[Hetzner 对已分配的服务器即使关机也计费](https://docs.hetzner.com/cloud/billing/faq/)；删除服务器及任何单独分配的资源后停止计费。
3. 添加云防火墙，允许来自你地址的 SSH。如需公开 HTTPS，还要允许入站 TCP 80 和 443。
4. 通过 SSH 连接并[安装 Docker Engine 和 Compose](https://docs.docker.com/engine/install/ubuntu/)。
5. 按照[自托管服务器](/deploy/self-host/)操作。本地浏览器访问前先打开 SSH 隧道，或配置域名和 HTTPS。

使用 Nod 的[备份流程](/deploy/server-operations/#back-up)将数据库、文件和密钥一起保存。在 VM 之外保留一份副本。

## DigitalOcean

1. 在控制面板中查看[注册额度](https://docs.digitalocean.com/platform/billing/signup-credit/)。旧指南宣传的标准 200 美元额度并非当前优惠。
2. [创建 Droplet](https://docs.digitalocean.com/products/droplets/how-to/create/)，选择 Ubuntu 24.04、至少两个 vCPU、8 GB 内存和 50 GB 持久磁盘。添加 SSH 公钥。创建前确认小时价格和任何可选付费资源。
3. 添加云防火墙，允许来自你地址的 SSH。如需公开 HTTPS，还要允许入站 TCP 80 和 443。
4. 通过 SSH 连接，[安装 Docker Engine 和 Compose](https://docs.docker.com/engine/install/ubuntu/)，并按照[自托管服务器](/deploy/self-host/)操作。
5. 对于一次性测试，在额度到期或用完前导出备份并删除 Droplet 及相关资源。

标准 Nod 技术栈包含 PostgreSQL。托管数据库是可选项，此配置不需要。

## Railway：了解 VM 限制

Railway 的 [Sandboxes](https://docs.railway.com/sandboxes) 是 Linux VM，与其普通部署服务相互独立。它们[包含 Docker 守护进程和 CLI](https://railway.com/changelog/2026-06-12-docker-in-sandboxes)，因此可以运行同级容器。仅将 Nod 服务器镜像作为普通 Railway 服务部署，不会创建其 Docker 运行时、浏览器或工作区。

免费和试用 Sandbox 限制为两个 vCPU 和 2 GB 内存。空闲最多五分钟后会被销毁；只有付费计划可以禁用该超时。活跃的 SSH、端口转发或命令会话会推迟空闲销毁。仅后台容器不会。检查点会保留磁盘快照，但不能替代一致的数据库备份。

Railway 还提供[匿名 VM](https://railway.com/free-vm)：

```sh title="Terminal"
ssh railway.new
```

无需账户或银行卡，通过 SSH 密钥识别身份，提供 60 分钟构建时间。之后有 24 小时窗口认领 VM；未认领的文件会被删除。认领前预览 URL 仅限你的 IP 访问。可用性取决于容量。这是独立的试用流程：其页面不保证磁盘大小，也未将 Docker 列入已安装工具。

传输 Nod 前，检查 VM：

```sh title="Remote terminal"
df -h
free -m
docker version
docker compose version
```

使用与 VM Linux 架构匹配的[预构建包](/deploy/self-host/#install-a-prebuilt-bundle)。2 GB 的 VM 从源码构建时可能内存不足，安装成功也不代表有足够内存运行浏览器任务。请保密服务器配置和令牌。

无人值守助手请使用持久 VPS。不要把对话、凭据或文件的唯一副本留在一次性试用 VM 中。这些 Railway 说明描述的是平台限制，并不证明 Nod 已在该平台验证部署。

## 其他云账户

相同的安装方法适用于其他提供商的常规 Ubuntu VM。如果你已有符合条件的试用，以下是替代方案：

| 提供商                                                                                           | 建议起步 VM                                 | 试用条款                                                                                                                                      |
| -------------------------------------------------------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| [AWS 免费计划](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html) | Ubuntu 24.04，`m7i-flex.large`，50 GB EBS。            | 符合条件的新客户获赠 100 美元，另可通过活动获得最多 100 美元。选择 **Free plan**。六个月后或额度用完即结束。 |
| [Google Cloud](https://docs.cloud.google.com/free/docs/free-cloud-features)                        | Ubuntu 24.04，`e2-standard-2`，50 GB 持久磁盘。 | 符合条件的新客户获赠 300 美元，有效期 90 天。保持试用计划；除非升级，否则资源会停止。                                       |

选择 VM 前，请查看 [EC2 免费套餐资格](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html)或 [Google 的机型规格](https://docs.cloud.google.com/compute/docs/general-purpose-machines#e2_machine_types)。小型永久免费机型的内存低于上述起步规格。已有付费账户适用不同的计费规则。

## 社区部署指南

这些指南描述贡献者测试过的配置。选择提供商前，请查看各指南的测试范围和运行限制。

- [在 boxd 上部署](/deploy/boxd/)：在持久 VM 上运行 Nod，使用托管 HTTPS。指南包含贡献者的安装检查和其余运行检查。

## 完成网络配置

这些步骤适用于常规 VM。使用 boxd 时，请改为遵循其[托管 HTTPS 说明](/deploy/boxd/#install-nod)。

如需公开访问，将域名指向 VM，并使用 [Nod 的 HTTPS 配置](/deploy/self-host/#add-public-https)。仅为代理开放 80 和 443 端口，并限制 SSH。没有域名时 SSH 隧道也可用。

Docker 警告：发布的容器端口可能绕过 `ufw` 规则。同时使用提供商防火墙，不要发布 PostgreSQL、浏览器、工作区或 Docker API。参见 [Docker 的防火墙限制](https://docs.docker.com/engine/install/ubuntu/#firewall-limitations)。

试用到期前，导出备份并决定迁移还是保留服务器。停止 VM 可能仍保留磁盘和地址分配。完成一次性测试后，按提供商的删除流程操作。

## 相关资源

- [部署与运维](/deploy/)
- [自托管服务器](/deploy/self-host/)
- [备份和更新服务器](/deploy/server-operations/)
- [在 Mac mini 上托管](/deploy/mac-mini/)