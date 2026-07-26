# v2.2 QA Summary

The final `spritesheet.webp` was checked at original RGBA resolution and passed **72/72** release gates. The expanded suite covers atlas structure, decoded PNG/WebP equality, state boundaries, internal recovery, jump motion, directional-running proportions, and preservation of the look-direction rows.

## Structure

- Format: lossless WebP with RGBA transparency
- Atlas: 1536 × 2288 px
- Grid: 8 columns × 11 rows
- Cell: 192 × 208 px
- Codex format: `spriteVersionNumber: 2`
- Unused cells: fully transparent
- Transparent RGB residue: zero
- Green-fringe pixels: zero
- Edge-touch pixels: zero
- Reduced-motion neutral frame: identical to idle frame 0
- Decoded PNG/WebP pixel difference: zero

## Continuity

| Check | Result |
|---|---:|
| Idle horizontal centroid range | 0.54 px |
| Idle baseline range | 0 px |
| Idle loop silhouette IoU | 1.000 |
| Jump entry/exit silhouette IoU | 1.000 / 1.000 |
| Right/left running loop silhouette IoU | 0.818 / 0.818 |
| Directional-running baseline range | 0 px |
| Directional-running horizontal centroid range | 0.62 px |
| Directional-running area ratio | 1.071 |

## Smoother and cuter motion

- Idle, waving, jumping, waiting, and review now use gentler expressions, smaller gestures, and restrained hair/cape secondary motion.
- Front-facing action frames were re-anchored to reduce whole-character side-to-side snapping.
- Every front-facing action retains an exact idle-neutral first and last frame.
- Jump peak lift was reduced from 41 px to 28 px, with the peak kept in the middle frame and takeoff/landing baselines kept symmetric.
- All internal recovery checks for waving, failed, waiting, processing, and review passed their IoU, MAE, centroid, area, and baseline gates.

## Drag-running head proportion

| Check | v2.1.1 | v2.2 | Gate |
|---|---:|---:|---:|
| Fourth running-frame head width | 86 px | 80 px | 80–84 px target band |
| Cycle head-width range | 5 px | 4 px | ≤ 4 px |
| Median head width relative to idle | 1.0184 | 1.0123 | 0.98–1.02 |
| Frame-to-frame head-width IQR | 1.5 px | 2.0 px | ≤ 2.5 px |

Both directional-running rows pass the per-frame head-width, median-scale, range, IQR, loop, baseline, and area gates.

## Preserved direction frames

The two look-direction rows, containing all sixteen viewing directions, are pixel-for-pixel identical to v2.1.1: changed pixels `0`, maximum channel delta `0`.

The local production package contains 23 real-timing GIF previews, a four-row before/after drag-transition storyboard, a full end-to-start state matrix, per-frame bounding-box/centroid/brightness metrics, and machine-readable continuity and head-proportion reports.

## Runtime limitation

Codex currently performs direct state replacement. It does not expose pet-state crossfades, interpolation, transition queues, or enter/exit metadata. This release reduces visible snapping with exact neutral boundaries, stable anchors, smaller adjacent-frame changes, and matched running proportions, but it cannot eliminate the instantaneous orientation change between front-facing idle and side-facing drag-running.
