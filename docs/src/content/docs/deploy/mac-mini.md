---
title: 在 Mac mini 上托管
description: 用 Docker、持久化数据，并从其他设备访问，让个人 Nod 服务器持续运行在 Mac mini 上。
sidebar:
  order: 4
---

在 Mac mini 上运行自托管栈，让 Nod 跑在自己的硬件上，并从其他设备访问。

## 准备 Mac

1. 根据处理器（Apple silicon 或 Intel）安装 [Docker Desktop for Mac](https://docs.docker.com/desktop/setup/install/mac-install/)。
2. 给 Docker 分配足够的内存和磁盘。起步建议 Docker 可用内存 8 GB、空闲磁盘 50 GB，同时为 macOS 留出容量。
3. 在 Docker Desktop 中开启 **Start Docker Desktop when you sign in to your computer**。该设置会在登录后启动 Docker，而非登录前。参见 [Docker Desktop 设置](https://docs.docker.com/desktop/settings-and-maintenance/settings/#general)。
4. 需要 Nod 运行时，保持 Mac 不休眠。断电或重启后，登录并确认 Docker 和 Nod 已启动。
5. 按[自托管服务器](/deploy/self-host/)操作，为本次安装使用专用文件夹。

服务器的 Linux 容器运行在 Docker 虚拟机中。Apple silicon 使用 Linux ARM64 包，Intel 使用 Linux AMD64。这与 Linux 服务器上用的是同一套栈。无需在 Mac mini 上再运行 Nod 的本地桌面助手。

:::note[桌面端或服务器]
桌面应用的本地助手与自托管栈的数据相互独立。将桌面应用连接到服务器不会复制其本地对话或已保存的账号。
:::

## 从其他设备连接

公网访问请使用域名和 HTTPS，详见[服务器指南](/deploy/self-host/)。路由器需将 80 和 443 端口转发到 Mac。部分家庭宽带会拦截入站流量或使用运营商级 NAT。

私有访问可向 Mac 建立 [SSH 隧道](/deploy/self-host/#open-a-remote-server-without-a-domain)，直连或经 VPN。也可以在 VPN 内运行 [HTTPS 反向代理](/deploy/self-host/#use-an-existing-proxy)，并将 `NOD_PUBLIC_URL` 设为其确切的 HTTPS 源。仅靠 VPN 不会暴露该栈的环回端口，也不提供远程源所需的 HTTPS。私有网络同样应保持令牌认证开启。

桌面应用使用与 Web 应用相同的服务器地址和令牌连接。关闭其他设备上的应用后，Nod 仍在 Mac mini 上继续运行。

Telegram 和 WhatsApp 二维码连接使用出站连接，无需开放路由器即可工作。Meta 的 WhatsApp Cloud API 需要公网 HTTPS webhook。参见 [Telegram 和 WhatsApp](/use/channels/)。

## 保持数据可恢复

更新或重装 macOS 前，按[服务器备份流程](/deploy/server-operations/#back-up)操作。将安装的密钥和卷一起备份。仅复制仓库无法保存你的助手。

恢复后，先确认访问、已保存设置、工作区文件和频道，再开始新工作。恢复的旧备份可能包含旧的计划和频道状态。

## 相关资源

- [部署与运维](/deploy/)
- [自托管服务器](/deploy/self-host/)
- [备份和更新服务器](/deploy/server-operations/)
- [安装桌面应用](/get-started/install-desktop/)