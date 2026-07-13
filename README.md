# Cartethyia Codex Pet / 卡提希娅 Codex 宠物

An unofficial, non-commercial fan-made custom pet for the Codex desktop app, inspired by Cartethyia from *Wuthering Waves*.

这是一个受《鸣潮》卡提希娅启发、为 Codex 桌面应用制作的非官方、非商业同人宠物。

![Cartethyia Codex Pet preview](preview.png)

## Features / 特性

- Codex v2 sprite atlas: 1536 × 2288 WebP, 8 columns × 11 rows
- Nine standard animation states and sixteen look directions
- 透明背景、Q 版角色造型与完整方向动画

## Install / 安装

1. Create `%USERPROFILE%\.codex\pets\cartethyia\` on Windows (or `${CODEX_HOME:-$HOME/.codex}/pets/cartethyia/` on macOS/Linux).
2. Copy `pet.json` and `spritesheet.webp` into that directory.
3. Open Codex **Settings → Pets**, then choose **卡提希娅**. If it is not listed yet, restart Codex once.

Windows PowerShell example:

```powershell
$dest = Join-Path $HOME '.codex\pets\cartethyia'
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item .\pet.json, .\spritesheet.webp -Destination $dest -Force
```

## Files / 文件

- `spritesheet.webp` — final Codex v2 animation atlas
- `pet.json` — Codex custom-pet metadata
- `preview.png` — generated preview of the finished atlas
- `NOTICE.md` — rights and fan-work notice
- `SHA256SUMS` — integrity hashes

## Rights notice / 权利说明

This repository is a public fan-work distribution package, not an official or open-source release of the character artwork. No official source images are included. See [NOTICE.md](NOTICE.md) before redistributing or modifying the files.

本仓库只是公开可见的同人分发包，并不代表角色美术采用开源许可；仓库不含官方原图。转载或修改前请阅读 [NOTICE.md](NOTICE.md)。

The project was prepared with reference to Kuro Games' [Wuthering Waves Derivative Works Guidelines](https://wutheringwaves.kurogames.com/p/en/produce.html).
