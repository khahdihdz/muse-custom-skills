# Prototype One Mechanic Fast and Decide Keep, Kill or Retune

Adapted for Muse on 2026-12-20 from prototype-fast in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

## When to use

- "Prototype this", a quick playable test of one mechanic, a greybox, or scoping a vertical slice for a pitch. The output is a decision, not a product.
- Use it to de-risk an idea before committing real time, or to judge whether prototype code should survive.
- Not for: a whole game (`game_loop`), a jam deadline with submission, level layout/blockout (`level_design`), publishing, or the production build of an already validated feature (engine or genre skill).

## Workflow

1. Write the brief before building, for example in `prototypes/<idea>/BRIEF.md`: the one uncertainty that could change the design, the core verb the player repeats, observable keep and kill signals, whether it is throwaway, and the user's timebox. Two questions means two prototypes; one that tests everything decides nothing.
2. Default to throwaway and contain it: a separate folder or test scene the main game never imports. One file is fine. Add production structure only when the user says the code will grow, then follow the existing architecture and keep the project's engine and version.
3. Greybox everything except the verb: boxes, capsules, default font, minimal audio. If the question depends on music, lighting or camera, make that part real too.
4. Instrument the question: show the judged values (speed, timing window, time to first success) in a debug HUD or trace, and put tuning values in named constants at the top so a retune is a one-line change. Surface caps and costs of any feature shown, even in a prototype.
5. Run it yourself first: perform the verb, make a deliberate mistake, retry. A self-test proves the mechanic works, not that anyone wants to replay it.
6. Get an uncoached playtest when possible: did the player do the core verb unprompted, how long did it take, did they replay, what felt off? Until then, mark conclusions provisional and separate mechanical observations from guesses about new players.
7. Record the verdict against the brief: keep (plan a rewrite in the real project), kill (one line on what was learned), or retune (change one constant and play again).

## Vertical slice variant

- For a pitch, choose one representative stretch with a decision, a consequence and a payoff. Make controls, signature mechanic, camera, feedback and intended look real; mock or skip the rest and label staged content in the pitch notes.
- Test from a cold launch through the payoff and a retry, on the presentation machine or target device. If only planning was requested, explain what to show and what to cut without creating a project.

## Keep, kill, retune signals

- Keep: a fresh player does the core verb on purpose within about 30 seconds unprompted, and replays without being asked, despite placeholder art.
- Kill: the verb only feels good after explanation, making it fun needs systems far beyond the prototype, or art and levels are being added to avoid admitting the verb is flat.
- Retune: one value is clearly off (too slow, window too tight); change it and play again before judging.

## Gotchas

- Polishing too early makes a flat verb look finished and delays the verdict; menus, art and audio are not the question.
- Without written kill criteria, every prototype "has potential" and nothing is cut. Decide the signal before anyone is attached to the code.
- Building inventory, saves or settings instead of the mechanic wastes the timebox; stub them.
- A keep verdict authorizes a rewrite in the real project, not copy-pasting prototype code and its assumptions into shipping systems.
- Prototyping inside the real codebase tangles experiments with production code and makes the spike expensive to delete. Keep Vietnamese labels readable and controls from covering the play area even in greybox form.

## Verification

- It launches cleanly with no console errors, the loop completes (start, verb, succeed or fail, restart), and the debug HUD shows the brief's values changing as expected.
- Nothing outside the prototype folder changed and the main game does not import it. The brief carries a result line with evidence, or is marked provisional with what still needs a player. A harness pass is not a phone or live pass.

## Related skills

- `game_loop` for the whole game, `level_design` when layout is the question, `game_feel` for juice only after the verb is proven, `phaser_core` or `unity_csharp_scripting` for the greybox itself.
