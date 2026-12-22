# Verify the Frozen Result Before Reporting Completion

Adapted for Muse on 2026-12-19 from the verification protocol in `Chisiki1/muse-agent-operations-kit` commit `9e5c8a0170ba86148a923ab822b650b0f8447974` (MIT), adopted as Phase 0 and Phase 1 only. The trial records live under `~/workspace/agent-operations/`.

## Fix the pass definition before judging

- Derive every pass condition from the user's confirmed purpose and scope, and drop conditions that cannot be derived from it.
- Give every new number, threshold or waiting period its derivation from the problem structure or a measurement of the real artifact.
- Construct one concrete passing example from real current values before judging, and repair a gate that cannot pass on the real target instead of judging work by it.
- Separate deliverables from reading material and name deliverables outside the work folder with their real locations.

## Judge the frozen result, not the process

- Freeze the candidate result, then verify it as a whole against the pass definition.
- Link every claim to evidence, such as a read-back file with byte count, a live endpoint response, a test result, a commit or a measurement.
- Read a completion record back to its end and report the read-back values beside the completion claim.
- Keep unexecuted, incomparable and undecidable checks in their own class, never summed into a pass.

## Classify failures before acting

- Separate a defect in the work from a defective gate, a wrong baseline, a declaration mismatch, a measurement failure and a pre-existing failure.
- Compare against the reference or previous version under the same conditions before attributing a failure to the new result.
- Record an unattributed failure with its provisional class and evidence, keep verifying the rest, and adjudicate in a batch rather than stopping everything.
- Return a defect found during verification to the phase that owns it instead of repairing it inside the check that found it.

## Report exactly what was verified

- Lead with the result, then name the checks that passed, the checks not run and the residue that still needs the user's device or eyes.
- Give exact counts, paths, sizes, hashes and links when they matter, and never present a harness, static or simulated check as a live or on-device pass.
- Record a reusable lesson in `~/workspace/agent-operations/improvement-log.md` and a regression check in `~/workspace/agent-operations/regression-checks.md` when a failure could recur.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
