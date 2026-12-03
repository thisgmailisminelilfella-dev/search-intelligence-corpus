# 93. Decision rights and governance mechanics

**Scope.** `docs/64` covers claims, privacy and disclosure. This chapter is the machinery: which decisions recur, who makes each one, what review a change needs, who may break the rules in an emergency, and how the decision is recorded so it can be reviewed.

## 93.1 The decisions that recur

| Decision | Frequency | Consequence of a wrong call |
|---|---|---|
| URL and template rules | Rare | Thousands of pages affected |
| Robots and index policy | Rare | Whole sections invisible |
| Migration | Rare, high risk | Months of recovery |
| New section or market | Occasional | Duplication and thin pages |
| Vendor or tool | Occasional | Measurement invalidated |
| Publishing standard | Occasional | Quality drift |
| Budget and headcount | Annual | Programme stops |

Only seven decisions. Writing them down prevents the most common governance failure, which is that nobody knows who decided the canonical rule.

## 93.2 The decision table

| Decision | Accountable | Consulted | Informed |
|---|---|---|---|
| Template and canonical rules | Search lead | Engineering, content | Marketing |
| Robots and index policy | Search lead | Engineering, legal | Executives |
| Migration | Engineering lead | Search lead, content | Executives |
| New market | Business owner | Search lead, legal | Support |
| Vendor or tool | Search lead | Finance, engineering | Executives |
| Publishing standard | Content lead | Search lead, subject experts | Marketing |
| Budget | Executive owner | Search lead | Team |

One accountable person per row. A row with two accountable people has none.

## 93.3 Why RACI charts fail

A chart with every team consulted on every decision produces a queue. Three fixes:

- Consulted means one named person, not a department.
- Consultation has a deadline; no response within it means no objection.
- The accountable person decides and records the decision, including dissent.

## 93.4 Review thresholds

| Change | Review required |
|---|---|
| Content rewrite on one page | Editor |
| New page in an existing cluster | Editor |
| Template change affecting under 1,000 URLs | Search lead |
| Template change affecting over 1,000 URLs | Search lead plus engineering lead |
| Robots change | Search lead plus legal where relevant |
| Migration | All accountable owners plus a rollback plan |
| New market | Business owner plus legal |

The thresholds are arbitrary but written. An unwritten threshold means every change is negotiated again.

## 93.5 Emergencies

Someone must be able to stop a release or revert a change without a meeting.

- Name two people who may do it, and a third as backup.
- Define what counts: a 5xx burst, a robots change, a template that removes content, a redirect loop.
- Require a notification within one hour and a record within one day.
- Review the emergency use at the next ritual; repeated use indicates a process fault, not diligence.

## 93.6 Decision records

One page per decision:

1. Date and decision in one sentence.
2. Context: the problem and the evidence.
3. Options considered, with the reason each was rejected.
4. The expected effect and how it will be measured.
5. The review date.
6. Dissent, recorded without attribution if that is the culture.

A decision record without a review date is a note, not a decision.

## 93.7 The weekly meeting that works

Twenty minutes, artefacts only, no status updates:

- The access diff from the last week.
- Coverage movement per section.
- The release list with any search-relevant changes.
- One diagnosis and one proposed test.
- Decisions needed, with owner and date.

A meeting that reviews dashboards produces no decisions. A meeting that reviews artefacts produces one or two.

## 93.8 Evidence retention

| Artefact | Retention | Why |
|---|---|---|
| Crawl exports | 12 months | Diagnose later changes |
| Panel captures | 24 months | Compare seasons |
| Decision records | Indefinite | Institutional memory |
| Logs | 90 days raw, 13 months aggregates | Investigation window |
| Search result captures | 12 months | Explain surface shifts |

## 93.9 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Same debate every quarter | No decision record | Decision log |
| Release breaks robots repeatedly | No review threshold | Change review |
| Nobody can revert an emergency | No named authority | Emergency list |
| Meeting produces no decisions | Agenda is status | Artefact agenda |
| Vendor bought, then abandoned | No accountable owner | Decision table |
