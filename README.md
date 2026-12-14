<div align="center">

# 听澜字幕

在电脑、手机和平板上实时看双语字幕。支持离线英译中、DeepSeek 翻译和透明悬浮字幕。

[![下载安卓 APK](https://img.shields.io/badge/Android-下载_APK-167D62?style=for-the-badge&logo=android&logoColor=white)](https://github.com/TaKuu233/Tinglan-Subtitle/releases/download/android-v1.0.0-beta.2/Tinglan-1.0.0-beta2-arm64-v8a.apk)
[![下载 Windows 通用版](https://img.shields.io/badge/Windows-通用版_EXE-1962BD?style=for-the-badge)](https://github.com/TaKuu233/Tinglan-Subtitle/releases/download/v1.0.0/CPU-Tinglan-v1.0.0-Win64.exe)
[![下载 NVIDIA 版](https://img.shields.io/badge/Windows-NVIDIA_版_EXE-436E16?style=for-the-badge&logo=nvidia&logoColor=white)](https://github.com/TaKuu233/Tinglan-Subtitle/releases/download/v1.0.0/GPU-NVIDIA-Tinglan-v1.0.0-Win64.exe)

[全部版本与更新说明](https://github.com/TaKuu233/Tinglan-Subtitle/releases)　·　[快速上手](#快速上手)　·　[反馈问题](https://github.com/TaKuu233/Tinglan-Subtitle/issues)

</div>

## 下载安装包

| 设备 | 点击下载 | 文件大小 |
| --- | --- | ---: |
| Android 10 及以上的 ARM64 手机或平板 | [安卓 Beta 2 · APK](https://github.com/TaKuu233/Tinglan-Subtitle/releases/download/android-v1.0.0-beta.2/Tinglan-1.0.0-beta2-arm64-v8a.apk) | 361 MiB |
| Windows x64，不确定显卡型号时选这一项 | [通用版 1.0.0 · EXE](https://github.com/TaKuu233/Tinglan-Subtitle/releases/download/v1.0.0/CPU-Tinglan-v1.0.0-Win64.exe) | 371 MiB |
| Windows x64，配有支持 CUDA 12 的 NVIDIA 显卡 | [NVIDIA 版 1.0.0 · EXE](https://github.com/TaKuu233/Tinglan-Subtitle/releases/download/v1.0.0/GPU-NVIDIA-Tinglan-v1.0.0-Win64.exe) | 1,631 MiB |

每台设备只需安装一个版本。安装包已包含离线模型，第一次使用建议选择「本地英译中」。

## 界面预览

<table>
<tr><th>Windows</th><th>安卓手机</th><th>安卓平板</th></tr>
<tr><td width="40%"><img src="images/windows.png" alt="Windows 主窗口"></td><td width="20%"><img src="images/phone.png" alt="手机界面"></td><td width="40%"><img src="images/tablet.png" alt="平板横屏界面"></td></tr>
</table>

## 快速上手

### Android 手机与平板

安卓 Beta 2 已通过模拟器测试，真机表现可能因设备和播放器而异。已安装 Beta 1 时可直接覆盖更新。

1. 安装 APK，打开听澜，按提示允许悬浮窗和通知。
2. 选择「设备内播放」和「本地英译中」，点「开始翻译」，按系统提示授权后切回视频。
3. 想移动字幕时，展开听澜通知，点「移动字幕」，收起通知栏。拖动提示框，松手自动保存，随后可以继续点击播放器。

**左右拖不动？** 在「字幕位置与宽度」把宽度调到 70% 再试。没有通知时，回到听澜点「在视频上拖动字幕」。部分播放器会限制设备内音频采集。

### Windows 电脑

1. 运行下载的安装包，点击「安装并打开」。
2. 播放一段英语视频，确认主窗口右上角的音量条在动。
3. 选择「本地英译中」，点击「开始翻译」。首次加载模型需要一点时间。
4. 选择「只显示译文」或「双语对照」。在「字幕样式与位置」里可以调整字号、颜色和显示区域。

最小化主窗口后，字幕会继续显示。点击「停止翻译」即可停止采集声音。

## 选择翻译方式

- **本地英译中**适合英语视频。语音识别和翻译都在本机完成，无需密钥。
- **DeepSeek 翻译**适合日语、韩语等外语内容。语音在本机识别，当前和上一段文字会发送给 DeepSeek。请使用自己的 API 密钥，[费用按用量计算](https://api-docs.deepseek.com/quick_start/pricing/)。Windows 版保存的密钥可通过「更换密钥」留空确认来删除。

Windows 版采集默认输出设备的声音，其他应用同时播放的声音也可能进入字幕。使用在线翻译前，请留意音频中是否包含私人信息。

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
