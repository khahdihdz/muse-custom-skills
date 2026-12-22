# Grid and Logic Puzzle Design

Adapted for Muse on 2026-12-20 from puzzle in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Own discrete board puzzles: rules engine, resolution order, undo, solvability and measured difficulty. The board model is the only truth; the view replays the list of changes each move produced, never reading a half-updated board.

## When to use

- Match-3 cascades, Sokoban-style pushing, sliding tiles, merge games, nonogram/Sudoku-style unique-solution grids, rule-changing board games.
- Writing a solver or level generator, ordering levels by difficulty, fixing undo drift, soft-locks or unsolvable levels.
- Not for physics puzzlers or puzzle platformers (`platformer`), card zones (`card_game`), or turn-based dungeon runs.

## Workflow

1. Model the board as plain data — grid of cell values plus counters and RNG state — with a pure apply(state, move) returning the new state and an event list. Animation consumes events; input during resolution is ignored or queued, never applied mid-cascade.
2. Write the resolver for the family and loop until stable where rules cascade. Match-3: find runs of 3+, decide special pieces from match shape and swapped cell before clearing, then clear, apply gravity, refill from a seeded RNG, and repeat; starting numbers 8x8 or 9x9, 5-6 colours, hint after about 5 s idle. Four in a line makes a line-clear piece, an L/T of five an area bomb, five in a line a colour bomb.
3. Push puzzles: push one box, never pull; precompute dead squares (non-goal corners, wall edges with no goal) and flag or offer restart when a box enters one. Difficulty comes from minimum pushes and states explored, not board size.
4. Sliding puzzles: half of random arrangements are unsolvable, so check inversion parity before shipping a scramble. Merge games: slide, merge equal neighbours once per move, then spawn (the reference spawn is 2 at 90%, 4 at 10%).
5. Logic grids: exactly one solution, reachable by deduction alone with no guessing; grade difficulty by the hardest deduction rule the solver needed. Rule-changing games: rules are board objects, re-derived after every move before win checks.
6. Build undo and restart from day one: snapshot board, score, counters and RNG state together before every move, so undo can never reroll a refill.
7. Write a solver early — BFS or A* for push/slide, line or constraint solver for logic grids, move-existence for match-3. It validates levels, measures difficulty and powers hints. Generate solvable levels backwards from the solved state with inverse moves, or generate then solve, always keeping the seed; never ship an unchecked scramble or invented level data.
8. Order levels by measured difficulty, introducing one mechanic at a time: teach it alone, test it, then combine with a known mechanic. Surface move limits, undo/restart availability and costs in Vietnamese UI that is never cut or covered.

## Gotchas

- Cascades miss matches: resolution ran once instead of looping to stability.
- Special piece in the wrong cell: decided after clearing instead of from shape and swap cell first.
- Undo rerolls the refill: RNG state missing from the snapshot.
- Visuals desync: animation read a half-updated board instead of the event list.
- Soft-lock with no moves: no deadlock check; reshuffle keeping piece counts with no free matches, or end the level cleanly.
- Two valid answers in a logic grid: generator never searched for a second solution; reject the level or add a clue.
- Difficulty jumps: levels ordered by guess instead of solver effort.

## Verification

- Solver solves every shipped level; print minimum moves and states explored per level and flag ordering that disagrees with difficulty.
- Logic grids: solver finds exactly one solution without guessing.
- Undo: hash the full state, make a random move, undo, compare hashes — repeat 1,000 times.
- Match-3: 10,000 generated boards have no ready-made match and at least one valid move; input during a cascade is ignored or queued.
- Run these in the project's real test runner or engine build where available and report the numbers; say plainly what was not run in-editor or on device.

## Related skills

- `level_design` for teaching order, `procedural_gen` for seeded generation, `save_systems` for progress and daily seeds, `game_feel` for match feedback, `game_ui_ux` for board and HUD layout.
