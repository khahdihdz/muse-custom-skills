# Discover Defects From an Enumerated Population

Adapted for Muse on 2026-12-19 from `Chisiki1/muse-agent-operations-kit` commit `9e5c8a0170ba86148a923ab822b650b0f8447974` (MIT). The full procedure is preserved in [references/defect-discovery.en.md](references/defect-discovery.en.md). Scale the procedure to the size and risk of the task instead of applying every step to a one-line fix.

## Enumerate the population from structure

- Generate the items to judge from the target's own structure and rules, never from the triggering incident alone.
- Cover states and exits, wait dependencies, deployed files against their canonical source, diagnostic points and cross-component identifiers when they apply.
- Record the frames generated, cell totals, cells judged and cells not judged, and withhold a pass over an ungenerated frame.
- Add behavioral defects defined by observable quantities, such as latency, queue depth or a stalled progress indicator, as their own population class.

## Admit only evidence-linked findings

- Link every finding to a failing reproduction, a real code location with a quoted span, a production log timestamp or a measurement.
- Keep unconfirmed items in a separate pool, excluded from body counts, and report both count classes every time.
- Establish the mechanism and the fix direction before registering a defect, and leave the mechanism unnamed when evidence shows only the symptom.
- Check for an existing fix before promoting an item, and record the promotion decision.

## Attack the population, not only the items

- Ask which frame is missing from the generation rules, which dimension was generated too narrowly and which dependency edge class the extraction cannot see.
- Try to construct one item outside the generated population before closing, and repair the generation rule when one is found.
- State the coverage honestly, naming the methods used, the methods not used and the unverified range.

## Hand off without designing the fix

- Deliver the enumerated population, the unconfirmed pool, candidate-gate records, the coverage statement and the diagnosticity inventory as one package.
- Leave fix design, pass definitions and verdicts to the later phases in the defect fixing and verification loop skill.
- Return an incomplete package to discovery instead of repairing it downstream.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
