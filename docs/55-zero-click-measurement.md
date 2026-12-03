# 55. Zero-click measurement and incrementality

**Scope.** When answers appear in results, clicks disappear. This chapter covers how to measure presence without clicks, and how to decide whether a visibility programme is worth its cost.

## 55.1 The measurement problem

Classical analytics counts sessions. Zero-click visibility produces no sessions. Therefore:

- a successful answer strategy can look like a traffic decline in analytics;
- a failing answer strategy can look neutral if other channels grow;
- aggregate traffic hides the substitution.

Fix: measure presence, demand and business outcomes separately, and never infer presence from traffic alone.

## 55.2 Three layers of measurement

| Layer | Metric | Source |
|---|---|---|
| Presence | Share of target queries where you appear in answers or citations | Manual sampling, vendor tooling, SERP observation |
| Demand | Branded and category search volume | Search Console, keyword tools as estimates |
| Outcome | Qualified sessions, leads, revenue | Analytics, CRM, finance |

Each layer answers a different question. Reporting one as if it were another is the common error.

## 55.3 Incrementality without a control group

True incrementality requires a control. Practical approximations:

1. **Holdout markets.** Pause work in one market and compare against matched markets. This is the strongest available design at reasonable cost. [STRONG]
2. **Holdout query sets.** Track a set of queries you deliberately do not target and compare their performance over time.
3. **Interrupted time series.** Compare the trajectory before and after a change, with seasonality adjusted against a previous year.
4. **Synthetic control from similar sites.** Weak but better than nothing; state the assumption explicitly.

Without any of these, attribute loosely and label the result as association, not causation. [CONFIRMED as a statistical caution]

## 55.4 Zero-click does not mean zero value

Ways an answer can create value without a click:

- branded search lift after repeated exposure;
- direct visits or app sessions;
- calls and bookings from local answers;
- reduced support load when the answer is correct;
- trust and preference that show up in later choice.

Measure these with brand tracking and conversion-path analysis, not with session counts.

## 55.5 A practical zero-click dashboard

Track monthly, same queries, same region:

1. Share of tracked queries with a direct answer you own.
2. Share with a citation you own.
3. Share where a competitor owns the answer.
4. Branded search volume and branded click-through rate.
5. Qualified sessions and conversion rate from organic.
6. Revenue and pipeline attributable to organic, with the attribution method stated.

## 55.6 When to stop investing

Stop or reduce when three conditions persist for two quarters:

- presence share is flat despite content investment;
- no lift in branded search or qualified conversion;
- the opportunity cost of the content exceeds the measured outcome.

This is a business decision, not a technical one; record it. [STRONG]

## 55.7 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Traffic down, presence up | Zero-click substitution, not failure | Presence share and branded search |
| Traffic up, presence flat | Other channels or seasonality | Channel mix and control markets |
| Spend with no measurable effect | No holdout, no presence tracking | Design a control before more spend |
| Reported citations unverifiable | Sampling error or vendor overreach | Reproduce the sample yourself |
