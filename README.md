<div align="center">

<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Apex FPS Fix — free FPS boost and settings optimizer for Apex Legends on Windows">
</a>

<h1>Apex FPS Fix — free FPS boost &amp; settings optimizer for Apex Legends</h1>

<p>
<b>Apex FPS Fix</b> is a free, open-source <b>FPS booster and settings optimizer for Apex Legends</b> on Windows 10 and 11 that <b>fixes FPS drops and stutter</b> by tuning <b>videoconfig.txt</b>, <b>launch options</b> and a few Windows settings.<br>
It then <b>locks the config so season updates stop resetting it</b>. Every change is shown before it is applied, backed up, and can be restored in one click. MIT licensed, no account, no ads.
</p>

<p>
<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases"><img src="https://img.shields.io/github/downloads/typhoonhealerfly/apex-fps-fix/total?style=flat-square&labelColor=171717&color=262626&label=downloads" alt="Apex FPS Fix total downloads"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-262626?style=flat-square&labelColor=171717" alt="MIT license"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-262626?style=flat-square&labelColor=171717" alt="Windows 10 and Windows 11">
</p>

<p>
</p>

<p>
<b>English</b> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;·&nbsp;
<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest">Releases</a> ·
<a href="#features">Features</a> ·
<a href="#download-and-install">Install</a> ·
<a href="#anti-cheat-and-safety">Anti-cheat</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/apply-fps-fixes.gif" width="92%" alt="Apex FPS Fix demo: clicking Apply 9 fixes, each Apex Legends fix is applied in turn, then Undo puts the old settings back">

</div>

---

## At a glance

| | |
|---|---|
| **What it is** | FPS booster and settings optimizer made only for Apex Legends |
| **Price** | Free. No paid version, no account, no ads |
| **License** | MIT, open source |
| **Platforms** | Windows 10 and 11 (64-bit); Apex Legends from the EA app or Steam |
| **Data** | No telemetry. The only network request is the update check against GitHub Releases, which you can turn off |
| **Main features** | 9 one-click fixes with a before/after estimate, `videoconfig.txt` editor with read-only lock, launch options for your refresh rate, Firing Range benchmark with 1% low, backups and one-click restore |
| **What it changes / never touches** | Changes `videoconfig.txt`, the launch options you paste, the Windows power plan, Game Bar captures, GPU scheduling and the DirectX shader cache. Never injects code, reads game memory, hooks DirectX or modifies game files |
| **Anti-cheat** | Apex Legends uses Easy Anti-Cheat; nothing in this app touches the game process. No third-party tool can promise anything on behalf of EA or Respawn |
| **Alternative to** | Manual YouTube / Reddit guides, Razer Cortex, Hone |

## Contents

- [What it does](#what-it-does)
- [Features](#features)
- [Download and install](#download-and-install)
- [Quick start](#quick-start)
- [Comparison with guides and other boosters](#comparison-with-guides-and-other-boosters)
- [Use cases](#use-cases)
- [Anti-cheat and safety](#anti-cheat-and-safety)
- [Backup and restore](#backup-and-restore)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License and disclaimer](#license-and-disclaimer)

## What it does

Most Apex Legends FPS guides boil down to the same handful of steps: edit `videoconfig.txt`, set a couple of launch options, change a few Windows settings, and redo it all after the next season patch. Apex FPS Fix does those steps for you and shows exactly what it changed.

- **Specific to Apex Legends.** It reads your current `videoconfig.txt`, your GPU, VRAM and monitor, and recommends values for your PC, not a generic preset.
- **Transparent.** Every value is listed as *now → recommended* before anything is written. Nothing is hidden behind a "boost" button.
- **Reversible.** A backup is saved before every change. Your original settings from the first run are never deleted.
- **Free and open source.** MIT license, no account, no ads, no telemetry.

On the test PC used in the screenshots (RTX 3070, Ryzen 7 5800X3D, 240 Hz monitor, 1080p, Firing Range) the average went from **162 to 214 FPS** and the 1% low from **88 to 139 FPS**. Your result depends on your hardware and on what your settings were before.

## Features

<table>
<tr>
<td width="50%" valign="top">

### One-click fixes with a before and after estimate
The Fixes screen lists 9 fixes sorted by impact: rendering on all CPU cores (`mat_queue_mode 2`), adaptive resolution off, lower shadows and volumetric light, a texture budget that fits your VRAM, a fresh DirectX shader cache, an FPS cap for your refresh rate and 3 Windows settings. Untick anything you want to keep, then click **Apply**.

</td>
<td width="50%"><img src="assets/screenshots/apex-fps-fixes.png" width="100%" alt="Apex FPS Fix fixes screen: 9 fixes can add 52 FPS, average 162 to 214 FPS and 1% low 88 to 139 FPS in Apex Legends"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/apex-videoconfig-settings.png" width="100%" alt="Apex videoconfig.txt editor showing current and recommended values and a read-only lock so updates do not reset settings"></td>
<td width="50%" valign="top">

### videoconfig.txt editor with a read-only lock
See every changed line of `videoconfig.txt` side by side: current value, recommended value, and what it does in plain words. **Lock file** sets the file to read-only so a season patch can't overwrite it, which is the usual reason Apex settings reset after an update. Unlock it before you change graphics in game.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Launch options for your monitor
Apex FPS Fix detects your refresh rate and builds the launch options for you: `+fps_max 237 -novid` on a 240 Hz monitor (refresh rate minus 3, which works well with NVIDIA Reflex). Optional ones like `-fullscreen` or `-preload` are explained, and `-high` is marked as not advised. Copy the line and paste it into the EA app or Steam.

</td>
<td width="50%"><img src="assets/screenshots/apex-launch-options.png" width="100%" alt="Best Apex Legends launch options: +fps_max 237 and -novid for a 240 Hz monitor, with where to paste them in the EA app and Steam"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/fps-benchmark.gif" width="100%" alt="Apex Legends FPS benchmark in the Firing Range: the after-fixes FPS line draws over 60 seconds and average FPS changes from 162 to 214"></td>
<td width="50%" valign="top">

### Built-in benchmark
Run 60 seconds in the Firing Range before and after. Apex FPS Fix records frame times from Windows with PresentMon and shows average FPS, 1% low and frame time on one chart, so you can see if a change helped on your PC instead of trusting a video.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Backups and one-click restore
A backup of the config, launch options and Windows settings is saved before every change, plus a weekly one and your original settings from the first run. Pick a backup, see what will change back, click **Restore**.

</td>
<td width="50%"><img src="assets/screenshots/apex-settings-backup-restore.png" width="100%" alt="Apex FPS Fix backups: restore Apex Legends settings, videoconfig.txt and launch options from a backup"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/apex-fps-fix-settings.png" width="100%" alt="Apex FPS Fix settings: detected game folder, monitor, GPU and CPU, patch reset warning and config lock"></td>
<td width="50%" valign="top">

### Settings
Game folder, launcher, monitor, GPU and CPU are detected automatically. You can turn on a warning when a patch resets your settings, keep the config locked, make weekly backups and restore your original settings when you uninstall.

</td>
</tr>
</table>

## Download and install

| | Package | Link / command |
|---|---|---|
| **Windows 10 / 11** (64-bit) | Installer `.exe` | [ApexFPSFix-Setup-1.0.0-x64.exe](https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest/download/apex-fps-fix.zip) |
| | Portable `.zip` | [ApexFPSFix-1.0.0-portable-x64.zip](https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest/download/apex-fps-fix.zip) |
| | winget | `winget install ApexFPSFix.ApexFPSFix` |
| | Scoop | `scoop bucket add extras && scoop install apex-fps-fix` |

**Requirements:** Windows 10 or 11 (64-bit), Apex Legends installed through the EA app or Steam. About 9 MB. Admin rights are asked for once, only for the GPU scheduling setting (it takes effect after a restart).

> Releases are signed and come with SHA-256 checksums. Download only from [GitHub Releases](https://github.com/typhoonhealerfly/apex-fps-fix/releases).

## Quick start

1. **Close Apex Legends** and open Apex FPS Fix. It finds the game and your config file on its own.
2. **Check the fixes** on the Fixes screen and click **Apply 9 fixes**. A backup is saved first.
3. **Paste the launch options** from the Launch options screen into the EA app or Steam, then start the game.

Optional: run the benchmark in the Firing Range before step 2 and again after step 3 to see the difference on your PC.

## Comparison with guides and other boosters

| | **Apex FPS Fix** | Manual guides (YouTube, Reddit) | Paid "FPS boosters" | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| Price | **Free (MIT)** | Free | One-time or subscription | Free | Free tier and paid plan |
| Made for Apex Legends | Yes | Yes | Usually generic | No, general game booster | Presets for some games |
| Edits `videoconfig.txt` | Yes, value by value | By hand | Varies | No | Varies |
| Shows each change before applying | Yes | You make each change yourself | Rarely | Partly | Partly |
| Backup and one-click restore | Yes | Manual copy | Varies | Partly | Partly |
| Read-only lock against patch resets | Yes | By hand | Rarely | No | Not that we know of |
| Before and after benchmark | Yes | No | Varies | FPS counter | Partly |
| Open source | Yes | Not applicable | Rarely | No | No |

Manual guides are a good way to learn what each setting does, and Apex FPS Fix follows the same advice. It just saves the time and keeps a backup. Razer Cortex and Hone are broader tools that cover many games and Windows in general; Apex FPS Fix does one game in more detail.

<sub>Based on publicly available information as of v1.0.0, corrections welcome. Products change often. If something here is wrong, please [open an issue](https://github.com/typhoonhealerfly/apex-fps-fix/issues). Trademarks belong to their owners.</sub>

## Use cases

### Fix Apex Legends FPS drops in fights
FPS drops in fights usually come from shadows, volumetric light and adaptive resolution. The Fixes screen lowers the expensive ones and keeps the rest of your settings. The benchmark's 1% low number shows whether the drops got smaller.

### Apex stutter fix
Stutter when new areas load is often a texture budget that is too big for your VRAM or an old shader cache. Apex FPS Fix sets `stream_memory` to fit your card and clears the DirectX shader cache. The first match after that is a little rougher while shaders rebuild.

### Apex settings reset after every update
Season patches often replace `videoconfig.txt`. Lock the file (read-only) and turn on *Warn me when a patch resets my settings*. If a reset still happens, restore the last backup in one click.

### Apex Legends on a low-end PC or laptop
On a 4 GB GPU or a laptop, the texture budget and shadow fixes matter most. The app picks values for your VRAM, and the benchmark tells you whether a change helped. It can't make a GPU faster than it is; it removes settings that cost a lot and look about the same.

### Best Apex launch options for 144 Hz and 240 Hz
Use `+fps_max` set to your refresh rate minus 3 (`141` on 144 Hz, `162` on 165 Hz, `237` on 240 Hz) and `-novid`. Most other launch options in old guides do nothing in current builds or can cause problems.

## Anti-cheat and safety

Apex Legends uses Easy Anti-Cheat. Apex FPS Fix only does what you could do by hand in the game menus, in config files and in Windows settings:

| It does | It never does |
|---|---|
| Edit `videoconfig.txt`, the same file the in-game video menu writes | Inject code or load DLLs into the game |
| Set that file to read-only | Read or write game memory |
| Give you launch options to paste into the EA app or Steam | Hook DirectX or draw an overlay over the game |
| Change the Windows power plan, Game Bar captures and GPU scheduling | Modify game files, the game process or Easy Anti-Cheat |
| Clear the DirectX shader cache | Send input to the game or automate anything in a match |
| Read frame times from Windows (PresentMon) during the benchmark | Run while you play, unless you start a benchmark |

Nothing touches the game process. That said, no third-party tool can promise anything on behalf of EA or Respawn, and this one doesn't either. If their rules change, follow their rules.

## Backup and restore

<img src="assets/gifs/restore-backup.gif" width="92%" alt="Restoring Apex Legends settings from a backup: values in videoconfig.txt, launch options and Windows settings return to the saved state">

- A backup is saved **before every change**: config file, launch options and the Windows settings the app touched.
- A **weekly backup** is kept for 8 weeks. Your **original settings** from the first run are never deleted.
- Restoring saves the current state as a new backup first, so a restore can be undone too.
- Backups are plain files in `%LOCALAPPDATA%\ApexFPSFix\backups`. You can copy `videoconfig.txt` back by hand if you prefer.
- With *Restore original settings on uninstall* turned on, uninstalling puts everything back as it was.

## FAQ

<details>
<summary><b>Is Apex FPS Fix free?</b></summary>

Yes. It is free and open source under the MIT license. There is no paid version, no account and no ads.
</details>

<details>
<summary><b>Can I get banned for using Apex FPS Fix?</b></summary>

No tool can promise that on behalf of EA or Respawn, but Apex FPS Fix only does what you could do by hand. It changes the game's own settings file, gives you launch options and changes some Windows settings. Nothing touches the game process, and there is no injection or memory access. See [Anti-cheat and safety](#anti-cheat-and-safety).
</details>

<details>
<summary><b>Why does Apex Legends reset my settings after an update?</b></summary>

Season patches sometimes replace `videoconfig.txt` with defaults. Turn on **Lock file** to make it read-only so the patch can't overwrite it. Unlock it before you change graphics in game, or those changes won't save.
</details>

<details>
<summary><b>Where is the Apex Legends videoconfig.txt file?</b></summary>

`%USERPROFILE%\Saved Games\Respawn\Apex\local\videoconfig.txt`. It is the same for the EA app and Steam. Apex FPS Fix finds it automatically and can open it for you.
</details>

<details>
<summary><b>What are the best launch options for Apex Legends?</b></summary>

`+fps_max` set to your refresh rate minus 3 (for example `+fps_max 237` on 240 Hz) and `-novid` to skip the intro video. `-fullscreen`, `-refresh` and `-preload` help only in specific cases. `-high` rarely helps and can cause stutter.
</details>

<details>
<summary><b>Will it fix stutter and FPS drops?</b></summary>

Yes, if they come from settings: it fixes shadows, volumetric light, adaptive resolution, texture budget, shader cache and power plan. It can't fix server lag, overheating, a full drive or a failing driver. Run the benchmark before and after to see what changed on your PC.
</details>

<details>
<summary><b>Does it help on a low-end PC or laptop?</b></summary>

Yes, often more than on a fast PC, because the texture budget and shadow settings cost more on smaller GPUs. On laptops, plug in the charger: on battery Windows limits the GPU no matter what settings you use.
</details>

<details>
<summary><b>How do I undo everything?</b></summary>

Open **Backups**, pick *Original settings* and click **Restore**. Or uninstall with *Restore original settings on uninstall* turned on. See [Backup and restore](#backup-and-restore).
</details>

<details>
<summary><b>Does it work with Steam and the EA app?</b></summary>

Yes. The config file is the same for both. Launch options are shown as text to paste into whichever launcher you use.
</details>

<details>
<summary><b>Does Apex FPS Fix send any data?</b></summary>

No. There is no telemetry. The only network request is the update check against GitHub Releases, and you can turn it off in Settings.
</details>

## Roadmap

- [x] Fixes screen with before and after estimate
- [x] `videoconfig.txt` editor with read-only lock
- [x] Launch options for your refresh rate
- [x] Firing Range benchmark (PresentMon)
- [x] Backups, weekly backups and one-click restore
- [ ] Profiles for laptop on battery and plugged in
- [ ] Write Steam launch options directly while Steam is closed
- [ ] Spanish, Portuguese and German translations

Ideas and votes go in [Discussions](https://github.com/typhoonhealerfly/apex-fps-fix/discussions).

## Built with

<p>
<img src="https://img.shields.io/badge/Rust-core-262626?style=flat-square&labelColor=171717&logo=rust&logoColor=f0f0f0" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-262626?style=flat-square&labelColor=171717&logo=tauri&logoColor=f0f0f0" alt="Tauri">
<img src="https://img.shields.io/badge/TypeScript-UI-262626?style=flat-square&labelColor=171717&logo=typescript&logoColor=f0f0f0" alt="TypeScript">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-262626?style=flat-square&labelColor=171717" alt="PresentMon">
</p>

The UI source lives in [`design/`](design/DESIGN.md). Every screenshot and GIF in this README is rendered from it.

## Contributing

Bug reports, new fixes and translations are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first: every fix has to be a settings, config or Windows change that is documented and reversible. Pick a [`good first issue`](https://github.com/typhoonhealerfly/apex-fps-fix/labels/good%20first%20issue).

<a href="https://github.com/typhoonhealerfly/apex-fps-fix/graphs/contributors"><img src="https://contrib.rocks/image?repo=typhoonhealerfly/apex-fps-fix" alt="Apex FPS Fix contributors"></a>

### Star history

<a href="https://star-history.com/#typhoonhealerfly/apex-fps-fix&Date">
  <img src="https://api.star-history.com/svg?repos=typhoonhealerfly/apex-fps-fix&type=Date&theme=dark" alt="Apex FPS Fix star history chart" width="600">
</a>

## License and disclaimer

Apex FPS Fix is released under the [MIT License](LICENSE). It is provided as is; you use it at your own risk. Back up anything you care about, and follow the game's terms of service.

Not affiliated with or endorsed by Electronic Arts Inc. or Respawn Entertainment. Apex Legends is a trademark of Electronic Arts Inc.

---

<div align="center">

**If Apex FPS Fix helped you, star the repo so other players can find it.**

<sub>Keywords: Apex Legends FPS boost · Apex FPS drops fix · Apex stutter fix · Apex videoconfig.txt · Apex settings reset fix · Apex launch options · Apex Legends low-end PC · free Apex settings optimizer for Windows</sub>

</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.
