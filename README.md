# Cartethyia & Fleurdelys Codex Pet / 卡提希娅・芙露德莉斯 Codex 宠物

An unofficial, non-commercial, dual-form fan-made pet for the Codex desktop app, inspired by Cartethyia and Fleurdelys from *Wuthering Waves*.

这是一个受《鸣潮》卡提希娅与芙露德莉斯启发、为 Codex 桌面应用制作的非官方、非商业双形态同人宠物。

Current release / 当前版本：**v3.0**

![Cartethyia and Fleurdelys Codex Pet preview](preview.png)

## v3.0 dual-form update / 双形态更新

- Three standard Codex actions now contain a complete Cartethyia → Fleurdelys → Cartethyia transformation loop:
  - Hover / jumping, row 4: a light transformation hop.
  - Blocked / failed, row 5: a protective transformation with 30% and 65% intermediate stages.
  - Ready / review, row 8: a composed transformation with a 50% intermediate stage.
- Ready and hover transitions use a close-fitting wind ring instead of a large effect envelope, reducing visual size jumps between adjacent frames.
- Every transformation uses a deterministic mirrored return path and begins and ends on the exact same Cartethyia `idle0` pixels.
- Fleurdelys uses a coordinated semi-chibi proportion: still mildly cute, but with a smaller apparent head and eyes and a more elongated silhouette than Cartethyia. The difference is intentional character design, while shared anchoring keeps the transition visually coherent.
- Rows 0, 1, 2, 3, 6, 7, 9, and 10 are pixel-for-pixel identical to v2.2, so idle, drag-running, waving, waiting, processing, and all look directions retain their previous behavior.
- The final atlas passed all **115/115** structural, continuity, closed-loop, proportion, preservation, and decoded-output QA gates.

- 三个 Codex 标准动作现在包含完整的“卡提希娅 → 芙露德莉斯 → 卡提希娅”变身闭环：
  - 悬停 / 跳跃（第 4 行）：轻巧的跳跃变身。
  - 阻塞 / 失败（第 5 行）：带 30% 和 65% 两级中间形态的防护变身。
  - 就绪 / 复核（第 8 行）：带 50% 中间形态的从容变身。
- 就绪与悬停过渡采用贴身风环，避免大范围特效放大相邻帧之间的视觉尺寸差。
- 每段变身都使用确定性的镜像回程，并以像素完全一致的卡提希娅 `idle0` 作为首尾帧。
- 芙露德莉斯采用协调的半 Q 比例：保留适度可爱感，但头部与眼睛的视觉比例略小、身形比卡提希娅更修长。两种形态的差异是有意设计，共用锚点则让衔接保持协调。
- 第 0、1、2、3、6、7、9、10 行相对 v2.2 逐像素不变，因此待机、拖拽跑步、挥手、等待、处理中以及所有环视方向都保留原有表现。
- 最终图集通过全部 **115/115** 项结构、连续性、闭环、比例、保留性和解码输出 QA 检查。

## How the transformation is triggered / 如何触发变身

| Codex state | Atlas row | Result |
|---|---:|---|
| Hover / jumping | 4 | Move the pointer over the pet to play the transformation hop. / 将指针移到宠物上，播放跳跃变身。 |
| Blocked / failed | 5 | Plays while the active task is blocked or failed. / 当前任务进入阻塞或失败状态时播放。 |
| Ready / review | 8 | Plays when Codex enters the ready/review state. / Codex 进入就绪或复核状态时播放。 |

The stock Codex runtime plays a non-idle action row for three complete cycles and then changes to the slow idle sequence. It does not expose a persistent form toggle, custom crossfade, interpolation, transition queues, or enter/exit metadata. External state changes can interrupt an action and replace it immediately. Therefore, v3.0 makes each available action internally smooth and closed, but it cannot guarantee an uninterrupted transformation or keep Fleurdelys active permanently.

Codex 原生运行时会把非待机动作完整播放三轮，然后进入慢速待机序列；目前没有开放持久形态开关、自定义淡入淡出、插值、过渡队列或进出场元数据。外部状态变化可能中断动作并立即替换当前状态。因此，v3.0 能保证现有动作内部平滑且闭环，但无法保证变身绝不被打断，也无法让芙露德莉斯永久保持显示。

This project does **not** modify Codex's `app.asar` or other application files.

本项目**不会**修改 Codex 的 `app.asar` 或其他应用文件。

## Features / 特性

- Codex v2 sprite atlas: 1536 × 2288 lossless WebP, 8 columns × 11 rows
- Nine standard animation states and sixteen look directions
- Transparent background and reduced-motion neutral frame
- `spriteVersionNumber` remains `2`; this is the Codex atlas-format number, not the release version
- New fan-art frames generated with Codex's built-in `image_gen`, then normalized and assembled locally

- Codex v2 图集：1536 × 2288 无损 WebP，8 列 × 11 行
- 九种标准动画状态与十六个环视方向
- 透明背景与减少动态效果时使用的中性帧
- `spriteVersionNumber` 保持为 `2`；它是 Codex 图集格式编号，不是本项目版本号
- 新增同人帧由 Codex 内置 `image_gen` 生成，再在本地完成归一化与图集组装

## Install / 安装

1. Create `%USERPROFILE%\.codex\pets\cartethyia\` on Windows, or `${CODEX_HOME:-$HOME/.codex}/pets/cartethyia/` on macOS/Linux.
2. Copy `pet.json` and `spritesheet.webp` into that directory.
3. Open Codex **Settings → Pets**, then choose **卡提希娅・芙露德莉斯**. If it is not listed yet, restart Codex once.

Windows PowerShell example:

```powershell
$dest = Join-Path $HOME '.codex\pets\cartethyia'
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item .\pet.json, .\spritesheet.webp -Destination $dest -Force
```

## Files / 文件

- `spritesheet.webp` — final Codex v2 animation atlas / 最终 Codex v2 动画图集
- `pet.json` — custom-pet metadata / 自定义宠物元数据
- `preview.png` — contact-sheet preview / 图集预览
- `CHANGELOG.md` — release history / 版本历史
- `QA-SUMMARY.md` — v3.0 validation summary / v3.0 验证摘要
- `NOTICE.md` — rights and fan-work notice / 权利与同人作品声明
- `SHA256SUMS` — integrity hashes / 完整性哈希

## Rights notice / 权利说明

This public repository is a fan-work distribution package, not an official release and not an open-source grant for the underlying character artwork. No official reference images are included in the repository or release ZIP; references used during private production remain outside the public package. See [NOTICE.md](NOTICE.md) before redistributing or modifying the files.

本公开仓库是同人作品分发包，不是官方发布，也不代表角色美术采用开源授权。仓库和发布 ZIP 均不包含官方参考原图；制作阶段私下使用的参考资料不会进入公开分发包。转载或修改前请阅读 [NOTICE.md](NOTICE.md)。

The project was prepared with reference to Kuro Games' [Wuthering Waves Derivative Works Guidelines](https://wutheringwaves.kurogames.com/p/en/produce.html).
