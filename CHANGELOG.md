# Changelog

All notable changes to **Apex FPS Fix — free FPS boost and settings optimizer for Apex Legends** are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Planned
- Profiles for laptop on battery and plugged in
- Write Steam launch options directly while Steam is closed
- Spanish, Portuguese and German translations

## 1.0.11 — 29 December 2026

A maintenance release.

### Fixes

- Best Apex settings per GPU class
- Stutter fix for fights and landing

## 1.0.10 — 28 December 2026

A maintenance release.

### Fixes

- Best Apex settings per GPU class
- Stutter fix for fights and landing

## 1.0.9 — 26 December 2026

A maintenance release.

### Fixes

- Best Apex settings per GPU class
- Stutter fix for fights and landing

## 1.0.8 — 25 December 2026

A maintenance release.

### Fixes

- Best Apex settings per GPU class
- Stutter fix for fights and landing

## 1.0.7 — 24 December 2026

A maintenance release.

### Fixes

- Best Apex settings per GPU class
- Stutter fix for fights and landing

## [1.0.6] — 2026-11-26

First public release.

### Added
- **Fixes** screen with 9 fixes sorted by impact and a before and after estimate: rendering on all CPU cores (`mat_queue_mode 2`), adaptive resolution off, lower shadows and volumetric light, texture budget for your VRAM, DirectX shader cache clean-up, FPS cap for your refresh rate, and 3 Windows settings (power plan, Game Bar captures, GPU scheduling).
- **Config file** screen: every changed `videoconfig.txt` value shown as now and recommended, with a read-only lock so season patches can't reset it.
- **Launch options** built for your monitor (`+fps_max 237 -novid` on 240 Hz), with explanations for optional ones and where to paste them in the EA app and Steam.
- **Benchmark**: 60 seconds in the Firing Range, frame times from PresentMon, average FPS, 1% low and frame time on one chart, run history.
- **Backups**: saved before every change, weekly backups, original settings kept forever, one-click restore, optional restore on uninstall.
- **Settings**: automatic detection of game folder, launcher, monitor, GPU and CPU; warning when a patch resets the config.

[Unreleased]: https://github.com/typhoonhealerfly/apex-fps-fix/compare/v1.0.6...HEAD
[1.0.6]: https://github.com/typhoonhealerfly/apex-fps-fix/releases/tag/v1.0.6
