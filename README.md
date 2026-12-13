# 听澜字幕

在 Windows 上看外语视频或直播时，把电脑正在播放的声音实时翻译成中文字幕。支持双语对照，字幕可以悬浮在播放器上方。

## 下载 Windows 版

两个版本都包含语音识别和英译中模型。**只需安装一个版本。不确定显卡型号时，选 CPU 版。**

| 版本 | 适用电脑 |
| --- | --- |
| **CPU 通用版** | Windows x64，使用处理器识别语音 |
| **GPU 加速版** | 有兼容 CUDA 12 的 NVIDIA 显卡，优先尝试显卡加速 |

[前往 Releases 下载安装包和 SHA-256 校验文件](https://github.com/TaKuu233/Tinglan-Subtitle/releases)

在最新版本的 **Assets** 中，选择以 `CPU-` 或 `GPU-NVIDIA-` 开头的 `.exe` 文件。GitHub 自动生成的 Source code 压缩包只包含公开资料。

## 开始使用

1. 运行下载的安装包，点击「安装并打开」。
2. 播放一段英语视频，确认主窗口右上角的音量条在动。
3. 选择「本地英译中」，点击「开始翻译」。首次加载模型需要一点时间。
4. 选择「只显示译文」或「双语对照」。在「字幕样式与位置」里可以调整字号、颜色和显示区域。

最小化主窗口后，字幕会继续显示。点击「停止翻译」即可停止采集声音。

## 选择翻译方式

- **本地英译中**适合英语视频。语音识别和翻译都在本机完成，无需密钥。
- **DeepSeek 翻译**适合日语、韩语等外语内容。语音在本机识别，当前和上一段文字会发送给 DeepSeek。请使用自己的 API 密钥，[费用按用量计算](https://api-docs.deepseek.com/quick_start/pricing/)。保存的密钥可通过「更换密钥」留空确认来删除。

程序采集 Windows 默认输出设备的声音，其他应用同时播放的声音也可能进入字幕。使用在线翻译前，请留意音频中是否包含私人信息。

## 常见问题

**听得见声音，却没有字幕？** 确认播放器使用默认耳机或扬声器。切换设备后，停止再重新开始翻译。

**装了 GPU 版却显示 CPU？** 显卡初始化失败时，程序会尝试用 CPU 识别。可检查显卡型号和驱动。两个版本共用安装目录，切换版本前请先退出程序。

**如何反馈问题？** 请在 [Issues](https://github.com/TaKuu233/Tinglan-Subtitle/issues) 说明 Windows 版本、安装包名称和复现步骤。请移除密钥和私人字幕。

---

由 **TaKu233** 发布。本仓库提供软件说明和安装包，应用源码未公开。第三方许可随安装包提供。

<details>
<summary>第三方组件与许可</summary>

- 语音分段改编自 [LiveTranslate](https://github.com/TheDeathDragon/LiveTranslate/tree/190ef027f38e577b0d2ecd06058ff6cbd236496b)，© 2025 Shiro，MIT。详见 desktop/LICENSE-LiveTranslate.txt。
- [Silero VAD](https://github.com/snakers4/silero-vad)、[Whisper](https://github.com/openai/whisper)、[faster-whisper](https://github.com/SYSTRAN/faster-whisper) 与 [Whisper base 转换模型](https://huggingface.co/Systran/faster-whisper-base) 用于语音识别和分段。
- [OPUS-MT 英译中量化模型](https://huggingface.co/Zoowr/opus-mt-en-zh-ct2-int8) 来自 Helsinki-NLP，Apache 2.0，见 models/opus-en-zh/LICENSE。
- 界面动态加载 Qt、PySide6、Shiboken 6.10.3，采用 LGPL v3。可替换兼容的动态库，并可为调试对这些库的修改进行逆向工程。[Qt 源码](https://download.qt.io/archive/qt/6.10/6.10.3/single/) · [Qt for Python 源码](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.10.3-src/)。
- 音视频组件包括 [PyAV](https://github.com/PyAV-Org/PyAV)、[FFmpeg](https://ffmpeg.org/download.html)、[soxr](https://sourceforge.net/projects/soxr/) 和 PyAudioWPatch。其他运行组件包括 Python、NumPy、SciPy、CTranslate2、ONNX Runtime、SentencePiece、HTTPX 及其依赖。组件许可保留在相应安装子目录。
- NVIDIA 版附带 CUDA 和 cuDNN 运行库，限本应用使用，相关权利归 NVIDIA 所有。使用时请遵守随附的 NVIDIA 许可，不得单独提取和再分发这些组件。

</details>
