# Cartethyia Codex Pet / 卡提希娅 Codex 宠物

An unofficial, non-commercial fan-made custom pet for the Codex desktop app, inspired by Cartethyia from *Wuthering Waves*.

这是一个受《鸣潮》卡提希娅启发、为 Codex 桌面应用制作的非官方、非商业同人宠物。

Current release / 当前版本：**v2.1.1**

![Cartethyia Codex Pet preview](preview.png)

## v2.1.1 drag-running proportion fix / 拖拽跑步比例修正

- Reduced the directional runner's apparent head scale to match the idle state.
- Corrected the first running frame separately so drag start no longer produces a one-frame head-size pulse.
- Locked the right-running row to the v2.1 horizontal centroid and foot baseline, then mirrored it frame-by-frame for the left-running row.
- Preserved all non-directional animations and all sixteen look-direction frames from v2.1.0.
- Passed 28 structural/continuity gates plus 6 dedicated head-proportion gates.

- 缩小方向跑步动作的视觉头部尺寸，使其接近待机状态。
- 单独修正跑步第一帧，避免开始拖拽时出现一帧式的“头部变大”脉冲。
- 将右向跑步锁定到 v2.1 的水平重心与脚底基线，再逐帧镜像生成左向跑步。
- 完整保留 v2.1.0 的其他动作以及 16 个环视方向帧。
- 通过 28 项结构/连续性门槛和 6 项专门的头部比例门槛。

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

The release passed all 28 structural and continuity gates used for v2.1.0, plus 6 new head-proportion gates.

| Metric | v2.1.0 | v2.1.1 |
|---|---:|---:|
| Running median head width vs idle | +4.29% | +1.84% |
| Pose-normalized running head scale vs idle | +6.49% | +3.44% |
| Running horizontal centroid range | 0.82 px | 0.72 px |
| Running baseline range | 1 px | 0 px |
| Right/left running loop silhouette IoU | 0.827 / 0.827 | 0.818 / 0.818 |

Codex currently switches pet states directly and does not expose crossfade or interpolation controls. v2.1.1 therefore combines stable anchors with matched on-screen head scale. A direction change between front-facing idle and side-facing drag-running can still be perceptible because orientation must change in one runtime state switch.

Codex 当前仍是直接切换宠物状态，没有开放淡入淡出或插值参数。因此 v2.1.1 同时使用稳定锚点和匹配的屏幕头部尺寸来减轻切换感。正面待机与侧面拖拽跑步之间仍可能看出方向瞬时变化，这是运行时机制的剩余限制。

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
- `QA-SUMMARY.md` — v2.1.1 validation summary
- `NOTICE.md` — rights and fan-work notice
- `SHA256SUMS` — integrity hashes for repository package files

## Rights notice / 权利说明

This repository is a public fan-work distribution package, not an official or open-source release of the character artwork. No official source images are included. See [NOTICE.md](NOTICE.md) before redistributing or modifying the files.

本仓库只是公开可见的同人分发包，并不代表角色美术采用开源许可；仓库中不含官方参考原图。转载或修改前请阅读 [NOTICE.md](NOTICE.md)。

The project was prepared with reference to Kuro Games' [Wuthering Waves Derivative Works Guidelines](https://wutheringwaves.kurogames.com/p/en/produce.html).
