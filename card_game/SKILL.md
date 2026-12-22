# Card Game and Deckbuilder Rules Engine

Adapted for Muse on 2026-12-20 from card-game in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Own the rules engine: zones, draw, costs, effect resolution, rewards and balance math, including roguelike-deckbuilder run structure. Engine skills supply data assets and hand UI. Borrow reference frames and ideas, never another game's cards or text.

## When to use

- Deckbuilders, roguelike deckbuilders, TCG/CCG, solitaire, poker-hand scorers, card battlers — anywhere cards move between zones.
- Designing costs, draw, rewards, triggers, enemy intents or scoring formulas; fixing duplicated or vanishing cards, wrong resolution order, streaky shuffles.
- Not for grid dungeon runs, board matching/pushing rules (`puzzle`), or an RPG with a small card minigame (start in `rpg`).

## Workflow

1. Fix the frame in numbers before designing any card: deck size, hand size, draw per turn, resource per turn, end-of-turn hand rule, copy limits. Reference frames: a 10-card starter drawing 5 with 3 energy and discarding the hand; a 52-card deck with hand 8 playing up to 5; 30-card decks with hand cap 10 and mana ramping 1 to 10; 60-card constructed with max 4 copies and a 7-card opening hand.
2. Model zones and cards as data. Every card instance has a unique id and lives in exactly one zone; moving means remove from one list and append to another, never add-then-remove or remove by value. Card text maps to a list of ops run by one interpreter.
3. Pick the resolution model deliberately: a stack (last in resolves first) for response-heavy games, a queue (first in first) for simpler PvE. Order simultaneous triggers by a fixed key such as controller then timestamp, never hash-map order. Cap resolution depth (for example 100 pushes per action) and log when the cap stops a trigger loop.
4. Validate cost and targets before committing anything, then pay, move the card to a limbo zone while its effects resolve, and only afterwards send it to discard, exhaust or board — so a draw effect cannot reshuffle the card being played. Define overdraw explicitly (burn, discard or stop) and the empty-deck rule (reshuffle discard, fatigue or loss).
5. Price cards against a written power budget per resource (for example 1 energy buys about 6 damage or 5 block, an upgrade adds about half again). Zero-cost cards need a drawback or small effect; rares may exceed budget deliberately.
6. Respect deck dilution: a specific single card appears in a 5-card hand with probability 5/deck size, so skipping a reward or removing a weak card is often the strongest pick — put removal in the reward economy. Cycle time is deck size over draw per turn; thinning shortens it and is where infinite combos come from. Use hypergeometric math for draw-consistency tuning.
7. Fix scoring pipeline order in writing, for example base chips, added chips, added multiplier, multiplying multiplier, left to right in slot order; wrong stage order changes scores by orders of magnitude.
8. Deckbuilder rewards: after each fight offer 3 cards, pick 1 or skip, rarity weighted by act. Show enemy intent so PvE fights are planning puzzles. Surface caps, costs, hand limits and odds in Vietnamese UI, never cut or covered.

## Gotchas

- Card in two zones or gone: add-then-remove move, or removal by value with duplicate copies. Assert the one-zone invariant after every action.
- Played card reshuffled by its own draw effect: it reached discard before resolving; use the limbo zone.
- Trigger loops forever: no depth cap, or unordered trigger collection.
- Biased shuffle: sorting with a random comparator, or swapping with any index instead of 0..i. Use seeded Fisher-Yates and check the engine's random-range convention.
- Replays and undo drift: shuffle used the global RNG that particles and AI also consume. Give the deck its own seeded generator and save its state.
- Streaky-feeling shuffle: true randomness misread by players; add visible tools such as scry, mulligan or retain instead of hidden pity rules.
- Cancelled targeting half-changes the board: payment happened before validation.

## Verification

- Bot plays 10,000 random legal turns; after every action each card id is in exactly one zone and total count never changes.
- Shuffle uniformity: 24,000 shuffles of a 4-card deck put each of 24 orders near 1,000 (chi-square above about 41.6 at 23 degrees of freedom signals bias).
- Same seed and inputs replay to the same final state hash; a known trigger loop stops at the depth cap with a log line.
- Greedy bot plays the starter deck 1,000 turns; print damage and block per turn and size first enemies from it (about 3-4 turns of starter damage).
- Run in the project's real test runner or engine build where available; state plainly what was not run in-editor or on device.

## Related skills

- `rpg` for stats behind card effects, `game_ui_ux` for hand layout and targeting, `save_systems` for run and collection saves, `game_feel` for hover and play feedback, `procedural_gen` for seeded reward pools.
