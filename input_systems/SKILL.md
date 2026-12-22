# Input Systems: Actions, Deadzones, Buffering, Rebinding

Adapted for Muse on 2026-12-20 from input-systems in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Gameplay reads named actions (jump, attack, move); bindings from keys, buttons and touch are data. That one indirection gives rebinding, multi-device support and most input accessibility. Engine input assets (Unity Input System, Unreal Enhanced Input, Godot InputMap) implement the same architecture.

## When to use

- Designing an input layer: actions, per-device bindings, device detection, prompts.
- Stick deadzones and response curves, buffering discrete presses, a rebinding
  screen with conflicts, or accessible controls (full remap, toggle vs hold).
- Not for coyote time/jump buffering/variable jump height (platformer), hit-stop
  interaction (game_feel), writing the bindings file (save_systems), or menu focus
  rules (game_ui_ux).

## Workflow

1. Inventory before editing: list existing actions and grep gameplay code for raw
   key reads; raw reads are the first thing to replace. Preserve the project's
   engine version and existing bindings unless migration is requested.
2. Name actions by intent, not by key; give each a keyboard and a gamepad binding,
   and route touch through the same actions. On-screen touch controls stay small,
   draggable where practical, and never obscure game content.
3. Match the read to the action: edge (pressed this frame/tick) for discrete actions,
   held or axis for continuous ones. A held check for jump re-fires every frame; an
   edge check for movement drops held input.
4. Filter analog input with a radial deadzone on vector length — never per-axis,
   which clips diagonals — then rescale from the deadzone edge so motion ramps from
   zero. Keep the response curve (exponent) separate from sensitivity (gain), expose
   both in settings, and validate settings (0 ≤ dead < 1) instead of silently
   stopping movement. Cap combined axis length so diagonals are not faster.
5. Buffer discrete presses that arrive slightly early (about 0.1–0.2 s for attacks
   and dodges), timestamped in game time so the window freezes during pause and
   hit-stop; consume clears the entry so one press fires once, clear all on death,
   pause, cutscene and scene change, and resolve simultaneous actions by fixed priority.
6. Rebinding: capture the next real input (ignore releases, key echo, stick noise),
   bind the physical key position so WASD stays put on AZERTY/QWERTZ while showing
   the layout's own label, detect conflicts and offer swap or cancel, replace only
   the same device kind's binding, store gamepad bindings for all devices unless
   pads are assigned deliberately, save, and offer reset to defaults. Keep one way
   back to the pause menu that cannot be unbound, and surface conflicts/caps in
   Vietnamese UI text that is not cut, covered or overlapped.
7. Track the last device that sent input and swap prompt glyphs on every change
   without a restart; never show "Press Space" to a gamepad player. Offer toggle vs
   hold, single-input alternatives to chords, and adjustable windows/sensitivity.

## Gotchas

- Comparing input event objects with equality is always false; use the engine's
  action-has-event or exact-match test, where axis direction and modifiers count —
  loose matching flags opposite stick directions as a conflict.
- Two actions never active together (menu vs gameplay) may share a key; list such
  pairs explicitly instead of deleting the audit. Steam Input can report every pad
  as Xbox, so name/ID checks may pick wrong glyphs; ask Steam for the real type.
- A buffer counted in wall-clock time expires during hit-stop; a rebound pad button
  bound to device 0 works only for player 1.

## Verification

- Audit bindings headlessly: every action has keyboard/mouse and gamepad bindings
  (with named exceptions) and no unintended conflicts; exit non-zero on problems.
- Unit-test pure parts with fixed inputs: deadzone at 0, at the edge, on a diagonal;
  a buffered press fires once and expires after its window.
- Re-grep for raw key reads (zero outside debug tools), then rebind, relaunch and
  trigger through the new binding in the real build at phone and desktop widths;
  report physical-device checks separately from virtual ones. Never claim a device
  test that was not run, and do not invent binding data.

## Related skills

- platformer for jump feel; game_ui_ux for focus/navigation; save_systems for
  persisting bindings; camera_systems for look sensitivity and invert;
  game_feel for freeze/buffer interaction.
