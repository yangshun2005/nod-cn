# 本地语音组件

独立音素处理器使用 Spellophone 0.2.1 和 eSpeak NG 1.52.0，以 GPL-3.0-or-later 许可发布。它接收文本和语言，在标准输出返回 JSON 音素字符串。输入为标准输入上的一个 JSON 对象，包含 `text` 和 `voice`（`en-us`、`en-gb`、`es`、`fr-fr`、`hi` 或 `it`）。处理器源码位于 `../../src/providers/local-speech/phonemizer-worker.ts`。该处理器以 GPL-3.0-or-later 分发；应用根目录的 Apache-2.0 许可不替代其第三方组件的许可。

Spellophone 版权归 Spelling Creator 所有，2026 年。eSpeak NG 版权归其贡献者所有，包括 Jonathan Duddington 和 Reece H. Dunn；其源码中各文件保留各自的版权和许可声明。这些组件不提供任何担保。你可以依据随附的 `GPL-3.0.txt` 条款复制、修改和再分发它们。

完整的对应源码随本声明一同提供：

- `spellophone-source.tar.gz`：Spellophone 源码、C 胶水代码、构建脚本、依赖锁文件和构建说明，提交为 `6d51a872d54a773e4969d7130fdaed665b2d6d18`。
- `espeak-ng-source.tar.gz`：eSpeak NG 1.52.0 源码，提交为 `4870adfa25b1a32b4361592f1be8a40337c58d6c`。
- `sources.json`：打包时校验的固定源码 URL、大小和 SHA-256 哈希。

要重新构建 Spellophone，解压其归档，将解压后的 eSpeak NG 源码放到 `vendor/espeak-ng`，用 `patch -d vendor/espeak-ng -p1 < vendor/patches/0001-deterministic-dictionary-compile.patch` 应用随附的确定性词典补丁，安装 `mise.toml` 中声明的工具链，运行 `pnpm install --frozen-lockfile`，然后运行 `pnpm --filter @spelling-creator/spellophone build`。上游发布版本使用 Emscripten 6.0.12 和 Node.js 24。捆绑的处理器可作为普通 TypeScript 修改，并用 Node.js 和捆绑的 `tsx` 加载器启动。在签名应用之外运行修改后的处理器无需代码签名密钥。

Spellophone 0.2.1 的 npm 来源记录将其发布归档绑定到上述源码提交：https://registry.npmjs.org/-/npm/v1/attestations/@spelling-creator%2fspellophone@0.2.1。上游构建文档：https://github.com/Spelling-Creator/spellophone/tree/6d51a872d54a773e4969d7130fdaed665b2d6d18。

本地推理运行时另行使用 Transformers.js 和 ONNX Runtime（Apache-2.0 和 MIT）、Kokoro 模型和语音（Apache-2.0）、Whisper 模型权重（MIT）以及 vozz 葡萄牙语音素化（Apache-2.0）。其包许可保留在 `engine/node_modules` 旁；模型版本和校验和声明在 `src/providers/local-speech/models.ts` 中。模型仅在启用本地语音时下载。本声明仅限本地语音功能，并非应用的完整清单。

法语 `ff_siwis` 语音经 Kokoro 语音卡标识源自 SIWIS French Speech Synthesis Database，2016。署名：Junichi Yamagishi、Pierre-Edouard Honnet、Philip Garner 和 Alexandros Lazaridis（2017），University of Edinburgh, Centre for Speech Technology Research，https://doi.org/10.7488/ds/1705。该数据集以 Creative Commons Attribution 4.0 International 许可发布：https://creativecommons.org/licenses/by/4.0/。不提供任何担保。该语音是派生的模型表示；nod 原样下载上游语音权重，不分发原始录音。上游语音卡：https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md。