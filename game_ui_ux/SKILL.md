# Game UI/UX: HUD, Menus, Scaling and Focus

Adapted for Muse on 2026-12-20 from game-ui-ux in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Fit the HUD and menu flow to the devices and inputs the game supports: anchors,
one scaling policy, safe areas, gamepad focus, screen stacks and event-driven HUDs.

## When to use

- Building a HUD, menu, inventory/shop screen or overlay; fixing UI that breaks at
  other resolutions, ignores safe areas, strands a gamepad user, or polls state
  every frame.
- Not for one engine's widget APIs/themes, button juice (game_feel), dialogue logic
  (dialogue_systems), rebinding logic (input_systems), or UI art (create_game_assets).

## Workflow

1. Inspect the project's UI first: stretch/CanvasScaler settings, theme, fonts,
   screen-switching code, target inputs. Preserve existing style and engine version.
2. Lay out with anchors and containers — edges, corners, centre, rows/columns/grids
   placing children. A hard-coded (x, y) is correct at exactly one resolution, and
   containers must size to content so Vietnamese text is never cut, covered or
   overlapped; allow roughly 30% growth over short English labels.
3. Set one scaling policy: a reference resolution (usually 1920×1080) scaling to fit,
   with an aspect rule — expand and anchor HUD corners outward by default, letterbox
   only when the design truly needs a fixed frame. Pixel-art UI needs integer scale.
4. Inset critical UI (health, timers, prompts) to the safe area; decorative art may
   bleed. Reapply on resize/orientation change, rounding inwards, and keep the last
   good layout if the OS reports an empty rectangle mid-rotation.
5. Make every screen gamepad-navigable: one control focused on open and again when a
   screen above closes, neighbours fixed where automatic guessing is wrong, a focus
   style distinct from hover, and focus plus mouse trapped inside modals.
6. Model screens as a stack: push overlays, pop for back, only the top screen takes
   input, the screen below regains focus. Boolean flag soup breaks by the third overlay.
7. Drive the HUD from events (health_changed, score_changed), setting the initial
   value once on connect because signals do not replay; never poll in the frame loop.
8. Keep controls and floating buttons small, draggable where they overlay gameplay,
   and positioned so they never obscure game content; surface caps, costs and
   available actions before the player commits.

## Gotchas

- Nothing focused on open strands a gamepad player; mouse movement must never leave
  the screen with nothing selected. Disabling input processing does not disable GUI
  buttons — use the engine's recursive focus/mouse behaviour for modal screens.
- Pause freezes the pause menu unless the overlay runs in always/unscaled mode.
- Text minimums: about 26 px at 1080p on TV/console, 18 px on PC, scalable to 200%
  without losing content; gameplay text needs at least 4.5:1 contrast, and colour
  must never be the only signal — add an icon, shape or label.
- Engine traps to check in the real project: Unity UGUI needs InputSystemUIInputModule
  (not StandaloneInputModule) with the Input System; RectTransform pivot must match
  its anchor corner or elements grow in every direction.

## Verification

- Headless focus check: open each screen in turn and fail if nothing holds focus.
- Size sweep in the real build at phone and desktop widths (e.g. 1280×720,
  2560×1080, 1080×2340), screenshotting each and inspecting for clipped or
  overlapping elements, safe-area violations and obscured gameplay.
- Navigate every menu without a pointer: initial focus, each direction, Back,
  reopening; distinguish synthetic navigation from a physical gamepad check.

## Related skills

- input_systems for device switching and rebinding screens; game_feel for button
  pops and transitions; dialogue_systems for conversation inside this shell;
  create_game_assets for icons and UI art.
