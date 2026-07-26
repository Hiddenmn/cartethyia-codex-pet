# v3.0 QA Summary / QA 摘要

The final `spritesheet.webp` passed **115/115** automated release gates at original decoded RGBA resolution.

最终 `spritesheet.webp` 在原始 RGBA 解码分辨率下通过全部 **115/115** 项自动化发布检查。

## Structure / 结构

- Format: lossless WebP with RGBA transparency / 格式：带 RGBA 透明通道的无损 WebP
- Atlas: 1536 × 2288 px / 图集：1536 × 2288 px
- Grid: 8 columns × 11 rows / 网格：8 列 × 11 行
- Cell: 192 × 208 px / 单格：192 × 208 px
- Codex format: `spriteVersionNumber: 2`
- Unused cells are fully transparent / 未使用单格完全透明
- Transparent RGB residue: zero / 透明像素 RGB 残留：0
- Green-fringe pixels: zero / 绿幕边缘像素：0
- Edge-touch pixels: zero / 接触单格边缘的像素：0
- Reduced-motion neutral frame equals `idle0` / 减少动态效果中性帧与 `idle0` 完全一致
- Decoded PNG/WebP pixel difference: zero / PNG 与 WebP 解码像素差异：0

## Dual-form continuity / 双形态连续性

| Trigger / 触发状态 | Row / 行 | Forward path / 正向过渡 | Return / 回程 |
|---|---:|---|---|
| Hover / jumping / 悬停・跳跃 | 4 | `idle0` → 50% → Fleurdelys / 芙露德莉斯 | Exact mirrored recovery to `idle0` / 精确镜像回到 `idle0` |
| Blocked / failed / 阻塞・失败 | 5 | `idle0` → 30% → 65% → Fleurdelys A/B / 芙露德莉斯 A/B | Exact mirrored recovery to `idle0` / 精确镜像回到 `idle0` |
| Ready / review / 就绪・复核 | 8 | `idle0` → 50% → Fleurdelys canonical hold / 芙露德莉斯基准形态停留 | Exact mirrored recovery to `idle0` / 精确镜像回到 `idle0` |

- Every changed action begins and ends with the exact Cartethyia `idle0` pixels.
- Reverse transition frames are deterministic copies of their matching forward stages, not separately approximated redraws.
- Ready and hover use close-fitting wind rings to limit effect-envelope growth and reduce apparent scale jumps.
- The Blocked action uses two intermediate stages to distribute the larger costume and silhouette change across adjacent frames.
- 每个变更动作都以像素完全一致的卡提希娅 `idle0` 开始和结束。
- 反向过渡帧是对应正向阶段的确定性复制，不是另行近似重绘。
- 就绪与悬停动作使用贴身风环，限制特效范围并减小视觉尺寸跳变。
- 阻塞动作使用两级中间形态，将较大的服装与轮廓变化分散到相邻帧。

## Proportion target / 比例目标

Fleurdelys is intentionally not identical in proportion to Cartethyia. The final target is coordinated semi-chibi: mildly cute, but with a smaller apparent head and eyes and a more elongated body silhouette. Shared foot baselines, horizontal anchors, transition envelopes, and exact boundary frames keep this deliberate difference from becoming a one-frame proportion pulse.

芙露德莉斯的比例有意不与卡提希娅完全相同。最终目标是协调的半 Q 形象：保留适度可爱感，但头部与眼睛的视觉比例略小、身体轮廓更加修长。统一的脚底基线、水平锚点、过渡范围与精确边界帧，避免这种设计差异变成单帧式的比例脉冲。

## Preservation / 保留性

Rows 0, 1, 2, 3, 6, 7, 9, and 10 are pixel-for-pixel identical to the v2.2 atlas. This preserves idle, right/left drag-running, waving, waiting, processing, and all sixteen look-direction frames.

第 0、1、2、3、6、7、9、10 行与 v2.2 图集逐像素完全一致，保留待机、左右拖拽跑步、挥手、等待、处理中以及全部十六个环视方向帧。

## Runtime limitation / 运行时限制

Stock Codex plays each non-idle state row for three complete cycles and then enters the slow idle sequence. It performs direct state replacement and does not expose a persistent form toggle, custom crossfade, interpolation, transition queues, or enter/exit metadata. External state changes may interrupt a transformation. The 115/115 result validates the atlas and its closed action loops; it does not claim to change those runtime behaviors.

Codex 原生运行时会将每个非待机状态完整播放三轮，再进入慢速待机序列。它会直接替换状态，且未开放持久形态开关、自定义淡入淡出、插值、过渡队列或进出场元数据；外部状态变化可能中断变身。115/115 的结果验证的是图集及其动作闭环，并不表示这些运行时行为已被修改。

## Scope and provenance / 范围与来源

- New fan-art frames were generated with Codex's built-in `image_gen` and assembled locally.
- Official reference images used during private production are not included in the public repository or release ZIP.
- Codex's `app.asar` and all other application files were left unchanged.

- 新增同人帧由 Codex 内置 `image_gen` 生成，并在本地完成组装。
- 制作阶段私下使用的官方参考原图不包含在公开仓库或发布 ZIP 中。
- Codex 的 `app.asar` 及其他应用文件均未修改。
