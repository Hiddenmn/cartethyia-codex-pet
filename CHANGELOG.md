# Changelog / 更新日志

## v3.0 — 2026-07-26

- Added complete Cartethyia → Fleurdelys → Cartethyia transformation loops to hover/jumping (row 4), Blocked/failed (row 5), and Ready/review (row 8).
- Built the Blocked transition with 30% and 65% intermediate stages; built Ready and hover transitions with a 50% intermediate stage and close-fitting wind-ring effects.
- Used exact `idle0` boundary frames and deterministic mirrored return frames so each transformation closes without an internal end-to-start cut.
- Tuned Fleurdelys to a coordinated semi-chibi proportion: mildly cute, with a smaller apparent head and eyes and a more elongated silhouette than Cartethyia.
- Preserved rows 0, 1, 2, 3, 6, 7, 9, and 10 pixel-for-pixel from v2.2.
- Added newly generated fan-art frames made with the built-in `image_gen`; no official reference images are included in the public repository or release package.
- Passed all 115/115 release QA gates.
- Did not modify Codex's `app.asar` or other application files.

- 为悬停/跳跃（第 4 行）、阻塞/失败（第 5 行）和就绪/复核（第 8 行）加入完整的“卡提希娅 → 芙露德莉斯 → 卡提希娅”变身闭环。
- 阻塞动作使用 30% 与 65% 两级中间形态；就绪和悬停动作使用 50% 中间形态与贴身风环特效。
- 使用完全一致的 `idle0` 首尾帧与确定性镜像回程，让每段变身在内部无缝闭环。
- 将芙露德莉斯调整为协调的半 Q 比例：保留适度可爱感，同时头部与眼睛的视觉比例略小、身形比卡提希娅更修长。
- 第 0、1、2、3、6、7、9、10 行相对 v2.2 逐像素不变。
- 新增同人帧使用内置 `image_gen` 生成；公开仓库与发布包均不包含官方参考原图。
- 通过全部 115/115 项发布 QA 检查。
- 未修改 Codex 的 `app.asar` 或其他应用文件。

## v2.2 — 2026-07-23

- Refined idle, waving, jumping, waiting, and review states with gentler expressions, smaller gestures, and restrained hair/cape secondary motion.
- Re-anchored the internal frames of front-facing actions to reduce whole-character snapping while retaining exact neutral entry and exit frames.
- Reduced the jump peak from 41 px to 28 px for a lighter, more compact hop.
- Corrected the fourth directional-running frame's head width from 86 px to 80 px and reduced the cycle-wide head-width range from 5 px to 4 px.
- Preserved all sixteen look-direction frames pixel-for-pixel from v2.1.1.
- Expanded release validation to 72 gates; all 72 passed.

## v2.1.1 — 2026-07-18

- Reduced directional runner head width from 104.29% to 101.84% of the idle reference.
- Corrected the first drag-running frame independently to remove the start-frame head-size pulse.
- Re-aligned the right-running row to the v2.1 centroid and baseline, then regenerated the left row by exact framewise mirroring.
- Added six release gates for head proportion and frame-to-frame stability.
- Preserved every non-directional animation and all sixteen look-direction frames from v2.1.0.

## v2.1.0 — 2026-07-17

- Rebuilt eight generated animation strips around a shared Cartethyia identity reference.
- Closed the idle loop and reduced its horizontal centroid range.
- Added exact neutral boundary frames to front-facing action states.
- Rebuilt jumping and directional running and removed unintended in-cell run sliding.
- Mirrored the approved right-running cycle frame-by-frame to produce the left-running cycle.
- Suppressed residual green-screen spill and regenerated release QA previews.

## v2.0.0 — 2026-07-11

- Initial public Cartethyia Codex pet package.
- Added nine standard animation states, sixteen look directions, and a Codex v2 8 × 11 atlas.
