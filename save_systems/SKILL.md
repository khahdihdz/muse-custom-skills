# Save Systems

Adapted for Muse on 2026-12-20 from save-systems in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

A save is a snapshot that must survive crashes, restarts and patches. The hard
parts are choosing what to store, writing so a crash mid-save destroys nothing,
and reading saves written by older builds.

## When to use

- Persisting progress: stats, inventory, flags, settings, positions, seeds.
- Save slots, quicksave, autosave, backups, crash-safe writes.
- Old saves breaking after a code, content or localization update.
- Not for cloud/DataStore persistence, the data-asset model itself, input
  rebinding shape, or genre save screens (`visual_novel`, RPG skills).

## Workflow

1. Find what exists: current save code, format, location and any saves players
   already hold. If shipped saves exist, every schema change needs a migration.
2. Save plain data, not live objects: ids, numbers, flags and the RNG seed.
   Rebuild nodes/objects from that data on load; live references and node paths
   do not survive refactors or renames.
3. Stamp an integer `version` in every save from the first release; a missing
   field means the first shipped schema.
4. Start with JSON for readability and easy migration; move to binary only for
   measured size or speed needs. Use a locale-invariant serializer.
5. Write atomically: write a temp file, check every error, keep the previous
   save as `.bak`, then rename into place. Never write in place over the only
   copy. Tell the player when a save fails.
6. Load defensively: parse, read version, refuse newer saves with a clear
   message, migrate older ones one step at a time with pure functions kept
   forever, validate required keys/ranges, then apply. Fall back to `.bak`.
7. Autosave only at safe boundaries (checkpoint, level change), throttled, into
   its own slot so it never clobbers a manual save or captures mid-combat state.
8. Save into the engine's per-user folder, not beside the executable, which may
   be read-only and is replaced by updates.

## Gotchas

- No version field turns the first patch into guesswork for every existing save.
- JSON numbers may load as floats (Godot turns `3` into `3.0`): convert version
  and counts explicitly, store 64-bit ids/seeds as strings, and compare fields
  rather than whole structures in tests.
- Loading engine objects from a save file runs code from data players can swap
  or share; keep saves plain data and never trust a local save as authority for
  multiplayer or economy state.
- Flush/close is not fsync: a power cut right after saving can still lose the
  newest file, which is why the `.bak` fallback matters.
- Hand-built text formats can emit comma decimals under some locales.

## Verification

- Round-trip test: save, save again, load and compare fields; truncate the
  primary file and confirm the `.bak` loads instead.
- Keep one real save per shipped version as a fixture and run each through the
  full migration chain after every schema change; a newer-version save must be
  refused, not half-loaded.
- Exercise old-save compatibility end to end in the real build: load an old
  save, save again, load that, and save once more, confirming progress, flags
  and position survive each step. Quit fully and relaunch between steps.

## Related skills

- `procedural_gen` for saving seed plus generator version, `dialogue_systems`
  and `visual_novel` for narrative state and seen-text data.
