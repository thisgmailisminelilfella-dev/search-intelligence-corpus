# 112. Appendix Q: writing a one-page diagnosis

**Scope.** The diagnosis is the core professional artefact. This chapter is its format, its failure modes and a worked example.

## 112.1 What a diagnosis is not

- It is not an audit. An audit lists findings; a diagnosis names the failing stage.
- It is not a plan. A plan lists work; a diagnosis justifies the work.
- It is not a report. A report summarises a period; a diagnosis explains a change.

A page that lists forty findings without naming a stage is an audit. Useful, but it does not tell anyone what to do first.

## 112.2 The format

```markdown
# Diagnosis: [symptom in one line]
Observed: [what changed, when, measured how]
Stage: access | indexing | ranking | surface | answer
Evidence: [the specific check and its result, dated]
Alternative considered: [the other plausible stage and why it is less likely]
Next check: [the one check that would change this diagnosis]
Smallest change: [the single change that tests the diagnosis]
Measurement: [instrument, comparison, decision rule]
```

The alternative line is what separates a diagnosis from a guess. A diagnosis that cannot name the competing explanation has not looked.

## 112.3 Choosing the stage

| Observation | Points to |
|---|---|
| Nothing indexed, nothing crawled | Access |
| Crawled, not indexed | Indexing or quality |
| Indexed, not ranking | Ranking or relevance |
| Ranking stable, impressions falling | Indexing of adjacent pages |
| Impressions stable, clicks falling | Surface |
| Ranking and impressions stable, answers wrong | Answer or entity |

Work down the table from the top. The first row that matches is the stage to test, and the rows below it are confounds to check if the test fails.

## 112.4 A worked diagnosis

Illustrative, invented:

- Observed: clicks from the guides section down 55 percent over six weeks; impressions down 60 percent in the same section; other sections flat.
- Stage: indexing.
- Evidence: a crawl of 200 URLs from the section returned 200 responses but the indexed count for the section fell from 1,900 to 300 in the same period; the server logs showed no crawl requests to the section for 22 days.
- Alternative considered: a ranking loss would leave impressions roughly flat and would not stop crawl requests.
- Next check: fetch one guide URL and confirm it returns 200 with content and a self-canonical.
- Smallest change: remove the accidental `noindex` added by a template release and confirm with a fetch.
- Measurement: indexed count for the section after 21 days, against a control section untouched by the release.

## 112.5 Common errors

| Error | Consequence | Fix |
|---|---|---|
| Naming a cause before a stage | Work on the wrong layer | Stage first, cause second |
| No alternative considered | Confident and wrong | Write the competing explanation |
| No next check | Diagnosis cannot be falsified | Name one check |
| No measurement | No way to know if it worked | Instrument and comparison |
| Several stages at once | Nothing attributable | One stage per diagnosis |

## 112.6 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Diagnosis lists findings only | Audit mistaken for diagnosis | Name the stage |
| Diagnosis is contested | No alternative considered | Add the competing stage |
| Diagnosis leads to a large plan | Smallest change not stated | State one change |
| Diagnosis cannot be evaluated | No measurement | Instrument and rule |
| Diagnosis repeated next quarter | Wrong stage tested | Re-read the observations |
