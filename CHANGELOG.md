# Changelog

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
