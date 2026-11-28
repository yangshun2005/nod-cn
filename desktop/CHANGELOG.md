# 桌面端更新日志

重命名为 Nod 之前的发布版本见 `desktop-v*` [GitHub Releases](https://github.com/n8n-io/nod/releases)。

## 0.10.3 - 2026-11-27

### 修复

- **desktop：** 让聊天轮次在 Windows 上运行，数据库位于宿主机。[#1605](https://github.com/n8n-io/nod/pull/1605) (144cde2)

[完整更新日志](https://github.com/n8n-io/nod/compare/nod-v0.10.2...144cde2bd99a124f12e5121f43ac05331dd6769a)

<details>
<summary>构建详情</summary>

源：`144cde2bd99a124f12e5121f43ac05331dd6769a`
上一版本：`nod-v0.10.2`

</details>

## 0.10.2 - 2026-11-27

### 新功能

- **desktop：** 用户离开时保持 Nod 运行。[#1596](https://github.com/n8n-io/nod/pull/1596) (3a2c01f)
- **cards：** 在事实卡片上显示可验证的确认链接和可复制的引用。[commit](https://github.com/n8n-io/nod/commit/e58a7e6cb0659425d775f176bd7518790703be61) (e58a7e6)
- **vault：** 在网站的真实页面上登录，而非私有表单。[#1594](https://github.com/n8n-io/nod/pull/1594) (01ed8a1)
- **desktop：** 默认静默通知，并提供"播放声音"开关。[#1589](https://github.com/n8n-io/nod/pull/1589) (d17c097)

### 修复

- **thread：** 从语音文本中剥离 URL 时保留标签。[commit](https://github.com/n8n-io/nod/commit/9b1d0c53d008288a41f8a29f5ee486716a660252) (9b1d0c5)
- **cards：** 校验操作 URL 哈希并处理评审细节。[commit](https://github.com/n8n-io/nod/commit/91b2f4550dda10bbb0a693e6d70eff0885dc0b13) (91b2f45)
- **cards：** 保留操作 URL 哈希并拒绝无效操作链接。[commit](https://github.com/n8n-io/nod/commit/f1b1b1627803cddbe2c1a7e41a88ce3f9d18c3bc) (f1b1b16)
- **desktop：** 启动时容器停止后重新加载运行时镜像。[#1597](https://github.com/n8n-io/nod/pull/1597) (e21f618)
- **chat：** 收紧消息行高并实现真正的粗体。[#1593](https://github.com/n8n-io/nod/pull/1593) (f43758b)
- **runtime：** 提升多轮浏览器排序的可靠性及聊天体验。[commit](https://github.com/n8n-io/nod/commit/741a3a0528d0a79aeeabce31a47ae1880179bcab) (741a3a0)
- **computer-use：** 区分 macOS 应用与其同名辅助进程。[commit](https://github.com/n8n-io/nod/commit/b6d3a3def8fc2b6710d64e29b2fa135c0091a57a) (b6d3a3d)
- **desktop：** 计算机使用仅向字段追加内容时，不再询问是否替换文本。[commit](https://github.com/n8n-io/nod/commit/0f45312b1a3e35f1782241b845420921f8494618) (0f45312)

### 性能

- **memory：** 加速召回、解除排序器阻塞并引导压缩摘要（LAB-2730）。[commit](https://github.com/n8n-io/nod/commit/5c22889a8c1ae2e09ef1b3f92b9e98922f2c20a9) (5c22889)
- **runtime：** 加速主聊天响应，并将多步工作委派给任务。[commit](https://github.com/n8n-io/nod/commit/9789911678e3d58d8ec73757cf2b081dce18fff0) (9789911)

### 文档

- **desktop：** 说明非 Nod 所做的选择可通过输入替换。[commit](https://github.com/n8n-io/nod/commit/826ee44fcbbfb34e1b98897a721611b64b62e925) (826ee44)

### 其他变更

- 仅在明确选择卡片时关闭已打开的选择卡片（LAB-2720）。[commit](https://github.com/n8n-io/nod/commit/9c96cc33eef3e5bc80639bf47f35d92e6bb3dcf6) (9c96cc3)
- 提升回复可读性并修复选择卡片 UI（LAB-2720）。[commit](https://github.com/n8n-io/nod/commit/8a5d7f88c82911fdc786fe4fee5924d44163946d) (8a5d7f8)

<details>
<summary>维护（2 项变更）</summary>

- **evals：** 添加正常路径场景集。[#1602](https://github.com/n8n-io/nod/pull/1602) (55967e3)
- **computer-use：** 为显示名即 bundle ID 的应用命名。[commit](https://github.com/n8n-io/nod/commit/102f6fe9e158247dc2a51375d873c5f8aa80ae59) (102f6fe)

</details>

[完整更新日志](https://github.com/n8n-io/nod/compare/nod-v0.10.1...55967e37a3da9e542d71988d6d5372c04ab745c3)

<details>
<summary>构建详情</summary>

源：`55967e37a3da9e542d71988d6d5372c04ab745c3`
上一版本：`nod-v0.10.1`

</details>

## 0.10.1 - 2026-11-27

### 新功能

- **desktop：** 在宿主机上运行数据库，使聊天在私有计算机启动前即可打开。[#1570](https://github.com/n8n-io/nod/pull/1570) (f4497ca)
- **desktop：** 更新 Linux Flatpak 和 RPM，并报告 Linux 安装失败的原因。[#1568](https://github.com/n8n-io/nod/pull/1568) (45a7103)
- **browser：** 添加 browser\_run 代码模式、增量页面差异和持久桥接。[commit](https://github.com/n8n-io/nod/commit/20d16662b776d7368044a1718340771df39cd05e) (20d1666)

### 修复

- **desktop：** 在 macOS 上启动计算机使用时保留 Nod 的窗口和 Dock 图标。[#1571](https://github.com/n8n-io/nod/pull/1571) (591788f)
- **analytics：** 在引导完成后记录登录项状态。[#1564](https://github.com/n8n-io/nod/pull/1564) (a5959dd)
- **apps：** 在临时刷新失败期间保持 MCP 连接已登录。[#1569](https://github.com/n8n-io/nod/pull/1569) (308d71e)

### 其他变更

- 按剩余上下文空间限制工具结果，避免小模型溢出。[commit](https://github.com/n8n-io/nod/commit/28809e019a1ccd654e46d46cf8908447f1211d53) (28809e0)
- 引导 browser\_run 在导航后使用 @eN 引用前先做快照。[commit](https://github.com/n8n-io/nod/commit/8095476eb82bc86c3d87e9b9f7365c14bbd3d17f) (8095476)
- 修复 Electron 子进程启动、关闭时刷新 browser\_run 输出、简化 DevTools 生命周期，并在桥接就绪超时时退避。[commit](https://github.com/n8n-io/nod/commit/2c960933d36c850eeb8edca4e0c2da902a24df98) (2c96093)
- 将 browser\_run 隔离到子进程，修复中断操作上报、桥接就绪超时和 DevTools world 创建。[commit](https://github.com/n8n-io/nod/commit/1d509edbdb5861812ae9e7cec78ac2c29e277029) (1d509ed)
- 在 vm 中封闭控制台序列化，脚本失败时中止排队操作，未写入的桥接取消立即结算。[commit](https://github.com/n8n-io/nod/commit/84c6994c653b370f06d9e8a9b861cb5ea3f28b18) (84c6994)
- 封闭 browser\_run realm，仅在就绪时启用多路复用回退，拒绝已导航的 DevTools 帧。[commit](https://github.com/n8n-io/nod/commit/6ce6b785582580013598c980e7ca6a6260c462c9) (6ce6b78)
- 加固 browser\_run 沙箱，修复原生浏览器 CI 和 PR 评审发现的问题。[commit](https://github.com/n8n-io/nod/commit/4095ef53278f6baf5bb635edb0dd442ee09e9162) (4095ef5)
- 处理 PR #1566 中剩余的 DevHub 和 Cubic 评审发现。[commit](https://github.com/n8n-io/nod/commit/66f76ca43b8556b1426b8133f6e465fe7ae4a650) (66f76ca)
- 将任务开始与 replyCommitted 分离，用于轮次分析。[commit](https://github.com/n8n-io/nod/commit/b5ed9bd2bd2ef68a7509f5548734bffea4729c8b) (b5ed9bd)
- 从可重试查询中移除无效的 app\_actions.status 检查。[commit](https://github.com/n8n-io/nod/commit/0e56282c469206c79404560f2601fbda4247c42f) (0e56282)
- 处理 PR #1566 评审发现并修复 CI 测试。[commit](https://github.com/n8n-io/nod/commit/df7b23f9cb998a84b3813423609e81a7ee29c479) (df7b23f)
- 改进突发任务分发、失败任务账本上限和聊天卡片体验。[commit](https://github.com/n8n-io/nod/commit/b9fdf37b7e843f7098dc8765bab4ff8d6824bc2e) (b9fdf37)
- 添加持久轮次租约、卡片交互、唤醒检查和版本化技能覆盖。[commit](https://github.com/n8n-io/nod/commit/705151bd52fb547158464b3a997a32286399b7b9) (705151b)

[完整更新日志](https://github.com/n8n-io/nod/compare/nod-v0.10.0...f4497ca632e1a4cbfb3412730a297e74a210df34)

<details>
<summary>构建详情</summary>

源：`f4497ca632e1a4cbfb3412730a297e74a210df34`
上一版本：`nod-v0.10.0`

</details>

## 0.10.0 - 2026-11-26

### 破坏性变更

- **browser：** 一个浏览器，每个会话一个窗口。[#1545](https://github.com/n8n-io/nod/pull/1545) (558caa0)

### 新功能

- **cards：** 卡片选择改为先选后发，添加航班行程时间线和对比链接。[commit](https://github.com/n8n-io/nod/commit/0cc62532d99bfb78ba5d311148caf891fc5c0d83) (0cc6253)
- **cards：** 向卡片添加存储的 OpenStreetMap 地图、对比和航空公司图片。[commit](https://github.com/n8n-io/nod/commit/38eb1975fc33cb032b8d5567c09d8b0d82e15fc1) (38eb197)
- **cards：** 添加卡片模式库、可点击选项和条目图片。[commit](https://github.com/n8n-io/nod/commit/13104443fb003d57b45e67b3ca45e71828014115) (1310444)
- **chat：** 改进突发处理、任务速度和卡片体验。[commit](https://github.com/n8n-io/nod/commit/81c7004ed00700350116fdeafbd89d539ffdcf83) (81c7004)
- **evals：** 添加场景分片、分片合并和并行 CI 矩阵。[commit](https://github.com/n8n-io/nod/commit/2a03ffd7915b8771c2696fb37d906a19fc251156) (2a03ffd)
- **chat：** 将结构化回复引导至卡片，优化卡片布局并更新视觉评估。[commit](https://github.com/n8n-io/nod/commit/fb91311878bdc4470b962624ef9d3a698dfa156e) (fb91311)
- **chat：** 使用列表、日程、详情和对比卡片作答。[commit](https://github.com/n8n-io/nod/commit/e0f926da7cd9ddeeeeedc878b327cc573dc7682b) (e0f926d)
- **apps：** 在应用登录前展示如何保持控制权。[#1492](https://github.com/n8n-io/nod/pull/1492) (04b8b68)
- **analytics：** 为失败的模型轮次记录固定失败类别和 HTTP 状态。[#1543](https://github.com/n8n-io/nod/pull/1543) (9e64bda)

### 修复

- 处理 PR #1542 在卡片、运行时、任务和评估方面的评审发现。[commit](https://github.com/n8n-io/nod/commit/1a382f644835f9fefb4cfdb6b72681f23368b9c4) (1a382f6)
- 统一卡片选择状态、恢复运行时守卫并共享后台可见性 SQL。[commit](https://github.com/n8n-io/nod/commit/797cc574192264ce3a80458259e8ac21d2c0afd2) (797cc57)
- **channels：** 投递预订照片时将卡片外壳排除在消息附件之外。[commit](https://github.com/n8n-io/nod/commit/ead857977147ddea36357ff3ff7a13532363dc8c) (ead8579)
- **chat：** 仅将匹配选项的卡片回复视为已回答。[commit](https://github.com/n8n-io/nod/commit/6d1024b763155fdb4192d2ebe8a1100621e75830) (6d1024b)
- 隔离地图瓦片中止、收紧回复/子代理/批处理守卫，并在后台上下文中包含父轮次。[commit](https://github.com/n8n-io/nod/commit/7b24057825cc4c36e09bd94a17afaa60b4f94075) (7b24057)
- **chat：** 默认让每个短列表和对比卡片可选择。[commit](https://github.com/n8n-io/nod/commit/d7e35170fbe038dfebc253899bb2369a95f8895f) (d7e3517)
- **chat：** 在路由任务的 Working 中省略重复的 TaskMark 加载动画。[commit](https://github.com/n8n-io/nod/commit/f34314d9e69082a182a6228d794ba6917566b016) (f34314d)
- 处理 PR #1542 剩余的评审发现。[commit](https://github.com/n8n-io/nod/commit/402c7935f836ae458d1d78f96f59e57c43ed513f) (402c793)
- **trust：** 以中等努力检查，否则使用模型的第一个努力级别。[commit](https://github.com/n8n-io/nod/commit/13e372a184bf9b379e5e499591e31c6bcd5c6520) (13e372a)
- **approvals：** 浏览器步骤请求批准前，先读取所有者较新的消息。[commit](https://github.com/n8n-io/nod/commit/b8d521136bcb968db7f018a91e03209ea4b80427) (b8d5211)
- 处理 PR #1542 在卡片