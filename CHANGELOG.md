# Changelog

## v2.2 — 2026-07-23

- Refined idle, waving, jumping, waiting, and review states with gentler expressions, smaller gestures, and restrained hair/cape secondary motion.
- Re-anchored the internal frames of front-facing actions to reduce whole-character snapping while retaining exact neutral entry and exit frames.
- Reduced the jump peak from 41 px to 28 px for a lighter, more compact hop.
- Corrected the fourth directional-running frame's head width from 86 px to 80 px and reduced the cycle-wide head-width range from 5 px to 4 px.
- Preserved all sixteen look-direction frames pixel-for-pixel from v2.1.1.
- Expanded release validation to 72 gates covering structure, decoded PNG/WebP equality, continuity, internal recovery, jump arc, running proportions, and look-row preservation; all 72 passed.

## v2.1.1 — 2026-07-18

- Reduced directional runner head width from 104.29% to 101.84% of the idle reference.
- Corrected the first drag-running frame independently to remove the start-frame head-size pulse.
- Re-aligned the right-running row to the v2.1 centroid and baseline, then regenerated the left row by exact framewise mirroring.
- Added six release gates for absolute head width, pose-normalized head scale, and frame-to-frame head-width stability.
- Preserved every non-directional animation and all sixteen look-direction frames from v2.1.0.

## v2.1.0 — 2026-07-17

- Rebuilt eight generated animation strips around a shared Cartethyia identity reference.
- Closed the idle loop and reduced its horizontal centroid range from 10.23 px to 0.72 px.
- Added exact neutral boundary frames to front-facing action states.
- Rebuilt jumping and directional running; removed unintended in-cell run sliding.
- Mirrored the approved right-running cycle frame-by-frame to produce a cadence-matched left-running cycle.
- Suppressed residual green-screen spill and regenerated release QA previews.
- Added reproducible build and continuity-QA scripts to the private/local work package.

## v2.0.0 — 2026-07-11

- Initial public Cartethyia Codex pet package.
- Added nine standard animation states, sixteen look directions, and a Codex v2 8 × 11 atlas.
