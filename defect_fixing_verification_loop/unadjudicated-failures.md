# Unadjudicated Failures: Provisional Classification and Batched Adjudication

Detail for Phase 4 of `~/workspace/custom-skills/defect_fixing_verification_loop/references/defect-fixing-verification-loop.en.md`. Open when a failure observed during the final check is not immediately attributable.

A failure may belong to the candidate; to the measurement side (harness, fixtures, oracles, expected values); to the equipment side (environment, execution platform, measurement instruments); or to the pre-existing stock (a failure the reference version exhibits identically, which the candidate did not introduce). Stopping the whole check until each failure is adjudicated wastes the check's remaining coverage and pressures adjudication into haste. The rule: an unadjudicated failure never stops the work, and is never left as a bare "failed, cause unknown" entry either. It is provisionally classified, with evidence, the work continues, and adjudication is performed in batches at milestones.

## Provisional classification, with mandatory evidence

At the moment a failure is set aside as unadjudicated, record a provisional classification (candidate defect / measurement-side / equipment-side / pre-existing) together with all three evidence elements below. A provisional classification without all three is not a classification; the failure is recorded as unclassified, its own reported state, never silently upgraded.

- **Identity collation.** Establish what, exactly, failed: the candidate's identity (its frozen form, identified so the failing artifact can be matched byte-for-byte or by an equivalent mechanical identity check against the frozen candidate), the inputs and conditions of the failing run, and the identity of the harness and fixtures that produced the result. A failure that cannot be tied to an identified artifact is evidence about the measurement arrangement before it is evidence about any candidate.
- **Comparison against the reference side.** Run, or retrieve the recorded result of, the same check against the reference version or standing baseline under the same conditions. A failure the reference side exhibits identically is provisionally pre-existing; one only the candidate exhibits is provisionally a candidate defect; one appearing on neither side on re-run points first at the measurement or equipment side. The comparison result is recorded as part of the classification, not summarized away.
- **Re-measurement under identical conditions.** Re-run the failing check under conditions identical to the failing run (same artifact, same inputs, same environment as far as it can be reproduced) and record the outcome: reproduces identically / reproduces differently / does not reproduce. Non-reproduction does not dismiss the failure; it is provisionally classified on the measurement or equipment side with the non-reproduction recorded, and remains in the record until adjudication.

## Standing of provisional items

While adjudication is outstanding, the final check proceeds over the rest of its population. A provisionally classified failure is counted in its own class at every stage ruling: not summed into the candidate's failures, not summed into its passes, and not held against the check's coverage. No closure is claimed over a provisional item without naming it: the closure record lists every provisional item still outstanding, its provisional class, and its evidence, as an explicit hold, or closure waits for the milestone adjudication that disposes it.

## Batched adjudication at milestones

Adjudication, the decision on the full evidence of which side each failure belongs to, is performed in one batch at each milestone, not item by item as failures arrive and not continuously during the check. At the milestone, every provisional item is adjudicated or explicitly carried forward with its reason. Outcomes are applied retroactively and mechanically:

- Adjudicated candidate defect: re-enters the population as a finding and re-opens the affected cells for judgment.
- Adjudicated measurement-side or equipment-side: its correction goes to the measurement arrangement, and every result that arrangement produced since the failure's first occurrence is marked for re-measurement, because the same defect of measurement may have shaped results that appeared to pass.
- Adjudicated pre-existing: recorded against the reference side, leaving the candidate's tally unchanged.

An adjudication that overturns a provisional classification records both the provisional and the final class. The overturn rate of provisional classifications is itself reported at the milestone, as a measure of the classification procedure, not hidden by the correction.
