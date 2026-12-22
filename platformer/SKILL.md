# Platformer Movement and Level Reach

Adapted for Muse on 2026-12-20 from platformer in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Own how a 2D jump feels and size the level around the measured jump, in tiles and seconds so numbers survive engine or tile-size changes. The engine skill supplies the body API; this skill supplies targets, assists and checks.

## When to use

- Side-view games whose core verb is jumping between surfaces; wall jumps, dash gaps, one-way platforms, checkpoints.
- Feel complaints: floaty or heavy jump, press not registering, falling off a ledge before jumping, head-bonking corners, tap hop too tall or short.
- Not for top-down movement without gravity (engine movement skill), 3D traversal, grid/turn-based movement (`puzzle`), generic input buffering (`input_systems`) or landing juice (`game_feel`).

## Workflow

1. Read the controller first: where velocity integrates, fixed tick rate, tile size, y direction, current constants. Keep the project's pinned engine version; derive targets from the game or a reference the user names, never from invented data.
2. Pick targets before constants. Starting points: full jump about 3.5 tiles, time to apex about 0.35 s, flat airtime 0.6-0.7 s, tap hop about 30% of full, fall gravity about 1.8x rise gravity, terminal fall 18-25 tiles/s and under half a tile per tick, coyote 0.1 s, jump buffer 0.1-0.15 s, air control about 0.65x ground acceleration.
3. Derive launch velocity and gravities from height and apex time, then simulate at the project's fixed tick: a naive gravity-then-move step peaks roughly v0*dt/2 short (about 5% of a 3.5-tile jump at 60 Hz). Design to the simulated apex or use a half-step update.
4. Count grace windows in whole ticks with tick stamps, not float countdowns, which silently lose a tick at some rates. Refresh coyote only while grounded and not rising; consume both buffer and coyote stamps when a jump fires so no second jump hides in the window.
5. Choose exactly one variable-height model: release cut (multiply upward velocity by 0.4-0.6 on release, also applied when a buffered press was already released before landing), a held launch-speed window, or higher rising gravity with button up. Mixing two doubles the effect.
6. Add assists one at a time and compare on the fixed tick: apex hang (about half gravity while held and slow near apex), ceiling corner correction up to half a tile sideways, wall-jump steering lock about 0.15 s. Resolve one buffered press in ground/coyote, then wall, then air-jump order.
7. Size the level to measured reach: critical-path platforms at least half a tile below reached apex, gaps at least one tile shorter than maximum gap reach; optional routes may use full reach. Teach each new move in safe space, then combine it, and always leave a recovery route so a missed tutorial jump cannot strand the player.
8. Surface caps and costs in the UI where relevant (dash charges, checkpoint rules) and keep Vietnamese labels fully visible, never cut or covered by HUD elements.

## Gotchas

- Jump height varies with frame rate: integration runs on variable dt. Move it to the fixed tick.
- Double jump inside coyote: coyote refreshed while rising, or not consumed on jump.
- Buffered jump always full height: the release happened before landing; check held state when the buffered jump fires.
- Ceiling hit keeps the jump sustained: zero upward speed and end the variable-height hold on head-bonk.
- Moving platform flings or double-carries the player: platform velocity added twice, or the controller does not carry riders at all; check the engine's leave-platform behaviour.
- Snagging on tile seams: merge level collision into larger shapes; use one capsule or rounded box for the player.
- Falling through thin floors: terminal speed moves over half a tile per tick; cap it or use continuous collision.
- Unity presses lost: latch input in Update, consume in FixedUpdate; never poll a pressed-this-frame call inside FixedUpdate.

## Verification

- Log tick, height for one jump from the firing tick; measured apex height and time to apex within 5% of target.
- Script edge cases and report each result: press one tick before landing; press then release before landing (must match an early release); press at coyote limit and one tick past it; tap versus hold; jump into a ceiling corner slightly off its edge.
- Run the real scene or headless engine test where available and say plainly what was not run in-editor or on device.

## Related skills

- `level_design` for teaching order and pacing, `camera_systems` for follow deadzone and look-ahead, `input_systems` for rebinding and gamepad, `game_feel` for landing feedback, `phaser_core` or the project's engine skill for the body API.
