---
title: 功能视频
description: 制作一段短视频，展示真实 Nod 界面中的新功能，并附到你的 Pull Request 中。
sidebar:
  order: 9
---

本页说明如何为你构建的功能制作一段短视频，让评审者和用户看到它的实际效果。

功能视频是一段 20 到 30 秒的正方形短片。它展示真实 Nod 界面（使用虚构数据）、光标操作一次你的功能，以及一句简短标题。当你的 Pull Request 新增或修改了用户可见的内容时，制作一段。Bug 修复不需要。

## 工作原理

```mermaid
flowchart LR
  code[你的分支]:::accent --> capture[用虚构数据<br/>截取真实界面]
  capture --> page[描述节拍<br/>标题、点击、时序]
  page --> render[渲染每一帧<br/>和音乐]:::go
  render --> pr[将 MP4 附到<br/>你的 Pull Request]:::muted
```

视频基于你分支自己的前端构建。脚本无需服务器、数据库或账号即可运行它，从虚构数据文件应答请求，点击操作你的功能并截图。第二个脚本在这些截图上做动画并渲染视频。全程不录屏，因此不会有任何隐私内容混入。

## 开始之前

你需要：

- 按[为 Nod 做贡献](/contribute/#set-up-a-development-copy)设置好仓库，并安装依赖；
- [ffmpeg](https://ffmpeg.org/download.html)；
- Chrome 或 Chromium；
- zsh（macOS 自带）；
- 网络连接，因为视频会加载 n8n 品牌字体。

## 用编码代理制作视频

仓库在 `.claude/skills/feature-video` 中包含一个代理技能 `feature-video`。它包含完整说明、模板和脚本。

1. 在你的功能分支上，用 Claude Code 打开仓库。
2. 请求视频，例如 `/feature-video for the Run now button on schedules`。
3. 查看结果。确认每个界面都是你功能发布时的样子，且每项陈述都属实。
4. 将 MP4 拖入 Pull Request 描述的 **Summary** 中。

其他编码代理也可遵循相同说明。让你的代理阅读 `.claude/skills/feature-video/SKILL.md`。

你不必记得请求功能视频。仓库的代理说明要求编码代理在为用户可见的功能打开 Pull Request 之前主动提供一段视频。只有你同意时它才会制作。单独的修复、重构和文档 PR 不需要视频。

代理在临时文件夹中工作。截图、页面和视频绝不会进入仓库。

## 好视频应展示什么

- **真实界面。** 界面来自你的分支，保持真实尺寸。不做任何重绘。
- **每个功能一个动作。** 用一次点击说明它，以及 Nod 随后显示什么。
- **仅使用虚构数据。** 不含真实账号、邮箱、密钥或私密内容。参见 [Pull Request](/contribute/pull-requests/#prepare-the-pull-request)。
- **陈述属实。** 只有你亲眼见过 Nod 完成某项任务，才展示它完成该任务。
- **重要的限制。** 如果功能是预览版或需要某些条件，在视频中说明。

## 发布视频

编码代理会尝试为每个桌面发布版本制作视频。它使用草稿亮点，并截取 `desktop/release.json` 中确切的源代码提交。不需要已发布的版本或标签。CI 会检查任何已保存的视频元数据，并将审核过的 URL 随发布说明一起发布。CI 不运行模型，也不创建视频。

如果视频不符合技能的质量标准，或无法制作或上传，发布将继续使用文字说明。代理会保留 `video: null`，并在 PR 中说明具体原因，不含私密内容。它会从 PR 描述中移除被拒绝的视频。质量标准保持不变，视频失败不会延迟发布。

仅包含修复的发布版本也获得同样的视觉用心。其开场画面清楚展示改进。它展示两到三个具体修复，并邀请用户更新。真实截图展示可见的修正。没有可用界面的修复使用动画文字摘要。视频不得声称新功能，也不得声称不支持的速度或安全改进。

完整的准备和审核步骤参见[制作发布视频](/contribute/desktop-releases/#make-the-release-video)。代理将 MP4 附到授权的发布 PR。这不授权合并或发布该版本。

你也可以请求已发布版本的视频，例如 `/feature-video for the v0.7.4 release`。该视频使用其已发布的亮点和标签。