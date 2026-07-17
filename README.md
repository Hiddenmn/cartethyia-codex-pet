# Cartethyia Codex Pet / 卡提希娅 Codex 宠物

An unofficial, non-commercial fan-made custom pet for the Codex desktop app, inspired by Cartethyia from *Wuthering Waves*.

这是一个受《鸣潮》卡提希娅启发、为 Codex 桌面应用制作的非官方、非商业同人宠物。

Current release / 当前版本：**v2.1.0**

![Cartethyia Codex Pet preview](preview.png)

## v2.1.0 animation update / 动画优化

- Rebuilt the idle loop with a fixed baseline, scale, and horizontal anchor.
- Added shared neutral entry/exit frames to waving, jumping, failed, waiting, processing, and review states.
- Rebuilt jumping as neutral → anticipation → apex → landing → neutral.
- Rebuilt directional running, removed unintended in-cell sliding, and derived the left cycle by framewise mirroring.
- Normalized brightness and removed chroma-key spill while preserving transparency.
- Kept all sixteen look-direction frames and the Codex v2 8 × 11 layout.

- 重做待机闭环，锁定脚底、缩放和水平重心。
- 挥手、跳跃、失败、等待、处理中和完成复核动作统一使用中性入口与出口帧。
- 跳跃调整为“站立 → 预备 → 顶点 → 落地 → 站立”。
- 重做左右跑步循环，消除角色在单格中的横向漂移；左向跑步由右向帧逐格镜像得到。
- 统一亮度并清除绿幕边缘残色，同时保留透明通道。
- 保留 16 个环视方向帧以及 Codex v2 的 8 × 11 图集结构。

## Verified improvement / 验证结果

The release passed all 28 structural and continuity gates used for v2.1.0.

| Metric | v2.0 | v2.1.0 |
|---|---:|---:|
| Idle horizontal centroid range | 10.23 px | 0.72 px |
| Idle last → first silhouette IoU | 0.728 | 1.000 |
| Jump entry silhouette IoU | 0.370 | 1.000 |
| Jump exit silhouette IoU | 0.501 | 1.000 |
| Right/left running loop silhouette IoU | lower / asymmetric | 0.827 / 0.827 |

Codex currently switches pet states directly and does not expose crossfade or interpolation controls. v2.1.0 therefore smooths the visible change through matched sprite endpoints and stable anchors. A direction change between front-facing idle and side-facing drag-running can still be perceptible because orientation must change in one runtime state switch.

Codex 当前仍是直接切换宠物状态，没有开放淡入淡出或插值参数。因此 v2.1.0 通过相同的动作端点与稳定锚点来掩盖切换。正面待机与侧面拖拽跑步之间仍可能看出方向瞬时变化，这是运行时机制的剩余限制。

## Features / 特性

- Codex v2 sprite atlas: 1536 × 2288 lossless WebP, 8 columns × 11 rows
- Nine standard animation states and sixteen look directions
- Transparent background and reduced-motion neutral frame
- `spriteVersionNumber` remains `2`; this is the Codex atlas format number, not the release version

## Install / 安装

1. Create `%USERPROFILE%\.codex\pets\cartethyia\` on Windows, or `${CODEX_HOME:-$HOME/.codex}/pets/cartethyia/` on macOS/Linux.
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
- `preview.png` — contact-sheet preview of the finished atlas
- `CHANGELOG.md` — release history
- `QA-SUMMARY.md` — v2.1.0 validation summary
- `NOTICE.md` — rights and fan-work notice
- `SHA256SUMS` — integrity hashes for repository package files

## Rights notice / 权利说明

This repository is a public fan-work distribution package, not an official or open-source release of the character artwork. No official source images are included. See [NOTICE.md](NOTICE.md) before redistributing or modifying the files.

本仓库只是公开可见的同人分发包，并不代表角色美术采用开源许可；仓库中不含官方参考原图。转载或修改前请阅读 [NOTICE.md](NOTICE.md)。

The project was prepared with reference to Kuro Games' [Wuthering Waves Derivative Works Guidelines](https://wutheringwaves.kurogames.com/p/en/produce.html).
