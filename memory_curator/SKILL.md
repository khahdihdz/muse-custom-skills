# Curate Long-Term Memory by Retrieval Scene

Adapted for Muse on 2026-12-19 from `Rick-newbit/memory-curator` commit `067267236d187e28af2c4a29425a14fa2b967624` (MIT). Installing this skill does not authorize reorganizing or deleting existing memory. The expiry rules live in [references/失效判断逻辑.md](references/失效判断逻辑.md).

## Respect the existing Muse memory layout

- Treat `~/MEMORY.md`, the daily notes under `~/memory/` and the topic files under `~/memory/topics/` as the current system until the user approves a migration.
- Modify only `~/MEMORY.md` and `~/memory/scenes/` in a curation pass, and leave system-managed areas such as people, groups and products to their own files.
- Keep daily notes in place as the raw record for checking dates and wording, and never rename or move them during curation.
- Inventory the current files and present the proposed structure, counts and deletions for the user's confirmation before any restructure.

## Classify by the next retrieval scene

- Ask when the entry will be needed again, and file it under the one category that answers that question in a single sentence.
- Use the default categories only when they fit, covering the user, standing rules, learned methods, time-bound information, open matters, decisions, saved references and approved domain categories.
- Keep a method the agent learned separate from a rule the user set, and keep an external time-bound lead separate from the user's own open matter.
- Split an entry that spans two categories into two entries, each with one tag.
- Leave an entry unclassified rather than inventing a category, and propose a new category only after repeated unclassified entries justify it and the user approves.

## Write entries that can be found and trusted

- Write one topic per entry with a timestamp, one category tag and the fact itself, newest first.
- Mark an unknown date as unknown instead of inventing a date or time.
- Record that a secret exists and where it is stored, never its value.
- Keep one current version of each fact, and update every reference when a fact is corrected or superseded.

## Retire memory only on evidence

- Apply [references/失效判断逻辑.md](references/失效判断逻辑.md) before marking anything expired, completed, stopped or superseded.
- Mark an expired entry in place with its status and marking date, observe it for 7 days, then move it to the trash file for at least 7 more days.
- Show the user a deletion list with each entry, marking date, age and reason, and delete only the entries the user confirms.
- Keep unconfirmed entries in place and report them again at the next curation pass.

## Verify and report the pass

- Reconcile entry counts before and after, explaining every increase from split entries.
- Spot-check key facts at their new location and confirm no stale duplicate remains current.
- Update routing, tag vocabulary, category files and references together so no pointer is left dangling.
- Report what was added, corrected, marked, moved to trash and proposed for deletion, with the pending-verification list kept separate.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
