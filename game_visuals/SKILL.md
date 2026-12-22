# Game Visuals: Turning a Look into Lighting and Effects

Adapted for Muse on 2026-12-20 from game-visuals in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Translate a player's plain-language wish about a game's appearance into concrete
lighting, material, particle and rendering choices, then judge the result in motion.

## When to use

- Requests like "make it feel rainy", "sparkles in the air", "wet streets reflecting
  the signs", "more cinematic", or a complaint that everything looks like plastic.
- Choosing between baked/dynamic indirect light, emissive plus coloured light, planar
  or screen-space reflections, bloom, fog and post effects for a named target device.
- Diagnosing shimmering floors, light leaking into corners, or a look that collapses
  when the camera turns.
- Not for drawing new art files (create_game_assets), writing shader maths from
  scratch, or fixing one known engine emitter/API error.

## Workflow

1. Inspect the real scene first: art direction, camera, current lights, renderer and
   target device. Preserve the project's style, engine version and renderer unless a
   change is requested; never invent scene data you have not seen.
2. Pin down the visible moment that must change and how success will be judged, e.g.
   a broken red reflection streak under each sign that shifts as the view turns while
   road markings still read clearly. If a detail is open, try a reversible sample
   instead of asking the user to pick a render pipeline.
3. Map words to causes before touching settings: sparkle may be view-dependent glints,
   drifting motes or a collection burst; unwanted sparkle while panning usually means
   aliasing from fine normal maps, filtering or subpixel highlights. "Plastic" points
   to uniform roughness, wrong colour space, or metal/paint confusion. "Cinematic"
   starts with composition, a motivated light source, layered depth and value control,
   not with a filter.
4. Prefer the cheapest technique that delivers the cue on the target: emissive plus a
   restrained halo and real coloured light on the ground beats halo alone; raising
   exposure to fake bounce also blows out the window. If hardware ray tracing is
   explicitly required, verify device, API, engine and active settings actually run
   it, and label any fallback as a fallback.
5. Surface cost before committing: expected frame-time impact, resolution/overdraw
   trade-offs, and any setting the player can reduce. Keep the brightest accents in a
   few places; quieten the background before raising particle counts or bloom.

## Gotchas

- Screen-space effects lose information outside the frame, so reflections and bounce
  can vanish mid-turn; test a probe, planar or other supported fallback.
- A cue that only exists at full effects settings disappears for players who reduce
  effects; keep a stable shape, sound or motion cue, avoid rapid high-contrast
  flashes, and respect motion/accessibility settings.
- "Crisp like 4K" mixes output size, render scale, texture detail, filtering, UI
  scaling and motion clarity; check each separately and read real frame dimensions.
- Effects must never cover gameplay information: Vietnamese UI text stays readable,
  not cut, covered or overlapped, and hazards/pickups stay distinguishable.

## Verification

- Compare the same route with and without the change, holding camera, exposure, time
  of day and seed comparable; inspect a still, a slow pan and a busy moment at play
  size, plus a second angle and the least capable available target.
- Verify in the real build at phone and desktop widths; record frame time, clarity
  and new errors, and state plainly which device/renderer checks were not possible.

## Related skills

- create_game_assets for the source art; game_feel for event bursts versus ambient
  glints; performance_optimization when the look also caused a slowdown;
  camera_systems for framing; web_game_playtest for browser captures.
