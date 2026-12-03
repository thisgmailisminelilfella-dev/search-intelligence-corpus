# 55. Zero-click measurement and incrementality

**Scope.** When answers appear in results, clicks disappear. This chapter covers how to measure presence without clicks, and how to decide whether a visibility programme is worth its cost.

## 55.1 The measurement problem

Classical analytics counts sessions. Zero-click visibility produces no sessions. Therefore:

- a successful answer strategy can look like a traffic decline in analytics;
- a failing answer strategy can look neutral if other channels grow;
- aggregate traffic hides the substitution.

Fix: measure presence, demand and business outcomes separately, and never infer presence from traffic alone.

A useful rule: any report whose only evidence is sessions should not be used to judge answer visibility. It cannot see the outcome it claims to measure.

## 55.2 Three layers of measurement

| Layer | Metric | Source |
|---|---|---|
| Presence | Share of target queries where you appear in answers or citations | Manual sampling, vendor tooling, SERP observation |
| Demand | Branded and category search volume | Search Console, keyword tools as estimates |
| Outcome | Qualified sessions, leads, revenue | Analytics, CRM, finance |

Each layer answers a different question. Reporting one as if it were another is the common error.

The layers also fail differently. Presence is noisy and non-deterministic. Demand is seasonal and affected by channels outside search. Outcome is the slowest to move and the most attributable to other causes.

## 55.3 Incrementality without a control group

True incrementality requires a control. Practical approximations, in descending order of strength:

1. **Holdout markets.** Pause work in one market and compare against matched markets. The strongest available design at reasonable cost. [STRONG]
2. **Holdout query sets.** Track queries you deliberately do not target and compare their performance over time.
3. **Interrupted time series.** Compare the trajectory before and after a change, with seasonality adjusted against the previous year.
4. **Synthetic control from similar sites.** Weak but better than nothing; state the assumption explicitly.

Without any of these, attribute loosely and label the result as association, not causation. [CONFIRMED as a statistical caution]

| Design | Cost | Weakness | When to use |
|---|---|---|---|
| Matched holdout markets | High | Needs enough markets | Budget above a material threshold |
| Holdout query set | Low | Only covers tracked queries | Always, as a baseline |
| Interrupted time series | Low | Confounded by seasonality | Single, dated changes |
| Synthetic control | Medium | Assumption of comparability | Few markets available |
| None | Zero | Cannot support a causal claim | Only for diagnosis, never for claims |

## 55.4 Zero-click does not mean zero value

Ways an answer can create value without a click:

- branded search lift after repeated exposure;
- direct visits or app sessions;
- calls and bookings from local answers;
- reduced support load when the answer is correct;
- trust and preference that show up in later choice.

Measure these with brand tracking and conversion-path analysis, not with session counts.

Illustrative arithmetic, with invented numbers: if a page received 10,000 monthly sessions at 2 percent conversion, and half of those sessions become zero-click answers while conversion rates hold for the rest, sessions fall to 5,000 and conversions fall from 200 to 100. If branded search simultaneously rises and direct conversions rise by more than 100, the programme is net positive. The numbers are placeholders; the structure is the point.

## 55.5 A practical zero-click dashboard

Track monthly, same queries, same region:

1. Share of tracked queries with a direct answer you own.
2. Share with a citation you own.
3. Share where a competitor owns the answer.
4. Branded search volume and branded click-through rate.
5. Qualified sessions and conversion rate from organic.
6. Revenue and pipeline attributable to organic, with the attribution method stated.

Add two columns that most dashboards omit: the number of questions in the panel, and the date the panel last changed. Without them, a series is not comparable over time.

## 55.6 When to stop investing

Stop or reduce when three conditions persist for two quarters:

- presence share is flat despite content investment;
- no lift in branded search or qualified conversion;
- the opportunity cost of the content exceeds the measured outcome.

This is a business decision, not a technical one; record it, with the date and the evidence. [STRONG]

## 55.7 Common reasoning errors

| Claim | Why it is unsound | Correction |
|---|---|---|
| Traffic fell, so the programme failed | Traffic is not presence | Report presence and branded demand |
| Presence rose, so revenue will follow | Presence is not demand | Track qualified outcomes |
| We lost 30 percent of clicks to AI answers | Attribution assumes every click would have happened | Compare matched periods and control queries |
| Competitors are cited more, so we rank worse | Citation and ranking are different mechanisms | Diagnose retrieval separately |

## 55.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Traffic down, presence up | Zero-click substitution, not failure | Presence share and branded search |
| Traffic up, presence flat | Other channels or seasonality | Channel mix and control markets |
| Spend with no measurable effect | No holdout, no presence tracking | Design a control before more spend |
| Reported citations unverifiable | Sampling error or vendor overreach | Reproduce the sample yourself |
