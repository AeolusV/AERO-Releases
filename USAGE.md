# 使用 AERO

**简体中文** · [English](USAGE.en.md) · [返回介绍](README.md)

## 安装与启动

应用包即将开放。以下步骤适用于已取得作者提供的应用包的用户。[查看官网](https://aeolusv.github.io/AERO-Releases/)。

1. 打开并登录 Codex Desktop。
2. 准备作者提供的 Windows x64 ZIP 和同名 `.sha256` 文件。
3. 完整解压应用包，保留包内所有文件，打开 `AERO.exe`。

无需另外安装 Node.js。Beta 尚未签名，遇到 Windows 提示时先核对文件来源。可在 PowerShell 中运行 `Get-FileHash -LiteralPath '安装包的完整路径.zip' -Algorithm SHA256`，与 `.sha256` 中的值比较。

![完整控制栏](images/full-bar.png)

更新时，先从托盘退出旧版，再将新版完整解压到新文件夹后打开。已有外观和语音设置会保留。

## 查看和切换任务

想先试试？打开[官网交互](https://aeolusv.github.io/AERO-Releases/#bar)，或看[网页操作图解](https://aeolusv.github.io/AERO-Releases/guide.html#web-lights)。以下步骤适用于 Windows 桌面应用。

| 灯色 | 含义 |
| --- | --- |
| 白色 | 空闲，暂时没有进行中的任务 |
| 蓝色 | 工作中，Codex 正在处理任务 |
| 绿色 | 已完成，可以回去查看结果 |
| 黄色 | 等待你的输入或批准 |
| 粉色 | 任务遇到问题，需要查看 |

悬停查看工作区与任务名称，点击任务灯回到对应对话。灯色可以在设置中自选。

![迷你状态栏](images/mini-bar.png)

点击完整栏右侧的收起按钮进入迷你栏，再点迷你栏最右侧按钮展开。两种形态都能拖动，也可以吸附在屏幕边缘。

## 调成你喜欢的样子

在「外观」中选择明暗、界面密度、声音与灯色。在「控件」中拖动左侧手柄排序，用右侧开关决定显示哪些操作。

![外观设置](images/appearance.png)

![控件排序](images/controls.png)

## Hey Codex

1. 在 Codex Desktop 中将 Voice 快捷键设为 `Ctrl+Shift+V`。
2. 打开 AERO「设置 → 语音」，点击「准备语音」，等待所需文件下载完成。
3. 选择正在使用的麦克风，唤醒词填入 `Hey Codex`。
4. 暂停监听并结束 Codex Voice，再点击「试试唤醒」。准备好后，在 30 秒内说出唤醒词；看到「听到了」即可。这一步只试听。
5. 开启「聆听」开关，说声 Hey Codex。AERO 会暂停监听、让出麦克风，并打开 Codex Voice。

![首次准备语音](images/voice-setup.png)

聊完后点击「重新监听」。也可以将「对话结束后」设为「自动」；AERO 确认对话结束后会再次聆听，无法确认时保持暂停，仍可手动开启。

![麦克风与聆听设置](images/voice.png)

AERO 在本地识别唤醒词，不上传音频，也不消耗 Codex 额度；默认不保存录音或日常转写。Codex Voice 对话需要联网，并按 Codex 自身的额度使用。

已有语音文件时，可在「更多设置」选择已安装 Vosk、sounddevice 的 Python 与解压后的英文模型文件夹。模型来源为 [Vosk 官方](https://alphacephei.com/vosk/models)，英文模型为 `vosk-model-small-en-us-0.15`。首次自动准备会下载模型及其所需运行文件。

## 托盘与退出

关闭悬浮栏后，AERO 留在系统托盘，已开启的监听继续运行。右键托盘图标可以找回控制栏、打开语音或退出。退出 AERO 后，监听也随之停止。

## 需要帮助？

连接不上时，先确认 Codex 已打开并登录。听不到唤醒词时，暂停监听、重选麦克风，再试听。显示“听到了”但未打开 Voice 时，检查是否只在试听，以及 Codex 的快捷键是否正确。

若提示应用文件损坏或已被修改，请联系作者重新获取应用包并完整解压。不要把不同版本的文件混在一起，也不要关闭系统安全保护。

问题可在本仓库的 Issues 中反馈，请附 Windows、Codex、AERO 版本与具体情况，无需提供登录文件或私人对话。

## 使用许可

仅授权使用作者发布的未修改版本与必要的自用备份。未经作者书面授权，不得修改、改写、分发、重新封装或逆向受保护的原创实现；法律明确允许的行为除外。完整条款见 [LICENSE](LICENSE)。应用内可在「设置 → 连接 → 使用许可」中查看。
