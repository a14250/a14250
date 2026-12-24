<div align="center">

# 你好，我是归林

**物联网专业的大学生，正在写毕业论文；课余把手机、电脑、音箱和路由器之间那些不顺手的地方，做成能每天用的小工具。**

<sub>GitHub：@a14250</sub>

Kotlin · Jetpack Compose · Python · JavaScript / Electron · Windows / Android 双端 · 本地优先

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)

</div>

---

## 关于我

我是**归林**，物联网专业的大学生，目前正在写毕业论文。白天是普通用户，晚上是「这个软件要是能……就好了」的那种人——这个账号里的项目，基本都是这么来的：

- **先有需求，后有代码**：记录每次充电、整理本地曲库、剪多轨工程、把手机和电脑的声音投到音箱、出门在外管理家里的光猫，都是自己每天会用的东西。
- **本地优先**：数据尽量留在自己的设备上。续航记录仪没有账号、没有统计 SDK、没有联网上报；文件盒子和 Mi-aiplay 走的是局域网直连，不上云端；Melody Studio Pro 的音频解析与识别都在本地完成，音频文件不上传。
- **诚实标注边界**：能用的写清楚能用，Beta 就写 Beta，没调通的也会直接写进 README，不补点、不编数。

## 项目地图

| 项目 | 做什么 | 技术 | 协议 |
| --- | --- | --- | --- |
| [Melody-Studio-Pro](https://github.com/a14250/Melody-Studio-Pro) | 本地多轨音乐编辑器（Electron）：DAW、歌词引擎、离线 AI 歌词对齐、钢琴卷帘与混音台 | JavaScript · Electron | MIT |
| [Mi-aiplay](https://github.com/a14250/Mi-aiplay) | 局域网音频投送，支持手机和音箱同步播放（新增 Windows 桌面端 Beta） | Kotlin · Rust · egui | AGPL-3.0 |
| [song-keeper](https://github.com/a14250/song-keeper) | 本地歌曲去重选优 + 歌词 / 封面修复 | Python · Flask · mutagen | 非商业 |
| [song-keeper-win](https://github.com/a14250/song-keeper-win) | 音乐标签优选 Windows 版：Flask + Web UI，多线程批量修复 | Python · Flask | 未声明 |
| [qishui-music-automation](https://github.com/a14250/qishui-music-automation) | 汽水音乐自动看广告脚本 · Windows 控制台增强分支 | Python · ADB · scrcpy · OCR | 非商业 |
| [Coda-Android-Remake](https://github.com/a14250/Coda-Android-Remake) | Coda 音乐客户端的 Android 重写版 | Kotlin · Compose · ExoPlayer | AGPL-3.0 |
| [battery-tracker](https://github.com/a14250/battery-tracker) | 小米手机充电功率与续航记录仪 | Kotlin · Compose · Room | MIT |
| [lanbox](https://github.com/a14250/lanbox) | FTP / FTPS / SMB 客户端 + 本机文件共享 + 公网直链（Windows + Android） | Kotlin · Swing · Compose | MIT |
| [ZwrtManager](https://github.com/a14250/ZwrtManager) | ZWRT / ImmortalWrt 光猫管理 Android 客户端 | Java · Android WebView | MIT |

---

## 项目

### 🎹 Melody Studio Pro · 本地多轨音乐编辑器

> 轻量化本地音乐编辑器：多轨编排（DAW）+ 多格式歌词引擎 + 离线 AI 歌词打轴 + 12 个在线歌词源 + 钢琴卷帘 + 混音台。

<p align="center">
  <img src="https://raw.githubusercontent.com/a14250/Melody-Studio-Pro/main/docs/screenshots/main-dark.png" width="420" alt="Melody Studio Pro 主界面（深色）">
  <img src="https://raw.githubusercontent.com/a14250/Melody-Studio-Pro/main/docs/screenshots/lyrics-stage.png" width="420" alt="Melody Studio Pro 歌词舞台">
</p>

Electron 桌面应用（Windows 优先，macOS 也可打包），当前版本 2.3.2，MIT 协议。音频解析、歌词解析、标签读写都在本地完成；只有开启在线歌词源或手动在线检索时才联网获取歌词文本，音频文件不上传。

- **多轨编排**：音频轨 / MIDI 轨 / 歌词轨，片段拖拽、切割、变速、淡入淡出、音量包络、磁吸对齐轴，波形 / 频谱一键切换。
- **歌词引擎**：读写 MP3 / FLAC / M4A / OGG 等内嵌歌词，导入导出 LRC / SRT / VTT / TTML / YRC / QRC 等十几种格式。
- **离线 AI 打轴**：安装包内置 ffmpeg、whisper.cpp 与 SPW 离线打轴引擎（HTDemucs 人声分离 + HubertFA 逐字对齐），一键完成对齐、写回，并生成独立的人声 / 伴奏两条音轨。
- **钢琴卷帘 · 混音台 · 歌词舞台**：MIDI 可视化编辑与 10 种内置音色、推子 / 声像 / 电平表、Apple Music 风格全屏逐字歌词舞台；本地 HTTP API 提供 100 个命令。

`JavaScript` `Electron` `Web Audio` `MIT` · [仓库](https://github.com/a14250/Melody-Studio-Pro)

---

### 🏠 Mi-aiplay · 局域网音频投送

> 局域网音频投送：手机和音箱同步播放，本分支新增 Windows 桌面端 Beta。

<p align="center">
  <img src="https://raw.githubusercontent.com/a14250/Mi-aiplay/main/docs/assets/screenshots/fork/android-0.9.21-casting.png" width="300" alt="Mi-aiplay Android 0.9.21 真机界面：三台音箱同步投送中">
</p>

基于 [JasirVoriya/cozyting](https://github.com/JasirVoriya/cozyting) 的个人二次开发分支（AGPL-3.0-only），上游原名「窝爱听（CozyTing）」。**Android 端稳定可用，Windows 端 Beta。**

**本分支新增**

- **Windows 桌面投送端**：WASAPI 系统声音回环采集 + Media Foundation AAC-LC 编码，内置本地音乐文件播放器、内嵌歌词与本机同步出声。
- **闭环延迟对齐**：本机出声实时向音箱实测延迟收敛；麦克风声学探针用 FFT 互相关测端到端声延迟。
- **单连接预静音**：把建连到出声的多次往返合并成一次引导，消掉「有时要等十多秒才连上」的固定开销。

**继承自上游**：单 App 音频隔离、最多 63 台音箱同频同步、4 档延迟热切、Android 13+ 无线调试无感采集。已知限制（如左右立体声分离尚未调通）在 README 里写得很清楚。

`Kotlin` `Rust` `egui` `AGPL-3.0-only` · [仓库](https://github.com/a14250/Mi-aiplay) · [Releases](https://github.com/a14250/Mi-aiplay/releases)

---

### 🎵 音乐标签优选 · song-keeper

> 扫描本地歌曲文件夹，自动去重选优，顺手把歌词和封面的毛病一起修了。

<p align="center">
  <img src="https://raw.githubusercontent.com/a14250/song-keeper/main/docs/screenshots/home.webp" width="280" alt="音乐标签优选 Android 端深色首页截图">
</p>

Flask + mutagen 的本地 Web 工具，界面遵循 Apple Design 规范，提供 Windows EXE 与 Android APK 双端。在线兜底复用了 musicdl，**仅限非商业用途**。

- **去重选优**：按归一化「标题 + 艺人」分组，自动忽略 Live / 伴奏 / Remix / 翻唱等版本标注；组内按无损 > 高码率 > 低码率打分，选出最佳版本。
- **脏歌词修复**：字面 `\n` 还原成真换行、剥掉 `['...']` 这类 list repr 包裹、识别空占位并区分 LRC 时间轴 / 纯文本 / 纯音乐；纯音乐不强写无效文本。
- **在线兜底**：本地标签和同目录 `.lrc` / 图片都补不齐时，按「标题 + 艺人」查 8 个在线音源，匹配打分以歌名优先，取回后写回标签。
- **任务可续跑**：修复 / 删除 / 去重都是可暂停、可终止的后台任务，重启后标记「已中断 · 可继续」，跳过已成功曲目接着处理。

**Windows 版**：[song-keeper-win](https://github.com/a14250/song-keeper-win) —— 同名 Android App 的桌面版，Flask + Web UI；批量修复默认 4 线程并行，时间轴体检会采样音频判定词轴是否落在真实演唱上，证据不足时标「未验证」，不擅自改写、不自动换源。

`Python` `Flask` `mutagen` · [仓库](https://github.com/a14250/song-keeper) · [Windows 版](https://github.com/a14250/song-keeper-win)

---

### 🎧 汽水音乐自动化 · qishui-music-automation

> 面向 Windows 的汽水音乐桌面辅助控制台，USB / Wi-Fi 连接 Android 与 iPhone。

<p align="center">
  <img src="https://raw.githubusercontent.com/a14250/qishui-music-automation/main/assets/screenshot-light.webp" width="560" alt="汽水音乐自动化 v1.6.0 控制台界面">
</p>

基于 [guyue1337](https://github.com/guyue1337/qishui-music-automation) 上游 v1.4.0 的增强分支（当前 v1.6.0，沿用上游非商业使用许可），相对上游 15 个文件、+4529 / −452。

**本分支新增 / 修复**

- **实时画面**：基于 scrcpy v4.0 + PyAV 的 H.264 拉流解码，浏览器里实测端到端 15–41 ms；可直接在画面上轻点、长按、拖动滑动，坐标按手机真实像素换算。
- **可编辑点位表 + 页面 OCR**：14 个可点位置都能在控制台改名、取点、保存、恢复默认；页面按钮 OCR 单屏约 1–1.2 秒，带总开关，关掉后连截图都不做。
- **自愈能力**：熄屏 / 锁屏检测后自动点亮并重设常亮，假死自愈，无线调试断线自动重建 `adb forward`。

`Python` `ADB` `scrcpy` `PyAV` `OpenCV` `OCR` · [仓库](https://github.com/a14250/qishui-music-automation) · [Releases](https://github.com/a14250/qishui-music-automation/releases)

---

### 🎨 Coda 复刻版 · Coda-Android-Remake

> 把 SwiftUI 原生音乐客户端 Coda（iOS / macOS）源码级逆向，用 Kotlin + Jetpack Compose 重写为 Android 客户端。

<p align="center">
  <img src="https://raw.githubusercontent.com/a14250/Coda-Android-Remake/main/docs/screenshots/home.jpg" width="220" alt="Coda 复刻版首页">
  <img src="https://raw.githubusercontent.com/a14250/Coda-Android-Remake/main/docs/screenshots/player.jpg" width="220" alt="Coda 复刻版正在播放页">
  <img src="https://raw.githubusercontent.com/a14250/Coda-Android-Remake/main/docs/screenshots/sources.jpg" width="220" alt="Coda 复刻版音源与下载设置页">
</p>

v0.9.9，minSdk 26 / targetSdk 35，遵循 AGPL-3.0-or-later。

- **插件化音源**：沿用 Coda 插件规范（`coda.*` 运行时 API），每个插件跑在独立 JS 沙箱里，可安装、停用、卸载、切换；出厂不携带任何音源，由你自己导入插件包或插件源。
- **播放**：ExoPlayer + MediaSessionService，锁屏与通知栏四键、状态栏歌词、播放队列；取流与下载按音质档位梯度自动降档，并如实提示实际档位。
- **界面**：实时液态玻璃（磨砂 / 通透 / 实色三档，透明度与模糊半径可调）、封面取色、可拖动跟手的底部胶囊导航、深浅色适配。

`Kotlin` `Jetpack Compose` `ExoPlayer` `AGPL-3.0` · [仓库](https://github.com/a14250/Coda-Android-Remake)

---

### 🔋 续航记录仪 · Battery Tracker

> 插上电源就开始记，拔掉就出一份完整账单：充了多少 mAh、峰值功率多少、花了多久、温度怎么走。

<p align="center">
  <img src="https://raw.githubusercontent.com/a14250/battery-tracker/main/docs/screenshots/home.png" width="300" alt="续航记录仪首页截图">
</p>

小米手机专用（HyperOS / MIUI），纯 Kotlin + Jetpack Compose + Room 实现，单个 APK 约 17 MB，当前版本 1.43。实测机型：小米 17 Pro Max、小米 S1 Pro。

- **每秒一个采样点**，锁屏照采；一次充电就是一个会话，起止电量、耗时、充入 mAh、峰值 / 平均功率一目了然。
- **三条曲线**：功率、电流、温度分 Tab 查看；相邻两点间隔超过 8 秒视为采样中断，曲线直接断开，不补点也不编数。
- **多设备独立建档**：手机走实时读数，手表这类没有实时读数的设备可以手动补录。
- **两套备份**：本地文件夹（SAF 授权）与局域网 FTP，导出 JSON，可从备份列表直接恢复。

`Kotlin` `Jetpack Compose` `Room` `MIT` · [仓库](https://github.com/a14250/battery-tracker) · [下载](https://github.com/a14250/battery-tracker/releases)

---

### 📁 文件盒子 · LanBox

> 既是 FTP / FTPS / SMB 客户端，也能把自己设备上的文件夹共享给同一网络里的手机、电视、电脑；Windows 端还能给文件生成公网直链。

<p align="center">
  <img src="https://raw.githubusercontent.com/a14250/lanbox/main/docs/screenshots/windows-share.png" width="540" alt="文件盒子 Windows 端「我的共享」界面">
  <img src="https://raw.githubusercontent.com/a14250/lanbox/main/docs/screenshots/android-share.png" width="190" alt="文件盒子 Android 端「我的共享」界面">
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/a14250/lanbox/main/docs/screenshots/windows-link.png" width="540" alt="文件盒子 Windows v3.7.3 公网直链界面">
</p>

Windows 桌面端（v3.7.3）+ Android 端（v2.9.2），两端都是原生 Kotlin：桌面用 Swing，手机用 Jetpack Compose，界面为深色玻璃拟态并跟随系统深浅色。

- **三种协议客户端**：FTP、FTPS（显式 `AUTH TLS`，自签证书可一键信任）、SMB2 / SMB3（NTLM 认证 + 加密通道）。
- **本机共享（服务端）**：一键把电脑或手机上的文件夹以 FTP / FTPS 共享出去，多账号、错 3 次自动断开、路径逃逸校验；Android 端前台服务 + 唤醒锁，息屏也能收文件。
- **公网直链（Windows）**：单文件或文件夹生成 IPv4 / IPv6 直链，带令牌 + 提取码 + 有效期，每条地址可单独开关、改有效期、换提取码；文件夹直链边读边压 zip 流式发送。
- **传输队列**：最多 2 个并发，实时进度与速度；暂停后走 `REST` / SMB 偏移续传，关掉再打开记录还在，点继续就能接着传。
- **凭据只存本机**：密码用 AES-256/GCM 加密保存，传输记录不保存密码。

`Kotlin` `Swing` `Jetpack Compose` `MIT` · [仓库](https://github.com/a14250/lanbox) · [下载](https://github.com/a14250/lanbox/releases)

---

### 📡 ZWRT 管理 · ZwrtManager

> 给 ZWRT / ImmortalWrt 光猫·路由器做的 Android 管理外壳：LuCI 前端缓存进 APK 秒开，出门在外自动挑最快通道连回家。

Java + Android WebView 实现的手机客户端（v1.3.4，MIT）。非官方项目，与 OpenWrt / ImmortalWrt / 中兴 / Tailscale 均无隶属关系。

- **一键登录 + 本地缓存**：原生 `POST /cgi-bin/luci/` 登录拿到 `sysauth_http` Cookie 后注入 WebView 直达后台；整套 LuCI 静态前端缓存在 APK 内，只有动态页面与 RPC 走网络。
- **多级远程通道**：Wi-Fi 局域网 → 公网 IPv6 直连 → Tailscale Funnel → Tailscale VPN 按序自动尝试、失败回退；宽带重拨换了 IPv6 前缀也能经 Funnel / 局域网重新拉取地址自愈。
- **档案只存本机**：多设备档案（名称、局域网 / Tailscale / 公网 IPv6 地址、账号密码）全部只保存在本机 SharedPreferences。

`Java` `Android WebView` `LuCI` `Tailscale` `MIT` · [仓库](https://github.com/a14250/ZwrtManager) · [下载](https://github.com/a14250/ZwrtManager/releases/latest)

---

## 技术栈

- **移动端**：Kotlin、Jetpack Compose、Room、ExoPlayer / MediaSession、Android 前台服务与无线调试；Java + Android WebView
- **桌面端**：Kotlin + Swing（文件盒子）、Rust + egui（Mi-aiplay Windows 端）、Electron（Melody Studio Pro）
- **脚本与工具**：Python、Flask、mutagen、PyAV、OpenCV、RapidOCR、ADB / scrcpy；whisper.cpp、ffmpeg、HTDemucs + HubertFA ONNX
- **协议相关**：FTP / FTPS / SMB2–3、MiPlay（mDNS → 8899 控制通道 → WFD RTSP → RTP / MPEG-TS）、WASAPI 回环采集、LuCI / Tailscale

## 几个反复出现的选择

- **数据留在本机**：能本地解决的就不上云。续航记录仪没有任何统计或上报 SDK，唯一的对外连接是你自己配的 FTP 备份地址；Melody Studio Pro 的音频解析与歌词识别都在本地完成，音频文件不上传。
- **不把「编译通过」当「能用」**：每个项目都写了实测机型和已知限制。比如续航记录仪会直说某些机型不回报 `CURRENT_NOW`，Mi-aiplay 会直说 Windows 端 bug 较多、不建议当主力工具。
- **界面要顺手**：多个项目按 Apple Design 的交互思路来做——按下即有反馈、深浅色跟随系统、动效克制。

---

<div align="center">
<sub>如果哪个工具刚好也解决了你的问题，欢迎 Star 或提 Issue。</sub>
</div>