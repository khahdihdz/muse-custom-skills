# Camera Systems: Follow, Orbit, Bounds, No Jitter

Adapted for Muse on 2026-12-20 from camera-systems in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

A good camera follows smoothly at any frame rate, leads the action, never shows
outside the level and never clips through walls. Prefer the engine's built-in rig
before hand-rolling one.

## When to use

- 2D follow with deadzone and look-ahead, third-person orbit, first-person look,
  group framing or split-screen.
- Fixing jitter, snapping, motion sickness, wall clipping, or a camera that peeks
  past the level edge.
- Not for shake timing/intensity (game_feel triggers it; this skill only exposes the
  offset), physics timestep jitter, player movement, or look-sensitivity curves
  (input_systems).

## Workflow

1. Decide what the camera serves: platformer (lead the jump, reveal hazards),
   top-down (centre with deadzone), third-person (orbit plus collision),
   first-person (look only). Preserve the project's style, version and framing.
2. Use the built-in rig first — Godot Camera2D smoothing/limits/drag margins or
   SpringArm3D; Unity Cinemachine 3 composers, orbital follow, deoccluder and
   confiner — and hand-roll only what the rig cannot do.
3. Smooth frame-rate-independently with `1 - exp(-rate * dt)` (rate roughly 5–12) or
   a critically damped spring such as SmoothDamp. A fixed per-frame lerp factor is
   floatier at 30 FPS and snappier at 144 FPS.
4. Add a deadzone, then look-ahead eased toward its goal so direction flips do not
   whip: move the focus only by the overflow beyond the deadzone box, then aim ahead
   of travel. Choose box versus circular deadzone deliberately.
5. Clamp the view, not the centre, to the level rectangle accounting for zoom:
   centre stays within [min + half_view, max − half_view], centred on any axis where
   the level is smaller than the view.
6. For 3D, separate look from collision: yaw/pitch on a pivot with pitch clamped
   (about −80° to +45° orbit, ±80° first-person), and a spring arm or occlusion ray
   with probe radius slightly larger than the near-plane half-size pulls the camera in.
7. Update after the target moves (late update / after physics) and follow the
   interpolated transform when physics interpolation is on. Keep the camera on its
   own branch, not parented to the player. Compose shake last: smooth follow first,
   then add the game_feel offset, so follow never fights shake. Floating controls
   or buttons over the view stay small, draggable, and never obscure the action or
   Vietnamese UI text.

## Gotchas

- Jitter while following a physics body: body moves at the physics tick, camera at
  display rate. Enable physics interpolation and follow the interpolated transform,
  or follow in the physics step; mixing the two is what jitters.
- One-frame lag from updating before the target moves; unclamped pitch flipping over
  the top; captured-mouse sensitivity changing with window size when using scaled
  relative motion instead of screen-relative motion.
- Slingshot after teleport or respawn: hard-cut and reset smoothing state, or
  fast-ease deliberately. No deadzone in a twitchy game makes the camera twitch
  with every micro-movement. Surface motion-reduction options (look-ahead, shake,
  FOV effects) before use for motion-sensitive players.

## Verification

- Step follow code headlessly with a target at fixed speed for 2 s at dt = 1/30 and
  dt = 1/144 and compare trail distance; exponential smoothing stays close at both
  rates, a fixed lerp factor diverges — that divergence is the failure signal.
- Follow the same path past corners, walls and level edges at two render rates in
  the real build at phone and desktop widths; check the player's screen position,
  first frame of any snap/reveal, clipping and edge reveal. Report checks that
  needed a real device or controller and were not run; never invent measurements.

## Related skills

- game_feel for shake trauma and triggers; input_systems for sensitivity, invert
  and stick curves; platformer for what the camera must reveal; game_ui_ux for HUD
  safe areas over the framed view.
