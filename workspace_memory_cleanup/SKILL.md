# Diagnose Memory Full Reports and Clean Up the Workspace

## Separate the kind of memory first

- Measure disk and RAM separately before proposing any fix when the user reports memory is full, since the report may mean disk space, RAM, a token quota or the phone.

- Report disk as free and total space with the percentage used and the time measured, and report RAM as available memory, swap in use and memory pressure at the same moment.

- Ask which surface showed the warning only when the measurements do not already identify the tight one, and keep the choices to the surfaces the user actually has.

- State plainly that deleting files frees disk space and does not free RAM, and that RAM held outside the visible processes on a shared host cannot be released from inside the machine.

- Judge RAM by available memory, swap use and pressure over a short window rather than by free memory alone, since free memory stays low on a healthy Linux system and available memory can swing within seconds.

## Inventory before deleting anything

- List the largest directories with measured sizes and group them by project, separating current deliverables, work directories for builds still awaiting a device test, superseded versions, regenerable caches and old downloads.

- Present cleanup as named tiers the user can choose between, with the exact items in each tier, what stays untouched and what ability is lost, such as rolling back to an older build or fixing a build without rebuilding it from the original.

- Keep the newest deliverable of each project and the work directory of any build still awaiting the user's verdict out of every deletion tier unless the user explicitly includes them.

- Treat goal document folders and other app managed data as keep by default, since deleting files under them can break how the app displays the goal.

## Estimate reclaimable space honestly

- Distinguish nominal size from reclaimable space before the user chooses a tier, because near identical large builds can share stored blocks, so deleting old copies may free far less than their summed size.

- Check for shared storage before quoting a tier total when the candidates are near identical large files, using filesystem level evidence available on the machine, and quote a range or a qualified estimate when the reclaimable amount cannot be measured directly.

- Label every tier total as nominal or expected actual, warn before deletion when the actual gain is likely to fall well short of the nominal sum, and never present a summed directory size as the space the user will get back without that qualification.

## Delete exactly the chosen tier and verify

- Delete only the items in the tier the user named, and recheck the kept items by name and size immediately after deletion.

- Measure free disk space again after deletion and report the actual change beside the nominal size deleted, explaining any large gap with the shared block evidence rather than leaving the user to notice it.

- Report the remaining tiers as still available without pressing the user to continue, and stop when the free space is comfortable.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a one time scheduled recheck when RAM is tight but recovering, with the earlier measurements carried into the check so the result reads as a comparison rather than a fresh snapshot.

- Reuse the last inventory when the user asks for the next tier in the same session, updating only the sizes that changed after the previous deletion.
