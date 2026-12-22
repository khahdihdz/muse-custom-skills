# Playtest a Browser Game With Real Inputs and Screenshots

Adapted for Muse on 2026-12-20 from web-game-playtest in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

## When to use

- A playable web build needs proof: canvas smoke test, automated replay, mobile tap, score or restart check, or verifying a fix in the running game.
- Combine with `verify_web_artifact_builds`: list changed behaviours first, then check each in the live build at phone width (about 360-430 px) and desktop width, on the actual address the user will open.
- Not for: building a whole game (`game_loop`), ordinary website QA with no gameplay, or fixing engine physics (`phaser_core` plus the relevant discipline).

## Workflow

1. Find the launch command, real controls, starting state and expected outcome. Run the build and relevant logic tests first; open a standalone HTML file offline or start a trusted local server on loopback. Use a fresh browser context with no personal login, and keep test saves isolated from real ones.
2. Pick an observable before, input, after sequence: score reads 0, move to a pickup, score becomes 1. Include a failure or alternate route, then restart in the same tab and confirm one action still counts once. Try holding the activation key on a focused button; native key repeat can fire multiple clicks.
3. Wait for an interactive control or gameplay state, not just a canvas element, which can appear before loaders or physics are ready. Drive real keys, clicks, taps and drags; never mutate the state under test to force a pass.
4. Capture opening, active play and outcome screenshots and inspect the whole viewport: controls covering the player, blank renderer, clipped or overlapping Vietnamese text, layout jumps. Check a short laptop viewport and a phone in both orientations; confirm the player can read cues and reach controls. Touch emulation cannot measure real phone GPU speed.
5. Read page exceptions, console errors, failed requests and HTTP failures, and confirm the state change and the screenshot agree. Scroll each screen for hidden content and wait in real time for timed behaviour.
6. When fixing problems, replay the same route on the changed build, then a new route. After a layout fix and redeploy, repeat the phone-width screenshot on the live address; served-file checks are not visual confirmation.

## Test plans

- A repeatable plan is a list of steps: click a selector, expect text, hold and release a key, capture a named screenshot, restart, expect the reset value. Adapt selectors, values and keys to the actual game, and use a fresh output folder per run.
- For canvas coordinates, compute positions from the on-screen canvas rectangle, not the drawing buffer, which can be much larger on high-DPI screens. Avoid coordinates tied to one viewport.
- Keep test dependencies and any test-only globals out of the production bundle, and stop only the local servers you started.

## Gotchas

- A test passes without moving because it asserted an already true value: establish the starting state, trigger a different outcome, and test the inverse on restart.
- A held key does nothing: check focus, overlays and pause state; hold through the state transition and release after it, since a single press may fall between update ticks.
- Every screenshot is black: confirm renderer and context and read page errors; a passing JavaScript assertion cannot prove rendering.
- A local page loads remote content: test standalone files offline to expose network dependencies. Neither offline nor loopback mode is a sandbox; use a trusted build.
- Header buttons expanding full-width at phone width can squeeze the title into a narrow column; check with the longest real labels in the shipped language.

## Verification

- Report reproduction steps, the evidence (screenshots, state values, error log), screen sizes checked, and whether checks ran on the deployed copy or only a local build.
- Name anything checked only in code or not checked at all. A harness or emulation pass is not a phone or live pass; ask the user to try what only a real device can reach.

## Related skills

- `verify_web_artifact_builds` for the full pre-delivery checklist, `game_loop` for improve-and-replay rounds, `phaser_core` and `threejs_scene_setup` when the failure is in engine setup, `game_ui_ux` for layout rules.
