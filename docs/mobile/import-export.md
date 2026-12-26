# [打开与保存文件](https://manual.voisona.com/ja/song/ios/2b6e9bc7efb18016a80cc039be7c4402)

可以读取 VoiSona 或其他应用创建的文件，也可以导出正在编辑的数据。

## 新建工程

新建工程并开始编辑。

1. 轻点起始画面的「新建工程」。

将创建新工程。

## 打开文件（.tsmsln）

可以打开已保存的文件继续编辑。

1. 在起始画面的文件列表中轻点要打开的文件。

将打开所选文件。

!!! info
    也可以从上下文菜单重命名、删除或复制文件。

![](images/11_01_866f25b4.png)

## 保存文件（.tsmsln）

编辑内容会在特定时机自动保存，无需手动保存。

自动保存的时机如下。

- 应用转入后台时（回到主屏幕时）
- 返回起始画面时
- 完全退出应用时

也可以在设备的文件管理应用中查看已保存的工程文件。

- iOS/iPadOS：打开「文件」应用，进入「我的 iPhone（或 iPad）」>「VoiSona」>「Projects」文件夹。
- Android：打开设备的文件管理应用，进入「Documents」>「VoiSona」>「Projects」文件夹。

从文件管理应用等选择用「VoiSona」打开电脑版或其他设备创建的 .tsmsln 文件，该文件就会添加到起始画面的文件列表中。

!!! info
    在 Galaxy（Samsung）设备的「我的文件」应用中，可能无法使用 VoiSona 打开 .tsmsln 文件。这种情况下请参阅[这里](faq.md#android)。

## 导入文件

可以导入其他工程或其他应用程序创建的文件。

1. 轻点「菜单」按钮，选择「导入」。

2. 选择文件。

将显示导入文件的内容。

![](images/11_02_28c610af.png)

!!! info
    选择 MIDI、CCS 或 tssln 文件时会显示导入设置画面。

!!! info "可导入的文件格式"
    - **CCS**：CeVIO Creative Studio、CeVIO AI 以工程为单位保存的文件。有多条轨道时可以选择要读取的轨道。
    - **CCST**：CeVIO Creative Studio、CeVIO AI 以轨道为单位保存的文件。
    - **MusicXML**：MusicXML 格式的乐谱数据文件。也支持压缩格式（.mxl）。
    - **MIDI**：MIDI 格式的音乐数据文件。有多条轨道时可以选择要读取的轨道。
    - **tssprj**：VoiSona 专用格式的工程文件。
    - **tssln**：电脑版 VoiSona 专用格式的工程文件。有多条轨道时可以选择要读取的轨道。无法读取音频轨道。
    - **UST**：UTAU 的歌唱数据文件。
    - **SVP**：Synthesizer V 的工程文件。

## 读取音频文件

独立运行时，可以将音频文件读入音频轨道。

!!! info
    轻点切换图标可以显示或隐藏音频轨道。

![](images/11_03_7ea8247d.png)

1. 轻点音频轨道上的「＋」按钮。

![](images/11_04_f219fcea.png)

2. 选择文件。

音频文件将被读入。

![](images/11_05_3df350fc.png)

!!! info
    轻点「上下文菜单」按钮可以切换静音、调整音量和删除音频。

![](images/11_06_0d3ed84b.png)

## 导出文件

可以导出文件，供其他工程或其他应用程序使用。

1. 轻点「菜单」按钮，选择「导出」。

![](images/11_07_1d899158.png)

2. 在设置画面指定文件名、文件格式等，轻点「导出」。

导出的文件将保存在以下位置。

- iOS/iPadOS：「文件」应用中「浏览」下的「VoiSona」文件夹
- Android：设备文件管理应用中的「Documents」>「VoiSona」>「Export」文件夹

![](images/11_08_db427512.png)

!!! info
    独立启动一次 VoiSona 后，iOS/iPadOS 的「文件」应用中就会显示「VoiSona」文件夹。

![](images/11_09_96a0f791.png)

!!! info "可导出的文件格式"
    - **TSSPRJ**：VoiSona 专用格式的工程文件。也会保存所选的声库。
    - **CCS**：CeVIO Creative Studio、CeVIO AI 的工程文件。
    - **CCST**：CeVIO Creative Studio、CeVIO AI 的工程文件。
    - **XML**：MusicXML 格式的乐谱数据文件。不输出调整参数等。
    - **MIDI**：MIDI 格式的音乐数据文件。不输出调整参数等。
    - **WAV**：合成声音的波形。勾选「将时机信息输出为文本」还可以同时输出 Lab 文件。
