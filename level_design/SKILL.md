# Level Design

Adapted for Muse on 2026-12-20 from level-design in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Treat a level as an ordered set of experiences in space: size it from the real
character, block it out plainly, prove every required route works, watch pacing,
playtest, and only then add final art.

## When to use

- Planning a map's critical path, optional detours, keys/ability gates, encounters,
  and where a mechanic is first taught versus later tested.
- Building a greybox/blockout and checking jumps, ledges, doors and one-way drops.
- Diagnosing a level where players get lost, stall, or can soft-lock themselves.
- Not for procedural layout algorithms (`procedural_gen`), painting tile grids
  (engine tilemap skills), jump/movement tuning (`platformer`), enemy behaviour
  (`game_ai`), or camera framing (`camera_systems`).

## Workflow

1. Read movement constants from the actual player controller, then measure the
   real jump/run in-engine (apex, horizontal reach, airtime) on flat ground.
   Formulas such as `h = v^2 / 2g` ignore fixed-step integration, fall gravity,
   air acceleration, collider size and landing height, so they only sanity-check.
2. Block out the whole level at true scale with untextured primitives or a grey
   tileset, collision on. Keep prototype geometry (for example Godot CSG) out of
   the shipped build; bake or replace it before release.
3. Write two small data artifacts beside the level: a room graph (rooms, exits,
   what each exit needs, what each room grants) and a beat list (room, type,
   intended intensity 0..1).
4. Lay the critical path first, then the route most players will take, then
   optional branches that rejoin it. Size required gaps around 0.7 of measured
   reach; reserve roughly 0.95 for optional challenges.
5. Pace intensity as a sawtooth: teach cheaply, raise pressure, give a rest and
   reward before each spike, and a rest/save before the climax. Drive spawn
   density and music intensity from the same beat table.
6. Gate deliberately with keys, abilities and one-way drops. Guide with light,
   sightlines and landmarks before resorting to walls; telegraph irreversible
   moves so a drop never surprises or strands the player.
7. Run the checks below, play the route cold, fix the blockout, then dress the
   level and re-run every check after any geometry change.

## Gotchas

- Final art on an unproven layout is the most expensive thing to throw away.
- A connectivity flood-fill passes even when the key sits behind its own door;
  reachability must track held keys/abilities as state, in acquisition order.
- Model exits exactly as usable: both directions for a normal door, one for a
  drop. Wrong directionality makes the check lie in either direction.
- Consumable keys and doors that stay open need counts/persistent state in the
  graph, not simple boolean flags.
- Flat pacing numbs players; wall-to-wall combat and wall-to-wall calm both fail.
- Testing a hazard before teaching it safely reads as unfair, not hard.

## Verification

- Search (room, held keys) states from start to goal; also from every one-way
  drop's landing back to a save point or exit. Any failure is a soft-lock.
- Re-measure jump metrics after every movement change and list required gaps
  against measured reach.
- Check the beat list: no long run of high-intensity beats, a rest before the
  climax, and a teach beat first — or record why an exception is deliberate.
- Play the delivered build without debug aids, take a wrong turn and recover;
  note the first confusing fork and repeated failures, ideally from an
  uncoached player or a recording.

## Related skills

- `platformer` for the jump tuning that produces the metrics; `procedural_gen`
  for generated variety under authored pacing; `game_ai` and `camera_systems`
  for what navigates and what is visible inside the space.
