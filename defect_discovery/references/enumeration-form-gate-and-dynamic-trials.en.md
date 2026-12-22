# Enumeration Form Gate and Mandatory Dynamic Trials

Detail for Steps 1 and 5 of *Defect Discovery: A Systematic Procedure* (`defect-discovery.en.md`). Open this when disposing of mechanically enumerated targets and when deciding whether a disposition may be closed statically.

## Form gate for disposition records (Step 1)

Each enumerated target must have its own independent disposition line; folding it into another finding or verification record is prohibited. A line counts as "disposed" only when it carries the form of evidence its question type requires.

1. **Reference** (globals(), attributes, name resolution, imports, registry lookups): an enumeration of the binding's assignment locations (down to the classification of the assigning side's scope), or the result of resolution by execution, is mandatory. An affirmation by static reconciliation alone does not count.
2. **Rejection condition** (every comparison against a constant, type condition, and required field in a verification function): the result of evaluating that condition alone at boundary inputs is mandatory. Another condition of the same function's evaluation result is no substitute.
3. **Retained set** (new or changed sets, ledgers, caches): an enumeration of the addition locations and the deletion locations is mandatory. The absence of a deletion location is itself registered as a finding; it is not made an object of "left unverified".
4. **Existence questions** (whether a binding, a deletion path, or a reachability path exists) can be settled from the code, so a hold of "no material, therefore unverified" is not accepted as a disposition. What may be left unverified for lack of material is limited to questions depending on the actual existence of a real environment or real artifacts.
5. **Coverage** (target sets of locks, registries, and verifications): building the necessary set independently — from actual dependencies, calls, and input reads, not from the list of targets under verification, a registry, or a lock table — and confirming its inclusion in the target set is mandatory. Confirming agreement between recorded values and actual objects (including hash and byte agreement) is evidence for a different question and does not count as a coverage disposition.

Premise extraction (§1.7 of the main document) runs as part of this enumeration, not as a separate optional sweep: premises are enumerated mechanically alongside the targets above, each receives its fixed-grammar questions, and each receives a disposition under this same form gate. A premise without a disposition line is an undisposed premise and is carried in the coverage count as such.

## Mandatory dynamic trials in settleable form (Step 5)

When a disposition of an enumerated Step 1 target can be settled in one of the following forms, do not close it with a static disposition alone; run a dynamic trial.

1. **Evaluability.** Derive boundaries from the target's type: for datetime, the ends of the representable range and immediately before them; for numbers, the ends of the type and non-finite values; for strings, empty and maximum length. Having disposed of a datetime expression at a numeric type's boundary is not a disposition.
2. **Environment premises of mandatory operations.** By fault injection (making fsync, link, writes, and external calls fail), observe the remaining state and whether retry is possible.
3. **Acceptance of artifacts.** Actually run artifacts produced by the old version's producing side (including accumulated, multi-generation ones) through the new version's reader. Do not substitute reading the producing side's specification.
4. **Reachability and recovery paths.** Synthesize the necessary state, run normal processing over multiple cycles, and see whether the entry conditions are really met.

A target that cannot be tried is left unverified, with the reason; do not mark it "confirmed" by a static disposition.

The same standard applies when closing affirmatively. When closing an enumerated target as no-problem on the grounds of a protective mechanism's existence — "exceptions are caught", "the design is fail-closed", "a guard exists elsewhere" — actually inject the failure the protection is claimed to absorb, and close it only after observing not that no exception emerges, but the final state: whether the value, key, or output that should be obtained is actually obtained. When closing a reference (a read of a name, attribute, or key) as no-problem, include in the disposition an enumeration of the binding's assignment locations or confirmation of resolution by execution; confirming the referent's shape, or harmlessness on failure, is not a disposition.

Place the oracle in mechanical signals (conservation relations over quantities the system must preserve, consistency checks, agreement between independent attestations), and record "findings estimated by reading" and "findings demonstrated by running" distinctly. For targets where dynamic verification cannot be performed, state that fact and the reason explicitly as not-performed. Report the effect of dynamic verification not by coverage rate, execution count, or crash count, but by "the number and content of unique defects confirmed with reproduction procedures". When coverage figures are also given, annotate them as "reference values for the reached range; not evidence of defect discovery".
