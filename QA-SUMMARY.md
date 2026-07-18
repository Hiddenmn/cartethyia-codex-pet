# v2.1.1 QA Summary

The final `spritesheet.webp` was checked at original RGBA resolution and passed **34/34** release gates: 28 structural/continuity gates and 6 dedicated head-proportion gates.

## Structure

- Format: lossless WebP with RGBA transparency
- Atlas: 1536 × 2288 px
- Grid: 8 columns × 11 rows
- Cell: 192 × 208 px
- Codex format: `spriteVersionNumber: 2`
- Unused cells: fully transparent
- Transparent RGB residue: zero
- Green-fringe pixels: zero
- Reduced-motion neutral frame: identical to idle frame 0

## Continuity

| Check | Result |
|---|---:|
| Idle horizontal centroid range | 0.72 px |
| Idle baseline range | 0 px |
| Idle loop silhouette IoU | 1.000 |
| Jump entry/exit silhouette IoU | 1.000 / 1.000 |
| Right/left running loop silhouette IoU | 0.818 / 0.818 |
| Directional-running baseline range | 0 px |
| Directional-running horizontal centroid range | 0.72 px |
| Directional-running area ratio | 1.071 |

## Drag-running head proportion

| Check | v2.1.0 | v2.1.1 | Gate |
|---|---:|---:|---:|
| Median head width | 85.0 px | 83.0 px | — |
| Head width relative to idle (81.5 px) | 1.0429 | 1.0184 | 0.98–1.02 |
| Pose-normalized head scale relative to idle | 1.0649 | 1.0344 | 0.95–1.05 |
| Frame-to-frame head-width IQR | 1.0625 px | 1.5 px | ≤ 2.5 px |

The previous v2.1.0 runner fails the two new scale gates in both directions; v2.1.1 passes all six. The right-running row is locked to the v2.1 centroid and baseline, and the left-running row is its exact framewise mirror.

The local production package contains 23 real-timing GIF previews, a four-row before/after drag-transition storyboard, a full end-to-start state matrix, per-frame bounding-box/centroid/brightness metrics, and machine-readable continuity and head-proportion reports.

## Runtime limitation

Codex currently performs direct state replacement. It does not expose pet-state crossfades, interpolation, transition queues, or enter/exit metadata. This release matches the visible scale and anchors of idle and directional running, but it cannot eliminate the instantaneous orientation change between front-facing idle and side-facing drag-running.
