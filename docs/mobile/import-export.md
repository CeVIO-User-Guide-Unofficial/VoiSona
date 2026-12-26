原文：[ファイルを開く・保存する](https://manual.voisona.com/ja/song/ios/2b6e9bc7efb18016a80cc039be7c4402)

---

# 打开与保存文件

## 新建、打开与保存工程

在起始页轻点「新建工程」，或轻点文件列表中的工程继续编辑。通过上下文菜单可重命名、删除或复制工程。

![工程列表和上下文菜单](images/11_01_866f25b4.png)

移动版工程的扩展名为 **.tsmsln**。回到起始页、切到后台或正常退出应用时会自动保存，无需手动保存。

| 系统 | 工程位置 | 导出位置 |
| --- | --- | --- |
| iOS / iPadOS | 文件 → 我的 iPhone 或 iPad → VoiSona → Projects | 文件 → 浏览 → VoiSona |
| Android | Documents → VoiSona → Projects | Documents → VoiSona → Export |

在文件管理器中选择用 VoiSona 打开其他设备制作的 `.tsmsln`，工程便会加入起始页列表。三星设备无法打开时请看[常见问题](faq.md)。在 iOS 上至少独立启动一次应用，文件夹才会显示。

## 导入文件

轻点「菜单 → 导入」并选择文件。选择 MIDI、CCS 或 TSSLN 时会出现导入设置，可以指定要读取的轨道。

![导入设置](images/11_02_28c610af.png)

| 格式 | 读取的内容 |
| --- | --- |
| CCS / CCST | CeVIO Creative Studio 或 CeVIO AI 的工程或单轨数据 |
| MusicXML / MXL | 未压缩或压缩的乐谱 |
| MIDI | 音乐事件，可选择轨道 |
| TSSPRJ / TSSLN | VoiSona 工程。电脑版 TSSLN 的音频轨道无法导入 |
| UST / SVP | UTAU 歌唱数据或 Synthesizer V 工程 |

## 读取音频

独立运行时，点切换图标显示音频轨道，轻点轨道上的「＋」并选择文件。打开轨道的上下文菜单可以静音、调节音量或移除音频。

![显示音频轨道并载入文件（3）](images/11_03_7ea8247d.png)

![显示音频轨道并载入文件（4）](images/11_04_f219fcea.png)

![显示音频轨道并载入文件（5）](images/11_05_3df350fc.png)

![显示音频轨道并载入文件（6）](images/11_06_0d3ed84b.png)

## 导出文件

轻点「菜单 → 导出」，填写文件名并选择格式，再轻点「导出」。

![设置导出文件（7）](images/11_07_1d899158.png)

![设置导出文件（8）](images/11_08_db427512.png)

![设置导出文件（9）](images/11_09_96a0f791.png)

- **TSSPRJ** 保留 VoiSona 工程及选用的声库。
- **CCS / CCST** 供 CeVIO Creative Studio 和 CeVIO AI 使用。
- **XML / MIDI** 导出乐谱或音乐事件，不含调声参数。
- **WAV** 导出合成音频。勾选「将时机信息输出为文本」可同时生成 Lab 文件。
