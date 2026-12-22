# Build a Playable Game and Improve It Through Playtests

Adapted for Muse on 2026-12-20 from game-loop in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

## When to use

- "Make me a game", "surprise me", a complete game brief, or repeated build-playtest-polish rounds in any engine.
- Take creative ownership of what the user left open; a rough idea is enough to start. Ask one inviting question only when the user wants to shape it together, and skip questions on a clear brief.
- Not for: one focused fix (open the specialist via `gamedev_router`), a throwaway mechanic test (`prototype_fast`), browser QA alone (`web_game_playtest`), or coding an update/render loop as a programming concept.

## Workflow

1. Read the brief for the experience, device and delivery format. Keep an existing project's engine, version, style, saves and scope, and play it before editing. For a new game, choose a stack that fits the experience and can be built and run here; explain the choice in one sentence when it matters.
2. Find the moment worth playing twice: what the player does, what changes, and why they would retry differently. Put that moment into play early, in a representative stretch at the intended quality rather than a wide shallow shell.
3. Match effort to the budget below. A pass is one change tried and replayed after the first playable build; discarded changes count too. Stop earlier when a fresh review finds little worth changing, and always leave room to test the final file.
4. Play like a newcomer through ordinary controls: note the first hesitation, any misleading hint, and whether a no-effort strategy wins. Fix broken play and lost progress before polish.
5. Follow evidence, not taste alone: replay the same route and a different one, compare outcomes (times, scores, exit speeds), keep what helped, and restore just your edits when a change made things worse. Preserve the user's work throughout.
6. Load specialist skills only when they help the current step (`game_visuals` for look, genre skills for structure, engine skills for APIs). Surface every cap, cost, prerequisite and working action before the user tries a feature.
7. Hand over from a clean launch of the actual deliverable, not from the editor state you happened to leave open.

## Effort budgets

| Setting | Improvement passes | Typical focus |
|---|---:|---|
| Quick Play | Up to 3 | Controls and retry feel right |
| Arcade (default) | Up to 8 | Challenge, art and sound tuning |
| Overdrive | Up to 16 | Compare routes, camera and pacing |
| Insane | Up to 32 | Late play and performance in demanding scenes |
| Ultra | No fixed cap | Sustained work across milestones and sessions |

- The user's explicit limits on time, passes, tokens or cost always win over the table. Use Ultra only when the user explicitly opts in **and** gives a time or pass limit; "ultra graphics" describes a look, not this budget.
- Passes cannot predict token use or guarantee a runtime; check real usage where the host exposes it. For long or resumable runs, keep working notes with the best build, evidence, remaining budget and next idea, and resume by inspecting current files and replaying the last good route.

## Hand-over contents

- Lead with the file, link or simplest launch step, then the goal and controls in the player's terms.
- Report one useful before/after finding, what was tested and how, passes used (for example 5 of 8), and any real gaps: untested device, editor-only check, or behaviour verified only in code.
- Keep Vietnamese UI text fully visible, never cut, covered or overlapping, and keep controls from obscuring game content. Publishing, store submission or any spending needs the user's approval first.

## Gotchas

- A great screenshot can hide an unplayable game: a bot may bypass menus or use perfect timing. Retry through ordinary controls, including late and missed inputs.
- If the game cannot run here, make progress with available tests and name precisely what still needs a device or editor. Never claim a playtest that did not happen; a harness pass is not a phone or live pass.
- A skill cannot keep a closed app running, renew usage limits or switch models; leave a usable build and the next test instead.
- Do not invent game data, offsets or build compatibility for an existing game; work from the project's real files and mark unknowns as unknown.

## Verification

- Launch the delivered build fresh, play the main loop to an outcome, restart, and confirm controls, presentation at play size, and absence of build/runtime errors. Check phone and desktop widths for web builds with `web_game_playtest`.

## Related skills

- `gamedev_router` to pick specialists, `prototype_fast` when only one mechanic is in question, `game_feel` and `game_visuals` for polish passes, `verify_web_artifact_builds` before delivering a web build.
