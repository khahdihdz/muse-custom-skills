# RPG Progression, Combat Numbers and Loot

Adapted for Muse on 2026-12-20 from rpg in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Design character growth by target outcomes — minutes per level, hits to kill — then derive formulas and tables from those targets and check the tables before anyone plays. Bind data shapes to the project's existing content format and names; never invent stats, items or balance data the project does not have.

## When to use

- Stats, levels and XP curves, damage formulas, equipment slots, rarity and affixes, quest tracking, JRPG or loot-driven action RPG numbers.
- Symptoms: stats wrong after unequipping or a buff ending, defense stacking making enemies immune, late-game damage exploding, players out-levelling content, loot that only ever rolls tiny percentages.
- Not for gathering, crafting, carry weight or spoilage (survival-crafting, not installed; fetch on demand), conversation trees (`dialogue_systems`), save format and migration (`save_systems`), or permadeath run structure.

## Workflow

1. Read what exists first: stat names, item data, enemy tables, content format (resources, ScriptableObjects, JSON). Keep the project's names and pinned engine version.
2. Confirm pacing targets with the user and surface them plainly: level cap, total hours to cap, minutes per level at several points. Starting point: about 3-5 minutes per level early, rising to 30-60 minutes near the cap.
3. Derive the XP table from minutes: xp to next level equals expected XP per minute at that level times minutes for that level, with XP per minute taken from the enemies and quests actually available there. A simple polynomial may fill the first draft, but tune against minutes, and size quest XP so the critical path keeps the player near content level.
4. Pick one damage family and set hit targets at equal level: normal enemy dies in 2-4 player hits, player survives 5-8 normal hits, boss takes 25-60 hits. Prefer the ratio form damage * K / (K + defense), where K is the defense that halves damage, so defense never grants immunity; subtractive max(1, attack - defense) is crisp at small numbers but zeroes out when stacked.
5. Cap percentage resists (for example 75%), keep damage variance near plus/minus 10%, crit near 5% base chance at 1.5-2x, type multipliers 0.5/1/2 stacking multiplicatively. Round once, at the end, and format UI from that same rounded value.
6. Build stats as stored base values plus a modifier stack: flat modifiers add, percentage modifiers of one kind sum together, only deliberately separate layers multiply. Every modifier carries its source instance id; unequipping removes exactly that source, never by matching value.
7. Decide one max-HP rule and apply it everywhere: current HP keeps its absolute value (clamped) or keeps its ratio when max HP changes, so swapping gear is never a free heal.
8. Tie item level to the level of its source; starting rarity weights common 60, uncommon 25, rare 10, epic 4, legendary 1, with a pity counter if a rare drop gates progress. Fewer, larger affixes per tier read better than many tiny ones. Show caps, costs and odds in Vietnamese UI without cutting or covering text.

## Gotchas

- Stats wrong after a buff ends: the buff edited base stats, or modifiers were removed by value instead of source id.
- Re-equipping heals to full: current HP reset to the new maximum instead of following the chosen rule.
- Enemies become immune: subtractive formula or uncapped percentage resists.
- Numbers explode late: exponential growth plus multiplicative stacking; sum within a layer and inspect the per-level table.
- Growth feels pointless: enemies scaled fully to player level. Scale inside regional bands or scale only part of their stats.
- Quest breaks on reload: only a completed flag was saved; persist quest state and objective counters via `save_systems`.
- Displayed numbers disagree with combat: UI rounds separately from the formula.

## Verification

- Run a balance table, one row per level: player HP, damage, hits to kill a same-level enemy, hits survived, minutes to next level. Fail rows outside the confirmed targets and report outliers, not just averages.
- Test that equipping then unequipping every item returns derived stats exactly to their previous values.
- Verify in the real engine build or test runner where available; state plainly what was only checked in a script and what still needs in-editor or device play.

## Related skills

- `save_systems` for character, inventory and quest persistence, `dialogue_systems` for quest-gated conversation, `game_ui_ux` for inventory and character screens, `procedural_gen` for loot tables, `card_game` when combat is card-driven.
