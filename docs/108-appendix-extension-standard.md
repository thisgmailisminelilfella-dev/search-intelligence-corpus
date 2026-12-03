# 108. Appendix O: the extension standard

**Scope.** Rules for adding to this corpus without degrading it. Every chapter added after this one should meet these conditions, so the corpus stays a coherent instrument rather than a collection of posts.

## 108.1 The test for a new chapter

A chapter earns its place if it does at least one of these:

1. It explains a mechanism that no existing chapter explains.
2. It converts an existing claim into an operation another person can run.
3. It names a failure mode that the diagnostic tables miss.
4. It records a test result, positive or negative, with a method.

A chapter that restates another chapter in different words does not earn its place. A chapter that adds length without adding a decision is a liability.

## 108.2 Shape

| Element | Requirement |
|---|---|
| Scope line | One sentence stating what the chapter is for |
| Numbered sections | Each section answers one question |
| Tables | For comparisons, criteria and diagnostics |
| Evidence labels | Every claim that is not documented |
| Cross-references | Links to the chapters that supply the reasoning |
| Diagnostic table | One per chapter, symptom first |

Aim for a density where a reader can stop after any section and still have a usable answer.

## 108.3 Evidence labels

- `[CONFIRMED]` for documented, verifiable statements, with the source named.
- `[STRONG]` for conclusions well supported by documented mechanisms and repeated observation.
- `[EXPERIMENTAL]` for results from a design that is described but not reproduced elsewhere.
- `[HYPOTHESIS]` for reasoned inference without a test.
- `[DISPUTED]` where credible sources disagree.
- `[OUTDATED]` for superseded positions, kept visible with a date.

A claim without a label is treated as an assertion, and the reader is right to discount it.

## 108.4 What must not be added

| Prohibited | Why |
|---|---|
| Invented case studies | Fabricated evidence damages the whole corpus |
| Invented citations or papers | Worse than no evidence |
| Ranking or citation guarantees | No mechanism exists |
| Precise signal weights | Unpublished and unstable |
| Vendor scores as measurement | Method is usually undisclosed |
| Restatements of existing chapters | Dilutes the map |

## 108.5 How to add a chapter

1. Check `docs/INDEX.md` for an existing chapter on the mechanism.
2. If it exists, extend that chapter rather than adding a new one, and record the change in `docs/106`.
3. Write the scope line, then the sections, then the diagnostic table.
4. Label every non-obvious claim.
5. Add the row to `docs/INDEX.md` and, if it is a frequently used entry, to the map in `SKILL.md`.
6. Commit in a small batch, one chapter or a few related files at a time, so a failed write does not lose a large piece of work.

## 108.6 How to revise an existing chapter

- Keep the earlier position visible when a claim changes materially.
- Add the date of the revision to the corrections log.
- Preserve section numbering; readers and other chapters refer to it.
- Never silently strengthen a claim. A stronger claim needs new evidence, not a new adjective.

## 108.7 Structural limits

| Problem | Threshold | Action when exceeded |
|---|---|---|
| Chapter count | Around 40,000 words per part | Split into parts with a new index group |
| Chapter length | Around 8 KB | Split by mechanism, not by page break |
| Diagnostic tables | One per chapter | Keep them distinct in scope |
| Cross-references | Hundreds across the corpus | Rely on the index for discovery |
| Single write size | Around 7 KB per commit | Commit chapter by chapter |

The last row is practical rather than editorial: a write that is too large fails, and a failed write loses the work.

## 108.8 Review questions for a new chapter

1. What decision does this chapter change?
2. What mechanism does it explain that is not explained elsewhere?
3. Which claims are undocumented, and are they labelled?
4. Can another person run the procedure without asking the author?
5. Does the diagnostic table start from symptoms rather than causes?
6. Does it avoid promising outcomes it cannot deliver?

A chapter that answers all six is ready. A chapter that answers none is a draft.
