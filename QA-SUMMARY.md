# v2.1.0 QA Summary

The final `spritesheet.webp` was checked at original RGBA resolution and passed **28/28** release gates.

## Structure

- Format: lossless WebP with RGBA transparency
- Atlas: 1536 × 2288 px
- Grid: 8 columns × 11 rows
- Cell: 192 × 208 px
- Codex format: `spriteVersionNumber: 2`
- Unused cells: fully transparent
- Transparent RGB residue: zero
- Reduced-motion neutral frame: identical to idle frame 0

## Continuity

| Check | Result |
|---|---:|
| Idle horizontal centroid range | 0.72 px |
| Idle baseline range | 0 px |
| Idle loop silhouette IoU | 1.000 |
| Jump entry/exit silhouette IoU | 1.000 / 1.000 |
| Right-running loop silhouette IoU | 0.827 |
| Left-running loop silhouette IoU | 0.827 |

The local production package also contains 23 real-timing GIF previews, a full end-to-start state matrix, per-frame bounding-box/centroid/brightness metrics, and the machine-readable continuity report.

## Runtime limitation

Codex currently performs direct state replacement. It does not expose pet-state crossfades, interpolation, transition queues, or enter/exit metadata. This release improves perceived smoothness by matching sprite endpoints, anchors, scale, baseline, and brightness; it cannot eliminate the unavoidable instantaneous orientation change between front-facing and side-facing states.
