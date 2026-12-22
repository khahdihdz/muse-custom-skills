# Visual Novel

Adapted for Muse on 2026-12-20 from visual-novel in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Own the shape of a branching story and the reading conveniences players expect:
routes, endings, flags, save-anywhere, backlog, skip and auto-forward. The
script runtime steps through lines; this skill designs and checks the whole.

## When to use

- The game is mostly reading text with character art, backgrounds and choices,
  including dating sims and choice-driven story games.
- Planning routes/endings, affection thresholds, save behaviour, backlog, skip
  and auto modes, or proving every ending is reachable.
- Not for NPC dialogue inside another genre or Ink/Yarn integration code
  (`dialogue_systems`), and not for text-box widget code (`game_ui_ux`).
- For Ren'Py localization or mod-menu work on an existing game, use
  `renpy_localization_qa` first and apply this skill for story structure.

## Workflow

1. Identify the engine. In Ren'Py, save-anywhere, rollback, history, skip, auto
   and text speed already exist: restyle screens/preferences and spend effort
   on routes and flags instead of rebuilding reader systems.
2. Draw the route map before writing: common route, lock-in point (often about
   a third in), each route's endings, and a true ending gated on finishing
   others if wanted. Write required flags and thresholds beside each ending.
3. Size the script honestly: at roughly 200-250 words per minute, 1,000 words
   is 4-5 minutes. Offer a meaningful choice or reaction every 5-15 minutes,
   and let at least one later line visibly react to each important choice.
4. Track state as booleans for one-off decisions and counters for affection.
   Sum the maximum affection choices can grant and set ending thresholds below
   it with slack for missed choices.
5. Make saves resume the exact line with all flags; keep seen-text data in a
   persistent store shared by all saves so skip-read-only works across slots.
6. Set reader defaults deliberately: fast/instant text with a slider, skip
   that stops at choices and unseen lines, auto-forward delay scaled by line
   length, backlog of 100-200 lines, many save slots with thumbnail/date/
   chapter plus quicksave, autosave at chapter starts and before choices.
7. Keep strings in the script or a table keyed by stable line ID, leave room
   for roughly 30% longer translated text, and never bake text into images.
   Vietnamese builds need natural translation with pronouns fitted to each
   relationship and a font with full Vietnamese glyphs, stacked diacritics
   included, checked for tofu and overlap in the real build.

## Gotchas

- Saving only a checkpoint/node name resumes at the scene start, not the line.
- Editing or moving lines under a released save breaks old saves; keep stable
  IDs and released labels, and test loading saves from the previous build.
- In Ren'Py, story state declared with `define` is constant and will not save
  or reset correctly; use `default`.
- Skip running through new text means seen data is per-save or skip is set to
  all; store seen line IDs persistently.
- An unreachable ending usually means a threshold above the obtainable maximum
  or a flag set on one branch and read on another.
- Branch-and-merge with flags instead of fully separate trees per choice, or
  the script explodes; reserve full routes for big decisions.
- Typewriter reveal must set full text once and reveal by visible-character
  count, or wrapping jumps; first press completes the line, second advances.

## Verification

- Run the engine's own checks (for Ren'Py, lint and scripted tests) and a
  breadth-first walk over choices asserting every planned ending is reached,
  with depth caps and state dedupe on large scripts.
- Save at a choice, quit, load, and confirm the same line and choices return;
  on a fresh profile confirm skip stops at the first unseen line.
- Load an old save from the previous build, save again, load and save once
  more. Best-choice hints come only from real branch data, behind a toggle.

## Related skills

- `dialogue_systems` for Ink/Yarn runtimes, `save_systems` for slots and
  versioning, `renpy_localization_qa` for Ren'Py localization/mod delivery.
