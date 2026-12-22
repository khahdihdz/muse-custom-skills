# Procedural Generation

Adapted for Muse on 2026-12-20 from procedural-gen in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Generate maps, terrain and drops from rules plus a seed. Determinism is the core
property: one seed must reproduce one world so bugs replay, daily challenges are
fair, and players can share seeds.

## When to use

- Dungeon, cave, terrain, biome or loot generators in any engine.
- Output that must reproduce exactly from a seed, including in saves.
- Validating generated content: reachable rooms, safe spawn, exit path, and no
  key placed behind its own lock.
- Not for roguelike run structure/meta-progression, card pools, painting tiles,
  pathfinding over the result (`game_ai`), or hand-paced levels (`level_design`).

## Workflow

1. Own the randomness: create one seeded RNG instance and pass it to every
   choice. Never draw from a global generator other systems also use, or call
   order silently changes the world.
2. Derive child seeds per system (layout, loot, decoration) and per chunk, so
   adding one decoration roll does not reshuffle every room.
3. Match technique to content: noise for continuous terrain, BSP or room
   placement plus a spanning tree for rooms/corridors, random walk or cellular
   automata for caves, wave function collapse for tile adjacency rules, weighted
   tables for rarities. Cap every placement loop and accept fewer placements.
4. Generate into plain data (int grid, room list) separate from rendering, so it
   is testable without launching the engine.
5. Validate every result before use: flood-fill connectivity from spawn, spawn
   safety, exit reachable, key order. Reject and regenerate from a derived seed,
   or repair; re-check after smoothing passes, which can split regions.
6. Tune parameters with the seed fixed so each change is visible, then sweep
   many seeds to see distribution and failure rate.
7. If seeds must survive engine/library updates or be shared cross-platform,
   ship a small PRNG whose sequence you own (for example SplitMix64 with
   unbiased bounded draws) and pin its first outputs in a test; otherwise save
   the generated result, not only the seed.

## Gotchas

- Iterating a set/dict of strings can change order between processes (hash
  randomization); sort before choosing.
- Library RNG sequences are not guaranteed stable across versions (Python only
  guarantees `random()`; `System.Random` and Godot's PCG32 may change).
- Correlated noise fields (same seed/offset for elevation and moisture) make
  biomes band together; reseed or offset each field, normalize octave sums by
  total amplitude, and scale noise by a non-integer frequency — raw Perlin at
  integer coordinates is constant.
- Pure weighted rolls produce streaks; use a bag or pity timer when a rate must
  be guaranteed. WFC contradictions everywhere usually mean asymmetric
  adjacency rules: if B may sit east of A, A must be allowed west of B.

## Verification

- Sweep at least 200 seeds: zero validation failures, and distinct-map count
  close to seed count (far fewer means the seed is not reaching the generator).
- Repeat the sweep in a fresh process and compare digests per seed; this catches
  per-process state a same-process rerun cannot.
- Play a few named seeds in the real build, including one never used while
  tuning; save the seed of any broken or repetitive map for replay.

## Related skills

- `level_design` for authored pacing and key-order checks, `save_systems` for
  storing seed plus generator version, genre skills for what to generate.
