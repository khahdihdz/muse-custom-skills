# Game Feel: Juice for Working Mechanics

Adapted for Muse on 2026-12-20 from game-feel in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Make an action that already works feel as good as it plays, using proportionate
feedback: trauma-based shake, hit-stop, eased tweens, squash and stretch, flash,
knockback and sound. Keep visual changes off collision bodies.

## When to use

- A hit, jump, landing, dash, pickup, death or button press works but feels flat,
  weightless or unconvincing.
- Tuning shake, hit-stop, easing, squash/stretch, number pops, or deciding how much
  juice is enough and adding reduce-shake/reduce-flash options.
- Not for coyote time and jump maths (platformer), input buffering (input_systems),
  camera follow (camera_systems owns framing; this skill writes its shake offset),
  HUD layout (game_ui_ux), or audio mixing.

## Workflow

1. Find the event: play the interaction with effects off, confirm input registers on
   time and success is readable, then hook a real state change (hit, landed,
   picked_up). Add a signal/event if none exists instead of polling; suppress
   duplicate cues under prediction or rollback replay.
2. Tier every event and fire each tier as one bundle so feedback stays proportional:
   small (trauma 0.10–0.20, no hit-stop, 0–4 particles, tick sound; footsteps,
   coins), medium (0.30–0.50, 0.04–0.06 s stop, 6–12 particles, flash; normal hit,
   landing), large (0.70–1.00, 0.10–0.15 s stop, 20–40 particles, flash/zoom/number;
   crit, boss hit, death). Start with 2–3 channels, add one at a time.
3. Shake from decaying trauma: amplitude follows trauma squared, driven by noise or
   summed sines, applied to the camera offset or a visual-only pivot — never the
   physics body. Decay in real time so shake does not freeze off-centre in hit-stop.
4. Hit-stop has one owner for game speed: keep the slowest speed until the last
   deadline, restore the speed from before the first hit, wait in real/unscaled time,
   one stop per impact, and never speed the game up during existing slow motion.
   In multiplayer prefer local visual feedback over slowing the whole simulation.
5. Ease what moves: overshoot/back for pops, ease-out for settling, ease-in only for
   anticipation; squash/stretch on a visual child so collision is unchanged, and
   every effect ends exactly at its rest value. UI tweens run on unscaled time.
6. Ship accessibility controls — shake strength 0–100%, reduce flashing, reduce
   camera motion — and surface these caps/actions to the player before use. With all
   reduced and sound muted, the outcome must still read. Buttons and overlays stay
   small and must not obscure game content or Vietnamese UI text.

## Gotchas

- Random per-frame offsets buzz like static; scaled-time timers never end a freeze;
  overlapping stops restore time early unless they share one deadline.
- Time scale does not slow audio in common engines, so long freezes play impact
  sound over a frozen picture; keep stops short (under about 0.15 s) and buffer
  input through them so feedback never feels like lag.
- Over-juicing routine actions causes nausea and hides real impacts; footsteps get
  the small tier or nothing. Large bright flashes stay at or under three per second,
  with a reduce-flashing option replacing them with a tint.
- Scale drift or undecayed shake stops reading as feedback; snap to rest on finish,
  scene change and shutdown. Preserve existing project style and version; tune from
  the real mechanic, never invented values presented as measured.

## Verification

- Fire the event twice about 30 ms apart and assert time scale returns to its
  pre-hit value after the longer stop, trauma reaches zero within its decay time
  even at time scale 0, and scale tweens end at rest; repeat across a scene change.
- Then play the real build at phone and desktop widths: the hit reads, nothing feels
  nauseating, and a late input during the freeze registers when play resumes.

## Related skills

- camera_systems for follow and the shake offset; input_systems for buffering;
  platformer for jump feel underneath the juice; game_visuals for burst versus
  ambient glints; game_ui_ux for button/HUD presentation.
