---
title: 故障排查
description: 解决源码安装、桌面应用、模型与应用连接、渠道和定时任务中的常见问题。
sidebar:
  order: 5
---

本页列出常见问题、原因及解决方法。标题与 Nod 显示的错误信息一致。

如果这里没有你的问题，请[附诊断报告提交 Bug](#report-a-bug-with-a-diagnostic-report)。

## 从源码安装

### Use Node.js 24.21.0 or newer.

`pnpm start` 会先检查 Node.js 版本。安装 Node.js 24.21.0 或更新版本，然后重新运行 `pnpm start`。

### Docker errors on start

Docker 未运行，或 Compose 版本过旧。启动 Docker（Mac 上打开 Docker Desktop），并确认 `docker compose version` 显示 v2。

### the --chmod option requires BuildKit

BuildKit 不可用或被禁用时，Docker 无法构建 workspace 和浏览器镜像。缺少 Buildx 插件会导致此错误。Docker Desktop 自带该插件。其他环境（如使用 Homebrew Docker CLI 的 Colima，或未安装 `docker-buildx-plugin` 的 Linux 包）需单独安装。[安装 Buildx](https://github.com/docker/buildx#installing)，并确认 `docker buildx version` 能输出版本号。

如果环境中设置了 `DOCKER_BUILDKIT=0`，请删除该变量或设为 `1` 以启用 BuildKit，然后重新运行 `pnpm start`。

### NOD_POSTGRES_PASSWORD is missing a value

你在 Nod 创建数据库密码之前自行运行了 `docker compose`。请在仓库根目录运行 `pnpm start`。它会生成 `NOD_POSTGRES_PASSWORD`、启动容器并启动 Nod。

### Configure NOD_VAULT_KEY in server settings before saving a connection.

Nod 没有用于加密已保存凭据的密钥。本地 macOS 和 Linux Web 安装通常会自动创建受保护的密钥。其他服务器配置需要显式设置密钥。如果已有加密数据，请恢复其原始密钥，不要生成新密钥。仅对全新服务器，在 `.env` 中添加密钥，然后[应用配置](/deploy/configuration/#apply-configuration-changes)。

```sh title="Terminal"
sed -i.bak "s|^NOD_VAULT_KEY=.*|NOD_VAULT_KEY=$(openssl rand -base64 32)|" .env && rm .env.bak
```

请妥善保存密钥副本。没有它无法读取已保存的凭据。

### The port is in use

其他程序占用了端口 `4310`。在 `.env` 中设置其他 `PORT` 并[应用配置](/deploy/configuration/#apply-configuration-changes)。同步更新浏览器地址和 SSH 隧道。直接源码安装还需要 `127.0.0.1` 上的数据库端口 `54329`；自托管栈的数据库端口保持私有。

### This host is not permitted.

设置了 `NOD_PUBLIC_URL` 时，Nod 只在该地址响应。Docker 配置总会设置它（默认 `http://localhost:4310`）。请求其他主机都会得到此错误，包括 `127.0.0.1`、设置 HTTPS 地址后的 `localhost`，以及修改了 `Host` 头的反向代理。未设置 `NOD_PUBLIC_URL` 时，Nod 只在其自身端口的 `localhost`、`127.0.0.1` 和 `[::1]` 上响应。

请用该确切地址打开 Nod，并确保反向代理原样传递公共 `Host` 头。要使用其他地址，请修改 `NOD_PUBLIC_URL` 并[应用配置](/deploy/configuration/#apply-configuration-changes)。Nod 一次只接受一个地址。

### You lost the access link

对于未设置 `NOD_AUTH_TOKEN` 的本地源码安装，Nod 启动时会打印带 `#access=` 的链接，浏览器会保留 Cookie。要获取新链接，删除数据文件夹（默认 `.local/`）中的 `access-key` 并重启。配置了 `NOD_AUTH_TOKEN` 的服务器只打印地址，不打印该链接；请使用配置的令牌，或按[轮换访问权限](/deploy/server-operations/#rotate-access)操作。

## 桌面应用

### Linux cannot start its private computer

本地 Linux 桌面助手需要硬件虚拟化和 `/dev/kvm` 访问权限。确认固件中已启用虚拟化，且 Linux 账户可使用 KVM。在设有 `kvm` 组的发行版上，账户必须属于该组。更改组后请注销并重新登录，然后重新打开 Nod。Nod 不使用软件模拟作为回退。

如果旧版本报告 `copy_file_range failed: invalid argument`，请安装最新 Nod 包并重试。Nod 现在使用普通读写复制首个客户机镜像，并在 Lima 使用前校验完整副本。旧空磁盘只有在 Nod 确认每个字节均为零并停止计算机后才会被替换。含其他数据的磁盘会保留。

### Linux cannot save or unlock keys

启动并解锁桌面的密钥存储（如 GNOME Keyring 或 KWallet），然后重新打开 Nod。Flatpak 使用 Secret Service 保存密钥和服务器令牌。Nod 拒绝明文存储。请保留现有配置文件和密钥存储条目。

### Linux cannot move a file to the Trash

Flatpak 使用 `xdg-desktop-portal` 处理回收站。确认桌面的 portal 服务已安装并运行。无头会话可能缺少该服务。回收站失败时 Nod 保留原文件。

### Linux does not find an app update

在 Linux 上，从 Nod 仓库安装的 Flatpak 会在该仓库发布后自行更新；目前尚无此类仓库。发布后，portal 约每 30 分钟检查一次，**Check for Updates…** 无法强制提前检查。如果 Nod 提示桌面不允许自行更新，请在隐私设置中允许，或运行 `flatpak permission-reset io.n8n.Nod`；如果拒绝原因是新版本增加了权限，请用 `flatpak install --user --reinstall io.n8n.Nod//stable` 安装。从包文件安装的 Flatpak 没有仓库，需按 [Linux 安装步骤](/get-started/install-desktop/#linux)下载并安装下一个包。仅运行 `flatpak update` 不会获取新的 Nod 包。RPM 安装从不自行更新：Nod 会显示通知或带 **Copy command** 的对话框，提示运行 `sudo dnf upgrade nod`，这需要 `dnf` 包仓库；目前尚未发布，因此该命令暂时找不到任何内容。

### macOS blocks the first launch

每个发布版本都经过 Apple 公证。如果 macOS 仍然阻止，请打开 **System Settings → Privacy & Security** 并选择 **Open Anyway**。受管理的 Mac 可能需要 IT 团队批准。

### macOS asks for Keychain access after an update

Nod 重新签名后 macOS 可能再次询问。请在 macOS 对话框中批准。切勿将 Mac 密码输入 Nod 聊天。

钥匙串解锁期间，Nod 保持启动屏幕和 **Connect to a server** 可用。如果持续等待，请检查 macOS 提示、解锁钥匙串，然后退出并重新打开 Nod。

### macOS opens the old version after an update

选择 **Restart to update** 后，macOS 需要一两分钟安装新应用才会打开。Nod 0.8.4 及更早版本在此期间打开会取消更新。请再次选择 **Restart to update**，等待 Nod 自行打开。如果仍打开旧版本，请退出 Nod 并运行[终端安装程序](/get-started/install-desktop/#install-nod)。它会保留你的配置文件、密钥和数据。

### Nod could not unlock your saved server token

选择 **Reconnect to server**，输入相同的服务器地址和 `NOD_AUTH_TOKEN`。应用会在将令牌重新保存到计算机安全存储前检查连接。如果 macOS 请求钥匙串访问，请在那里允许。

你的助手、聊天、文件和已连接账户都在服务器上。重新连接会保留它们以及你独立的本地助手。不要删除本地配置文件或重置服务器来修复此错误。

在 macOS 上，解锁 Mac 钥匙串，然后退出并重新打开 Nod。在 Windows 上，登录保存令牌的同一 Windows 账户并重试。已保存的令牌保持不变。

### Not enough free space to install the runtime

在 Mac 上，消息会说明 Nod 需要多少可用空间以及还需释放多少。Nod 需要解压后运行时空间加 512 MiB。释放该空间后重试。对话和设置会保留。

在 Windows 上，消息为 "Nod needs more free disk space to prepare its private computer."。请至少留出 20 GB，然后选择 **Try again**。

### Setup fails or stops partway

先重试。不要手动删除配置文件、VM、数据库或运行时缓存来修复。如果仍失败，请[提交 Bug](#report-a-bug-with-a-diagnostic-report)。如果聊天无法打开，请在错误屏幕选择 **Show startup log**。将该日志和错误截图一起发送。安装命令失败时，消息会包含其输出的最后几行。

在 Mac 和 Linux 上，Nod 记录新的首次安装，并在计算机通过启动检查后标记完成。如果记录的安装失败或中断，下次尝试会替换未完成的计算机。替换失败会报告自身错误并停止尝试。已完成安装的计算机保留。现有计算机缺少配置也会停止安装并保留其文件。

旧版本中断的 Mac 安装可能缺少该记录。如果重试仍失败，请保留其文件并[附启动日志提交 Bug](#report-a-bug-with-a-diagnostic-report)。

后台服务报告每个启动步骤，启动日志记录每个步骤及自服务启动以来的时间。在缓慢或繁忙的计算机上，加载其代码最多可能需要十分钟。后续每个步骤最多两分钟。如果某步骤耗时更长，Nod 停止等待，日志记录已等待时间、最后一次健康检查失败、最后启动步骤以及服务是否报告了端口。服务意外退出有单独的日志条目。

在 Windows 上，未完成的导入会在下次尝试时被替换。Nod 移除其注册，并将计算机导入新的空磁盘文件夹。这避免了与旧磁盘或其他 WSL 注册的位置冲突。安装失败会保留已验证的下载，因此 **Try again** 不会重新下载。

再次导入前，Nod 仅从其有效未完成导入记录中指定的生成文件夹删除部分磁盘。较旧和未知文件夹会保留。

启动时会修复私有计算机而非停止：

- 如果 workspace 或浏览器启动后立即停止，Nod 删除其容器镜像并从运行时文件重新加载。每次启动执行一次。数据保留。
- 如果 WSL 不再列出已完成的计算机，Nod 重新注册其保存的磁盘。数据保留。
- 如果该磁盘丢失或 WSL 无法打开，Nod 设置新计算机并将旧磁盘留在原处。
- 如果保存的配置缺失、损坏或无效而 WSL 仍列出该计算机，Nod 无法打开它。它会移除该计算机（删除其 workspace 文件）并设置新计算机。对话和设置保留在数据库中，除非其数据尚未移出该计算机。
- 如果 WSL 列出计算机但仍报告为安装中或卸载中，其磁盘未完成。Nod 移除它（删除其 workspace 文件）并设置新计算机。

如果安装需要更多磁盘空间，请选择其他驱动器上的文件夹或释放空间。同一驱动器上的不同文件夹仍需同时容纳安装文件和私有计算机。Nod 保留已验证的下载供下次尝试。

在 Mac 上，安装会保留通过检查的运行时文件，即使后续下载失败。**Try again** 会检查并复用这些文件。私有计算机加载期间不会删除已验证的镜像。

数据库错误会指明失败的步骤：读取保存的设置（`NOD_DATABASE_STATE_INVALID`）、查找可用磁盘空间（`NOD_DATABASE_STORAGE_FULL`）、创建数据库（`NOD_DATABASE_SETUP_FAILED`）、启动数据库（`NOD_DATABASE_START_FAILED`）、连接数据库（`NOD_DATABASE_CONNECTION_FAILED`）或将数据移出私有计算机（`NOD_DATABASE_MOVE_FAILED`）。移动失败不会更改任何内容；选择 **Try again** 或重新打开 Nod 重试。移动前，Nod 检查约数据大小两倍加 256 MB 的可用磁盘空间，不足时报告 `NOD_DATABASE_STORAGE_FULL`。打开 **Technical details** 可查看原始错误、代码、堆栈、数据库日志最后几行及可用的原生命令输出。这些详情也会出现在启动日志中。已保存的密钥会被移除。

使用期间，Nod 在获得数据库连接后每次查询回复最多等待 30 秒。连接等待有单独超时。如果连接停止返回数据，Nod 关闭它并报告失败。Nod 不会重复失败的工作。连接恢复后，新请求可使用新连接。再次要求 Nod 执行操作前，请先检查该操作的结果。

**Technical details** 和启动日志还会显示运行时下载失败的原因，如连接错误或归档损坏。下载使用与应用窗口相同的网络设置，包括系统代理。恢复连接后选择 **Try again**。如果 Nod 能保留已保存部分，中断的下载会续传，否则重新开始。

在托盘中选择 **Turn Off Nod** 并重新打开 Nod。如果错误持续，请重启 Windows。保留应用数据。WSL 安装错误也会包含原始 Windows 错误。

要重新开始，请在 **Nod** 菜单中选择 **Remove all data…**。Nod 删除你的配置文件和私有计算机，然后重启并打开安装程序。保留内容见[移除 Nod](/get-started/install-desktop/#remove-nod)。

在 Windows 上，如果 WSL 无法列出或移除私有计算机，移除会停止。Nod 保留配置文件，以便你恢复 WSL 后重试。

### Windows setup says Nod needs more free disk space

安装需要容纳私有计算机磁盘及其下载和解压的文件。如果首次安装时系统盘空间不足以容纳私有计算机，请选择 **Choose folder** 并选择其他驱动器上的文件夹。Nod 将私有计算机放在那里并重试。下载和解压文件仍使用系统盘，因此如果再次出现相同消息，请释放系统盘空间并选择 **Try again**。配置文件、密钥和设置保持不变。**Remove all data…** 也会从该文件夹移除私有计算机。

### Windows keeps offering the same update

Windows 上 0.7.0 之前的 Nod 版本无法自行安装更新。从托盘图标退出 Nod，然后按[更新 Nod](/get-started/install-desktop/#update-nod)所述运行最新安装程序。它会保留配置文件、密钥和数据。不要先卸载 Nod 或删除其文件夹。

### Windows says WSL is missing

Nod 仅为其 workspace 和浏览器需要 WSL 2。聊天、应用、记忆和定时任务无需它即可工作。当 WSL 缺失、Windows 未启用虚拟机功能或 WSL 需要更新时，Nod 会提示无法启动 WSL 2。消息末尾是 Windows 的原始错误（你的语言）。

WSL 缺失时，Nod 会在安装后尝试安装一次。批准管理员请求，然后重启电脑。如果你拒绝或安装失败，请在 Nod 通知中选择 **Install WSL**。这会安装或更新 WSL 并启用所需功能。设备策略可能阻止 WSL 安装。如果 Windows 错误提示虚拟化已关闭，请先在电脑固件设置中启用。

已识别的 WSL 位置冲突、访问错误或导入错误会保留其具体原因。这些错误不提供 **Install WSL**。

### Moving data fails after a Mac VM kernel update

Ubuntu 内核 `7.0.0-42` 和 `7.0.0-43` 可能阻止容器内信号。Nod 在私有计算机中启动旧 PostgreSQL 以移动数据时，其用户切换进程会永久等待，Nod 报告 `NOD_DATABASE_MOVE_FAILED`。

安装包含容器配置文件修复的 Nod 版本，然后退出并重新打开 Nod。修复保持 AppArmor 启用并保留数据库卷，同时防止后续自动内核更改和 VM 重启。仅重启不会修复旧配置文件。不要删除 VM 或数据库来修复此失败。

如果安装仍失败，请选择 **Show startup log** 并[提交 Bug](#report-a-bug-with-a-diagnostic-report)。仅凭此错误无法判断数据库文件是否损坏。

## 模型与应用

### An app connection fails

返回 **Apps** 并再次选择 **Connect**。保持登录页面及其打开的任何窗口，直到授权完成。复制、过期或已使用的链接无法完成连接。如果系统的加密存储已锁定，请解锁并重启 Nod。

如果连接服务拒绝请求，登录页面会说明原因和 HTTP 状态，如 `public_budget_exceeded` 和 `HTTP 429`。如果连接服务不可用或报告限制，请稍后重试。如果问题持续，请[附诊断报告提交 Bug](/deploy/troubleshooting/#report-a-bug-with-a-diagnostic-report)。

登录链接 10 分钟后过期。诊断报告随后记录登录停止的步骤：打开登录页面、开始登录、将浏览器与连接服务配对，或在应用中登录并批准访问。在你自托管的服务器上，最后两步记录为一步。Nod 运行期间过期的登录，或链接过期后才返回的登录，记录为一次超时。

### An app tool fails with HTTP 403

如果应用工具错误显示 `HTTP 403` 和 UTC 时间，请[附诊断报告提交 Bug](/deploy/troubleshooting/#report-a-bug-with-a-diagnostic-report)。在反馈文本中包含该时间和任何 Cloudflare Ray ID。显示的 `0x` 是格式前缀；支持人员会在搜索 Cloudflare 前移除它。

### An app tool isn't offered or fails with HTTP 404

Nod 在询问你或发送请求前，会将尚未查询的操作名称与连接服务的列表核对。如果服务未列出该名称，Nod 拒绝调用并说明该操作未提供。不会有任何内容到达应用。这发生在 Nod 未先搜索应用工具就调用操作时。请让 Nod 搜索应用工具中的确切操作并重试。

如果检查本身无法运行，调用会继续，服务可能以 `HTTP 404` 响应未知操作。如果 Nod 通过搜索找到的操作仍返回 `HTTP 404`，请[附诊断报告提交 Bug](/deploy/troubleshooting/#report-a-bug-with-a-diagnostic-report)。

### The connection service refused this request

当连接服务拒绝应用的文件时，错误会显示其 HTTP 状态，以及 N