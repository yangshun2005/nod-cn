# 文档媒体

Trust and Vault 导览及五张截图使用当前应用组件和合成 API 数据：四张来自 Usage，一张来自 Vault。截图过程不涉及后端、模型连接或已连接账户。私有值字段保持为空。导览中声明模型检查可能出错。

在仓库根目录、依赖已安装的情况下：

```sh
pnpm run build
node docs/media/capture.mjs
node docs/media/compose.mjs
```

截图需要 Google Chrome。若路径与 macOS 默认值不同，请设置 `NOD_MEDIA_CHROME`。该命令将临时文件写入 `.local/nod-media`。遇到页面错误、未知 API 请求或旧产品名时会拒绝执行。

合成需要 macOS `say`（Daniel 语音）及 `ffmpeg`。它用同一语音逐句录制，添加匹配字幕，并以短暂淡入淡出拼接完整场景。它不会在已有视频上叠加标签。

要选择其他输出文件夹，将其作为两个命令的第一个参数传入。`compose.mjs` 的第二个参数选择视频资源文件夹。视觉审核后，将输出 `screens` 文件夹中的五个 PNG 文件复制到 `docs/src/assets/screens`。

其他截图和横幅保留原有合成内容。其文本编辑使用应用字体，并移动后续文本以保持正常词间距。

用 OCR 验证结果，然后逐一审核每张截图、每个视频场景、每个转场、字幕及浏览器播放。运行 `pnpm --dir docs build` 检查站点及其链接。Fixture 检查不能证明实际登录或支付完成。