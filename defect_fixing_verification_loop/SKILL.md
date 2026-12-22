# Fix Defects and Verify the Frozen Candidate

Adapted for Muse on 2026-12-19 from `Chisiki1/muse-agent-operations-kit` commit `9e5c8a0170ba86148a923ab822b650b0f8447974` (MIT). The full procedure is preserved in [references/defect-fixing-verification-loop.en.md](references/defect-fixing-verification-loop.en.md). Scale it to the task, and keep the phase separation even when the work is small.

## Prepare before changing anything

- Freeze the evidence-linked population from defect discovery, with counts reconciled in both classes and stable item numbers.
- Fix the material specification with each proposal, naming the inputs, states and observable quantities verification will need.
- Check contract dependencies between components for evidence cycles before changing a gate or coverage judgment.
- Address every accumulated counterexample in writing at the design stage, and add each reproducible defect to the permanent regression set.
- Derive the pass definition from the main purpose, with every new number carrying its derivation.

## Fix only the changes

- Make the smallest change that satisfies the declared property end to end, scoped by the root cause's sibling forms rather than one reported instance.
- Admit a new mechanism only when the defect cannot close without one, and record why existing paths are insufficient.
- Build acceptance probes before the fix and confirm they fail on the unfixed form, while treating probes run during fixing as construction material rather than verdicts.
- Apply a declared discipline symmetrically to every face it covers, counting faces mechanically.
- Route a defect discovered during fixing back through discovery and preparation instead of appending it mid-flight.

## Verify the frozen candidate as a whole

- Freeze all in-scope fixes before verification begins, then judge the candidate against a population derived from the target structure.
- Run differential equivalence against the reference version where it can serve as the oracle, classifying every difference as intended or unintended.
- Attack the population generation itself with an independent pass, and try to construct one item outside the census before closing.
- Classify unadjudicated failures provisionally with identity, reference comparison and re-measurement evidence, then adjudicate them in batches at milestones.
- Report convergence in stages with denominators, separating new dimensions, new forms within a family and closures.

## Close honestly

- Name every provisional item, unjudged cell and open hold in the closure record.
- Read completion records back to the end and report byte counts and tail content beside the claim.
- Record reusable lessons and regression checks under `~/workspace/agent-operations/` so the next round starts from evidence.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
