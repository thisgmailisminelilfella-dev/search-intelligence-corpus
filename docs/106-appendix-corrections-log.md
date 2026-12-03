# 106. Appendix M: corrections and superseded claims

**Scope.** A record of claims that have changed, were superseded, or were overstated in earlier drafts of this corpus. The rule from `SKILL.md` applies: update instead of overwriting, and record dates.

## 106.1 Why a corrections log exists

Search documentation is a moving target. A corpus that silently rewrites its claims cannot be cited, because a reader cannot tell whether a statement was always true or became true last month.

A corrections log has three jobs:

1. Record what changed and when.
2. Keep the superseded claim visible with a label, so an old citation can be understood.
3. Prevent a claim from being quietly strengthened without evidence.

## 106.2 Corrections and supersessions

| Date | Earlier position | Current position | Label |
|---|---|---|---|
| 2026-12 | First Input Delay as a Core Web Vital | Replaced by Interaction to Next Paint | [OUTDATED] |
| 2026-12 | FAQ markup as a general opportunity | Limited to question-first pages | [CONFIRMED] |
| 2026-12 | llms.txt as a visibility lever | Not used by Google Search; unproven elsewhere | [DISPUTED] |
| 2026-12 | hreflang as a ranking aid | A targeting signal for the right version | [CONFIRMED] |
| 2026-12 | Structured data as a ranking factor | Not a ranking factor; enables eligibility | [CONFIRMED] |
| 2026-12 | Average position in answers | Not a meaningful concept in synthesis | [STRONG] |
| 2026-12 | The GEO study as proven uplift | Magnitude not established on replication | [DISPUTED] |
| 2026-12 | Traffic as a proxy for visibility | Traffic cannot see zero-click outcomes | [STRONG] |
| 2026-12 | A single prompt run as a measurement | Non-determinism makes one run worthless | [STRONG] |
| 2026-12 | Disavow as a recovery step | Blunt and rarely the diagnosed cause | [STRONG] |

Dates mark the revision of this corpus, not the date a platform changed. Platform dates are recorded in `docs/41`.

## 106.3 Claims deliberately not made

| Claim | Why it is absent |
|---|---|
| A ranking guarantee | No mechanism, and not documented |
| A citation guarantee | Selection is not published |
| A recovery date after an incident | Timing is not predictable from outside |
| A precise weight for any signal | Weights are not published and change |
| A definitive list of ranking factors | Any list is a snapshot of inference |
| A vendor score as measurement | Method is usually unpublished |

## 106.4 How to record a correction

1. State the earlier position as it was written, without softening it.
2. State the current position and the evidence that changed it.
3. Give the date and the owner.
4. Label the superseded claim in the chapter with a pointer to this log.

## 106.5 A worked entry

Illustrative, invented dates: an earlier draft stated that a 3,000-word page outperforms a 600-word page for answer extraction. A panel run of 60 prompts found no difference in citation rate, with an interval that included zero. The claim was revised to state that passage structure, not length, is the variable, and the earlier statement was labelled as superseded.

The example is constructed. The discipline is real: a claim that cannot survive a test is revised, not removed.

## 106.6 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Two chapters disagree | No corrections log | Search the claim across chapters |
| A quoted statement is obsolete | Superseded without a label | Label and pointer |
| A claim got stronger with no evidence | Silent rewrite | Diff the claim, not the file |
| A reader cannot tell the vintage | No date on the claim | Date every revision |
