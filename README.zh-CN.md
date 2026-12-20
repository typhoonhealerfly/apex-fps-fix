<div align="center">

<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Apex FPS Fix — 适用于 Windows 的免费 Apex 英雄 FPS 提升与设置优化工具">
</a>

<h1>Apex FPS Fix — 免费的 Apex 英雄（Apex Legends）FPS 提升与设置优化工具</h1>

<p>
<b>Apex FPS Fix</b> 是一款免费开源的 <b>Apex 英雄（Apex Legends）FPS 提升与设置优化工具</b>，适用于 Windows 10 和 11，通过调整 <b>videoconfig.txt</b>、<b>启动项</b>和几项 Windows 设置来<b>解决掉帧和卡顿</b>。<br>
随后它会<b>锁定配置文件，防止赛季更新把设置重置</b>。每项改动在应用前都会列出并备份，可一键恢复。MIT 许可证，无需账号，无广告。
</p>

<p>
<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases"><img src="https://img.shields.io/github/downloads/typhoonhealerfly/apex-fps-fix/total?style=flat-square&labelColor=171717&color=262626&label=downloads" alt="Apex FPS Fix 总下载量"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-262626?style=flat-square&labelColor=171717" alt="MIT 许可证"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-262626?style=flat-square&labelColor=171717" alt="Windows 10 和 Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <b>简体中文</b> · <a href="README.th.md">ไทย</a> &nbsp;·&nbsp;
<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest">发布版本</a> ·
<a href="#features">功能</a> ·
<a href="#download-and-install">安装</a> ·
<a href="#anti-cheat-and-safety">反作弊</a> ·
<a href="#faq">常见问题</a>
</p>

<img src="assets/gifs/apply-fps-fixes.gif" width="92%" alt="Apex FPS Fix 演示：点击 Apply 9 fixes 后，各项 Apex 英雄优化依次应用，再点击 Undo 即可恢复原来的设置">

</div>

---

<a id="at-a-glance"></a>
## 一览

| | |
|---|---|
| **是什么** | 专为 Apex 英雄打造的 FPS 提升与设置优化工具 |
| **价格** | 免费。没有付费版，无需账号，无广告 |
| **许可证** | MIT，开源 |
| **平台** | Windows 10 和 11（64 位）；EA app 或 Steam 版 Apex 英雄 |
| **数据** | 无遥测。唯一的网络请求是向 GitHub Releases 检查更新，并且可以关闭 |
| **主要功能** | 9 项一键优化并附带优化前后预估、带只读锁定的 `videoconfig.txt` 编辑器、按刷新率生成的启动项、射击场（Firing Range）基准测试（含 1% low）、备份与一键恢复 |
| **会改什么 / 绝不碰什么** | 修改 `videoconfig.txt`、你粘贴的启动项、Windows 电源计划、Game Bar 录制、GPU 调度和 DirectX 着色器缓存。绝不注入代码、读取游戏内存、挂钩（hook）DirectX 或修改游戏文件 |
| **反作弊** | Apex 英雄使用 Easy Anti-Cheat；本应用的任何操作都不会触碰游戏进程。任何第三方工具都无法代表 EA 或 Respawn 做出任何承诺 |
| **可替代** | YouTube / Reddit 上的手动教程、Razer Cortex、Hone |

<a id="contents"></a>
## 目录

- [它能做什么](#what-it-does)
- [功能](#features)
- [下载与安装](#download-and-install)
- [快速上手](#quick-start)
- [与教程及其他优化软件对比](#comparison-with-guides-and-other-boosters)
- [使用场景](#use-cases)
- [反作弊与安全](#anti-cheat-and-safety)
- [备份与恢复](#backup-and-restore)
- [常见问题](#faq)
- [路线图](#roadmap)
- [参与贡献](#contributing)
- [许可证与免责声明](#license-and-disclaimer)

<a id="what-it-does"></a>
## 它能做什么

大多数 Apex 英雄提高 FPS 的教程，归根结底都是那几步：修改 `videoconfig.txt`、加几个启动项、改几项 Windows 设置，等下个赛季补丁出来再全部重做一遍。Apex FPS Fix 替你完成这些步骤，并清楚地列出它改了什么。

- **专为 Apex 英雄打造。** 它会读取你当前的 `videoconfig.txt`、显卡（GPU）、显存（VRAM）和显示器，按你的电脑推荐数值，而不是套用通用预设。
- **公开透明。** 写入任何内容之前，每个数值都会以 *当前 → 推荐* 的形式列出。不会把任何东西藏在一个“一键加速”按钮背后。
- **随时可还原。** 每次改动前都会保存备份。首次运行时的原始设置永远不会被删除。
- **免费开源。** MIT 许可证，无需账号，无广告，无遥测。

在截图所用的测试电脑上（RTX 3070、Ryzen 7 5800X3D、240 Hz 显示器、1080p、射击场），平均帧数从 **162 FPS 提高到 214 FPS**，1% low 从 **88 FPS 提高到 139 FPS**。实际效果取决于你的硬件以及原来的设置。

<a id="features"></a>
## 功能

<table>
<tr>
<td width="50%" valign="top">

### 一键优化，附带优化前后预估
Fixes（优化）界面按影响大小列出 9 项优化：多核渲染（`mat_queue_mode 2`）、关闭自适应分辨率、降低阴影和体积光、按显存设置合适的纹理预算、重建 DirectX 着色器缓存、按刷新率设置 FPS 上限，以及 3 项 Windows 设置。取消勾选你想保留的项目，然后点击 **Apply**（应用）。

</td>
<td width="50%"><img src="assets/screenshots/apex-fps-fixes.png" width="100%" alt="Apex FPS Fix 优化界面：9 项优化可提升 52 FPS，Apex 英雄平均帧数从 162 到 214 FPS，1% low 从 88 到 139 FPS"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/apex-videoconfig-settings.png" width="100%" alt="Apex videoconfig.txt 编辑器：显示当前值和推荐值，并提供只读锁定，防止更新重置设置"></td>
<td width="50%" valign="top">

### 带只读锁定的 videoconfig.txt 编辑器
并排查看 `videoconfig.txt` 中每一行改动：当前值、推荐值，以及用大白话说明它的作用。**Lock file**（锁定文件）会把文件设为只读，赛季补丁就无法覆盖它，而这正是 Apex 更新后设置被重置的常见原因。在游戏内修改画面设置之前，请先解锁。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 适配你显示器的启动项
Apex FPS Fix 会检测你的刷新率，帮你生成启动项：240 Hz 显示器上是 `+fps_max 237 -novid`（刷新率减 3，与 NVIDIA Reflex 配合效果好）。`-fullscreen`、`-preload` 等可选项都附有说明，`-high` 则标注为不建议使用。复制这一行，粘贴到 EA app 或 Steam 中即可。

</td>
<td width="50%"><img src="assets/screenshots/apex-launch-options.png" width="100%" alt="Apex 英雄最佳启动项：240 Hz 显示器使用 +fps_max 237 和 -novid，并说明在 EA app 和 Steam 中粘贴的位置"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/fps-benchmark.gif" width="100%" alt="射击场中的 Apex 英雄 FPS 基准测试：优化后的 FPS 曲线在 60 秒内绘制完成，平均 FPS 从 162 变为 214"></td>
<td width="50%" valign="top">

### 内置基准测试
优化前后各在射击场跑 60 秒。Apex FPS Fix 通过 PresentMon 从 Windows 记录帧时间，并在同一张图表上显示平均 FPS、1% low 和帧时间，让你亲眼看到改动在自己电脑上是否有效，而不是只能相信视频里的说法。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 备份与一键恢复
每次改动前都会备份配置文件、启动项和 Windows 设置，另外还有每周备份以及首次运行时的原始设置。选择一个备份，查看哪些内容会被还原，然后点击 **Restore**（恢复）。

</td>
<td width="50%"><img src="assets/screenshots/apex-settings-backup-restore.png" width="100%" alt="Apex FPS Fix 备份：从备份中恢复 Apex 英雄设置、videoconfig.txt 和启动项"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/apex-fps-fix-settings.png" width="100%" alt="Apex FPS Fix 设置：自动检测到的游戏文件夹、显示器、GPU 和 CPU，补丁重置提醒和配置锁定"></td>
<td width="50%" valign="top">

### 设置
游戏文件夹、启动器、显示器、GPU 和 CPU 都会自动检测。你可以开启“补丁重置设置时提醒”、保持配置锁定、每周自动备份，以及在卸载时恢复原始设置。

</td>
</tr>
</table>

<a id="download-and-install"></a>
## 下载与安装

| | 安装包 | 链接 / 命令 |
|---|---|---|
| **Windows 10 / 11**（64 位） | 安装程序 `.exe` | [ApexFPSFix-Setup-1.0.0-x64.exe](https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest/download/ApexFPSFix-Setup-1.0.0-x64.exe) |
| | 便携版 `.zip` | [ApexFPSFix-1.0.0-portable-x64.zip](https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest/download/ApexFPSFix-1.0.0-portable-x64.zip) |
| | winget | `winget install ApexFPSFix.ApexFPSFix` |
| | Scoop | `scoop bucket add extras && scoop install apex-fps-fix` |

**系统要求：** Windows 10 或 11（64 位），已通过 EA app 或 Steam 安装 Apex 英雄。大小约 9 MB。只会请求一次管理员权限，仅用于 GPU 调度设置（重启后生效）。

> 所有发布版本均已签名，并附带 SHA-256 校验值。请只从 [GitHub Releases](https://github.com/typhoonhealerfly/apex-fps-fix/releases) 下载。

<a id="quick-start"></a>
## 快速上手

1. **关闭 Apex 英雄**，然后打开 Apex FPS Fix。它会自动找到游戏和你的配置文件。
2. 在 Fixes 界面**检查各项优化**，然后点击 **Apply 9 fixes**（应用 9 项优化）。程序会先保存一份备份。
3. 把 Launch options（启动项）界面中的**启动项粘贴**到 EA app 或 Steam，然后启动游戏。

可选：在第 2 步之前和第 3 步之后各在射击场跑一次基准测试，看看你电脑上的差别。

<a id="comparison-with-guides-and-other-boosters"></a>
## 与教程及其他优化软件对比

| | **Apex FPS Fix** | 手动教程（YouTube、Reddit） | 付费“FPS 优化软件” | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| 价格 | **免费（MIT）** | 免费 | 一次性买断或订阅 | 免费 | 免费版 + 付费套餐 |
| 专为 Apex 英雄打造 | 是 | 是 | 通常是通用的 | 否，通用游戏加速工具 | 部分游戏有预设 |
| 编辑 `videoconfig.txt` | 是，逐项修改 | 手动 | 不一定 | 否 | 不一定 |
| 应用前展示每项改动 | 是 | 每项改动都要自己动手 | 很少 | 部分 | 部分 |
| 备份与一键恢复 | 是 | 手动复制 | 不一定 | 部分 | 部分 |
| 只读锁定，防止补丁重置 | 是 | 手动 | 很少 | 否 | 据我们所知没有 |
| 优化前后基准测试 | 是 | 否 | 不一定 | FPS 计数器 | 部分 |
| 开源 | 是 | 不适用 | 很少 | 否 | 否 |

手动教程很适合用来了解每项设置的作用，Apex FPS Fix 采用的也是同样的建议，只是帮你省下时间并保留备份。Razer Cortex 和 Hone 是覆盖众多游戏和整个 Windows 的综合性工具；Apex FPS Fix 只专注于一款游戏，做得更细。

<sub>基于 v1.0.0 时可公开获取的信息，欢迎指正。各产品更新频繁，如有错误，请[提交 issue](https://github.com/typhoonhealerfly/apex-fps-fix/issues)。商标归其各自所有者所有。</sub>

<a id="use-cases"></a>
## 使用场景

### 解决 Apex 英雄打架时掉帧
交火时掉帧通常是阴影、体积光和自适应分辨率造成的。Fixes 界面会降低这些开销大的设置，其余设置保持不变。基准测试中的 1% low 数值能告诉你掉帧是否减轻了。

### Apex 卡顿修复
进入新区域时卡顿，常常是因为纹理预算超出了显存容量，或者着色器缓存过旧。Apex FPS Fix 会按你的显卡设置 `stream_memory`，并清除 DirectX 着色器缓存。之后的第一局会稍微不那么流畅，因为着色器（shader）正在重新编译。

### 每次更新后 Apex 设置都被重置
赛季补丁经常会替换 `videoconfig.txt`。把文件锁定（只读），并开启 *Warn me when a patch resets my settings*（补丁重置设置时提醒我）。如果仍然被重置，一键恢复最近的备份即可。

### 低配电脑或笔记本玩 Apex 英雄
在 4 GB 显存的显卡或笔记本上，纹理预算和阴影相关的优化最关键。应用会按你的显存选择数值，基准测试会告诉你改动是否有效。它无法让显卡超出自身的性能；它做的是去掉那些开销很大、画面却差不多的设置。

### 144 Hz 和 240 Hz 下的 Apex 最佳启动项
把 `+fps_max` 设为刷新率减 3（144 Hz 用 `141`，165 Hz 用 `162`，240 Hz 用 `237`），再加上 `-novid`。老教程里的其他大多数启动项在当前版本中要么不起作用，要么可能引发问题。

<a id="anti-cheat-and-safety"></a>
## 反作弊与安全

Apex 英雄使用 Easy Anti-Cheat。Apex FPS Fix 只做你在游戏菜单、配置文件和 Windows 设置中本来就能手动完成的事：

| 会做 | 绝不会做 |
|---|---|
| 编辑 `videoconfig.txt`，也就是游戏内视频设置菜单写入的同一个文件 | 向游戏注入代码或加载 DLL |
| 把该文件设为只读 | 读取或写入游戏内存 |
| 提供启动项，供你粘贴到 EA app 或 Steam | 挂钩（hook）DirectX 或在游戏画面上绘制覆盖层 |
| 修改 Windows 电源计划、Game Bar 录制和 GPU 调度 | 修改游戏文件、游戏进程或 Easy Anti-Cheat |
| 清除 DirectX 着色器缓存 | 向游戏发送输入，或在对局中执行任何自动化操作 |
| 在基准测试期间从 Windows 读取帧时间（PresentMon） | 在你玩游戏时运行（除非你启动了基准测试） |

没有任何操作会触碰游戏进程。即便如此，任何第三方工具都无法代表 EA 或 Respawn 做出任何承诺，本工具也一样。如果他们的规则有变，请以他们的规则为准。

<a id="backup-and-restore"></a>
## 备份与恢复

<img src="assets/gifs/restore-backup.gif" width="92%" alt="从备份恢复 Apex 英雄设置：videoconfig.txt 中的数值、启动项和 Windows 设置恢复到保存时的状态">

- **每次改动前**都会保存备份：配置文件、启动项以及应用改动过的 Windows 设置。
- **每周备份**保留 8 周。首次运行时的**原始设置**永远不会被删除。
- 恢复前会先把当前状态另存为一个新备份，所以恢复操作本身也能撤销。
- 备份就是 `%LOCALAPPDATA%\ApexFPSFix\backups` 中的普通文件。如果你愿意，也可以手动把 `videoconfig.txt` 复制回去。
- 开启 *Restore original settings on uninstall*（卸载时恢复原始设置）后，卸载时会把一切还原成原来的样子。

<a id="faq"></a>
## 常见问题

<details>
<summary><b>Apex FPS Fix 免费吗？</b></summary>

是的。它免费开源，采用 MIT 许可证。没有付费版，无需账号，也没有广告。
</details>

<details>
<summary><b>使用 Apex FPS Fix 会被封号吗？</b></summary>

任何工具都无法代表 EA 或 Respawn 对此做出承诺，但 Apex FPS Fix 只做你本来就能手动完成的事。它修改游戏自己的设置文件、为你提供启动项，并修改部分 Windows 设置。没有任何操作会触碰游戏进程，既不注入，也不访问内存。参见[反作弊与安全](#anti-cheat-and-safety)。
</details>

<details>
<summary><b>为什么 Apex 英雄更新后会重置我的设置？</b></summary>

赛季补丁有时会用默认值替换 `videoconfig.txt`。开启 **Lock file**（锁定文件）把它设为只读，补丁就无法覆盖它。在游戏内修改画面设置前请先解锁，否则这些改动不会被保存。
</details>

<details>
<summary><b>Apex 英雄的 videoconfig.txt 文件在哪里？</b></summary>

`%USERPROFILE%\Saved Games\Respawn\Apex\local\videoconfig.txt`。EA app 版和 Steam 版的位置相同。Apex FPS Fix 会自动找到它，也可以帮你打开。
</details>

<details>
<summary><b>Apex 英雄的最佳启动项是什么？</b></summary>

`+fps_max` 设为刷新率减 3（例如 240 Hz 用 `+fps_max 237`），再加上 `-novid` 跳过开场视频。`-fullscreen`、`-refresh` 和 `-preload` 只在特定情况下有用。`-high` 很少有帮助，还可能导致卡顿。
</details>

<details>
<summary><b>它能解决卡顿和掉帧吗？</b></summary>

能，前提是问题出在设置上：它会调整阴影、体积光、自适应分辨率、纹理预算、着色器缓存和电源计划。它无法解决服务器延迟、过热、硬盘已满或驱动故障。优化前后各跑一次基准测试，看看你的电脑上有什么变化。
</details>

<details>
<summary><b>低配电脑或笔记本也有用吗？</b></summary>

有用，而且往往比高配电脑效果更明显，因为纹理预算和阴影设置在性能较弱的显卡上开销更大。笔记本请插上充电器：使用电池供电时，无论你怎么设置，Windows 都会限制 GPU 性能。
</details>

<details>
<summary><b>如何撤销所有改动？</b></summary>

打开 **Backups**（备份），选择 *Original settings*（原始设置），然后点击 **Restore**（恢复）。或者在开启 *Restore original settings on uninstall*（卸载时恢复原始设置）的情况下卸载。参见[备份与恢复](#backup-and-restore)。
</details>

<details>
<summary><b>支持 Steam 和 EA app 吗？</b></summary>

支持。两者的配置文件是同一个。启动项以文本形式显示，粘贴到你使用的启动器中即可。
</details>

<details>
<summary><b>Apex FPS Fix 会发送任何数据吗？</b></summary>

不会。没有遥测。唯一的网络请求是向 GitHub Releases 检查更新，你可以在 Settings（设置）中关闭它。
</details>

<a id="roadmap"></a>
## 路线图

- [x] 带优化前后预估的 Fixes 界面
- [x] 带只读锁定的 `videoconfig.txt` 编辑器
- [x] 按刷新率生成启动项
- [x] 射击场基准测试（PresentMon）
- [x] 备份、每周备份和一键恢复
- [ ] 笔记本电池供电和插电两套配置方案
- [ ] 在 Steam 关闭时直接写入 Steam 启动项
- [ ] 西班牙语、葡萄牙语和德语翻译

想法和投票请发到 [Discussions](https://github.com/typhoonhealerfly/apex-fps-fix/discussions)。

<a id="built-with"></a>
## 技术栈

<p>
<img src="https://img.shields.io/badge/Rust-core-262626?style=flat-square&labelColor=171717&logo=rust&logoColor=f0f0f0" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-262626?style=flat-square&labelColor=171717&logo=tauri&logoColor=f0f0f0" alt="Tauri">
<img src="https://img.shields.io/badge/TypeScript-UI-262626?style=flat-square&labelColor=171717&logo=typescript&logoColor=f0f0f0" alt="TypeScript">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-262626?style=flat-square&labelColor=171717" alt="PresentMon">
</p>

界面源码位于 [`design/`](design/DESIGN.md)。本 README 中的所有截图和 GIF 都是由它渲染生成的。

<a id="contributing"></a>
## 参与贡献



<a href="https://github.com/typhoonhealerfly/apex-fps-fix/graphs/contributors"><img src="https://contrib.rocks/image?repo=typhoonhealerfly/apex-fps-fix" alt="Apex FPS Fix 贡献者"></a>

### Star 历史

<a href="https://star-history.com/#typhoonhealerfly/apex-fps-fix&Date">
  <img src="https://api.star-history.com/svg?repos=typhoonhealerfly/apex-fps-fix&type=Date&theme=dark" alt="Apex FPS Fix Star 历史图表" width="600">
</a>

<a id="license-and-disclaimer"></a>
## 许可证与免责声明

Apex FPS Fix 基于 [MIT License](LICENSE) 发布。本软件按“原样”提供，使用风险由你自行承担。请备份你在意的所有内容，并遵守游戏的服务条款。

本项目与 Electronic Arts Inc. 或 Respawn Entertainment 无任何关联，也未获得其认可或背书。Apex Legends（Apex 英雄）是 Electronic Arts Inc. 的商标。

---

<div align="center">

**如果 Apex FPS Fix 对你有帮助，请给仓库点个 Star，让更多玩家能找到它。**

<sub>关键词：Apex 英雄提高 FPS · Apex 掉帧怎么办 · Apex 卡顿解决 · Apex videoconfig.txt · Apex 设置被重置 · Apex 启动项 · Apex 英雄最佳设置 · Apex 英雄低配电脑优化 · 免费开源 Apex 优化工具 · Apex Legends FPS boost · Apex launch options</sub>

</div>
