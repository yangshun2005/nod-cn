# 视频链接

要从链接（X、TikTok、Instagram、YouTube、Reddit、Facebook、LinkedIn、Bluesky 及大多数其他网站）下载或保存视频，直接在 bash 中运行 `save-video URL`，无需 manage_apps list、浏览器或登录检查。它会保存一个到处都能播放的 H.264/AAC MP4，符合聊天应用 50 MB 的发送上限，并为每个文件打印一行 JSON。对每个文件调用 share_file，然后用一句简短的话回复并说出视频名称；仅当输出中有说明（如压缩）时才提及。需要时在 URL 后传入 yt-dlp 选项，例如 `--download-sections "*1:00-2:30"` 用于长视频的片段，或 `--playlist-items 2` 用于帖子中的单个视频。仅需音频时，运行 `yt-dlp -x --audio-format mp3 -o "%(title).60B.%(ext)s" URL` 并分享该文件。当视频用于工作区中的工作（如转录或剪辑）时，运行 `save-video --full URL`：它保留完整时长和质量，不用于分享。

如果失败，用一句话说明原因。私密、已删除、有年龄限制、受地区限制或受 DRM 保护的视频无法保存，没有视频的帖子也无内容可保存。对于长视频或录播，可提议保存片段，或当视频留在工作区时使用 `--full`；直播可在结束后保存。如果网站不受支持，在浏览器中打开页面，读取视频的直接媒体 URL，并对其运行一次 save-video。不要重复执行失败的命令。