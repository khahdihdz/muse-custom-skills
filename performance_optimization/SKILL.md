# Performance Optimization

Adapted for Muse on 2026-12-20 from performance-optimization in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Work the loop in order: set a frame budget, measure, find the single limiting
bottleneck, fix that, measure again, and report numbers. Never optimize from a
guess, and keep what the player can see and feel.

## When to use

- Low or uneven frame rate, missed FPS targets, stutter, first-use hitches,
  periodic GC pauses, or a scene that slows down in big fights.
- Choosing what to optimize, setting per-subsystem/asset budgets, or adding a
  frame-time regression check.
- Not for build/download size, physics jitter (`physics_tuning` style work),
  network lag, or shader mathematics in isolation.

## Workflow

1. Turn the complaint into a number: 60 FPS is 16.67 ms per frame, 30 is
   33.3 ms, 120 is 8.33 ms. Save a repeatable worst-case scene, recorded input
   or fixed seed to measure against.
2. Record the real baseline in milliseconds; a fixed FPS readout hides change,
   since 4 ms and 15 ms frames can both display 60 FPS. For a diagnostic run,
   disable caps/VSync where supported, then restore player settings and verify
   at the intended cap.
3. Profile a release-like build on target hardware. Editor/debug numbers and
   deep-profile timings distort results and are never the reported result.
4. Separate working from waiting using CPU and GPU timelines, including sync
   stalls and present cost. The slower side sets the frame rate; fixing the
   non-limiting side changes nothing.
5. Fix the single biggest cost, preferring less work (cache, spatial partition,
   run less often, time-slice) over polishing a hot line. Test one explanation
   at a time, for example holding particle count constant while cutting screen
   coverage to expose overdraw.
6. Apply the matching lever: atlas/shared materials and instancing for draw
   calls, fewer large transparent layers for overdraw, lower render scale for
   fill rate, pooling and preallocated buffers for allocation/GC spikes, cached
   references instead of per-frame searches or string building.
7. Re-measure the same route on the same machine, at least three runs each;
   a change smaller than run-to-run spread is noise. Keep or revert on numbers.
8. Set budgets per subsystem and per asset (leave 20-30% headroom on mobile for
   thermal throttling) so the fix stays fixed.

## Gotchas

- Shader/pipeline compilation hitches appear the first time an effect or
  material shows and vanish on rerun due to driver caching; warm them early.
- A phone that starts smooth and degrades needs a sustained-session comparison,
  not an emulator viewport; check thermals, memory growth and accumulating work.
- Pooling everything retains memory and can hide cost; confirm allocation or
  destruction actually matters, and disable physics/callbacks/timers while idle.
- Some instancing switches are inert under newer render pipelines; confirm in
  the frame debugger which batching path is really active.
- Optimizing a prototype before it is fun or measured adds throwaway complexity.

## Verification

- Report hardware, build type, scene, before/after typical frame time and slow
  frames (p95/p99), the bottleneck found and the fix applied.
- Capture before/after at play size when the look must be preserved, including
  the busiest moment in motion, not only a still.
- State plainly what was measured headless or in-editor and what still needs
  the real device; verify the final result in the real build at the target cap.

## Related skills

- `game_visuals` for cheaper treatments that keep the look, `procedural_gen`
  and `game_ai` for common CPU hotspots to defer or slice.
