# Dialogue Systems

Adapted for Muse on 2026-12-20 from dialogue-systems in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Model conversation as a graph: nodes emit lines, choices branch, conditions gate
options, and one variable store remembers what the player did. Adopt a proven
runtime or a small data-driven runner; never invent a new scripting language.

## When to use

- Branching conversations, choice menus, conditions, flags and variables that
  later lines read; bark triggers; dead-end or unreachable-node bugs.
- Choosing between Ink, Yarn Spinner and a custom JSON/resource graph, or
  wiring a dialogue runtime into the game loop and save data.
- Not for visual-novel presentation/backlog/skip (`visual_novel`), quest logic,
  text-box widgets/layout (`game_ui_ux`), or persisting state (`save_systems`).

## Workflow

1. Inspect the project first: existing `.ink`, `.yarn`/`.yarnproject` files, an
   installed integration, or a JSON graph. Keep what already works and note the
   exact tool/language version before using version-specific syntax.
2. Choose the tool by need: Ink for prose-first flow with weave/gather and
   visit counts; Yarn Spinner for node-based dialogue with explicit commands
   into game code and built-in line IDs; a small custom runner (JSON graph plus
   a short interpreter) when no dependency is wanted.
3. Fix the node contract: a node yields a line (speaker plus line ID), a choice
   set, a command, or an end/jump. The runner hands lines/choices to the UI and
   waits for advance or selection.
4. Keep variables in one store outside the UI, declared up front with defaults,
   so cutscenes, tests and saves read the same state. Seed it from saved
   narrative state when a real conversation starts.
5. Author stable line IDs from day one and keep display text in per-locale
   string tables. For Vietnamese, translate naturally in context with pronouns
   fitted to each relationship, and confirm the font covers full Vietnamese
   glyphs including stacked diacritics before delivery.
6. Apply costs and one-time effects on the choice transition, not on a node the
   player can revisit; idempotent writes (opening a gate) may live on the node.
7. Evaluate conditions with a whitelisting evaluator, never `eval()` on data
   files or mods.

## Gotchas

- Literal display strings in scripts turn localization into a rewrite; Ink has
  no built-in line IDs, so tag lines yourself or translate whole files.
- Ink `*` choices are once-only and empty a looping hub menu; use sticky `+`.
  Bracketed choice text shows only in the choice, unbracketed text in output.
- After picking an Ink choice, call continue again or the branch prints nothing.
- Yarn undeclared variables compile with only a warning and start at zero/false/
  empty, hiding typos; declare every variable. Yarn 3 syntax fails in Yarn 2
  projects, so check the project language version.
- A node with no next, choices or end silently stalls the conversation.

## Verification

- Compile with the real toolchain (for example `inklecate` or `ysc compile`)
  and treat errors as failures; note warnings such as undeclared variables.
- Validate the graph: missing targets, exit-less nodes, undeclared variables and
  unreachable nodes must all be zero; then script a walk down each choice path.
- Play the conversation in the real build, including revisiting a hub, paying a
  cost once, and loading a save mid-branch. Mark best-choice hints only from
  real branch data, behind a toggle, never from guessed outcomes.

## Related skills

- `visual_novel` for reader-facing flow, `save_systems` for narrative state,
  `game_ui_ux` for text boxes and choice buttons.
