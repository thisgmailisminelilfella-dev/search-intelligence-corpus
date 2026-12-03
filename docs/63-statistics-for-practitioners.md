# 63. Statistics for search practitioners

**Scope.** Search data is noisy, seasonal and often misread. This chapter gives the minimum statistical literacy to avoid false conclusions.

## 63.1 Noise before signal

Weekly search data varies for reasons unrelated to your work: demand, competitors, SERP layout tests, device mix, reporting lags and sampling.

Practical rules:

- Do not react to a single week. Use four-week rolling comparisons. [STRONG as practice]
- Compare year over year for seasonal categories; a week-over-week move in a seasonal category is nearly meaningless.
- Keep a control set: pages you did not change, in the same category. If the control moves with the change, the change did not do it.
- Report the variability, not just the point estimate.

## 63.2 Small samples

- Rankings tracked for 20 queries cannot support a site-wide claim.
- A panel of 30 prompts gives wide uncertainty; report it as a sample.
- Conversion comparisons need hundreds of conversions, not dozens, before direction is trustworthy.

Rule of thumb: if a subgroup has fewer than 30 events, describe it as anecdote. [STRONG as a caution, not a precise threshold]

## 63.3 Simpson's paradox in segmented data

Aggregate conversion can rise while every segment falls, if the traffic mix shifts toward high-converting segments.

Guard: always inspect the top three segments (device, intent cluster, market) before concluding a change worked.

## 63.4 Selection and attribution bias

| Bias | Example | Mitigation |
|---|---|---|
| Survivorship | Studying only pages that rank | Include pages that did not |
| Selection | Auditing successful sites | Compare against failed ones |
| Recency | Using last month as baseline | Compare same period last year |
| Attribution | Crediting the last channel | Use holdouts or matched controls |
| Publication | Reporting only wins | Pre-register the test |

## 63.5 Reading vendor claims

Ask five questions of any tool or case study:

1. What is the sample, and where did it come from?
2. What is the comparison group?
3. What period, and is seasonality handled?
4. Is the measurement reproducible?
5. What would disprove the claim?

If a claim cannot answer three of five, treat it as marketing. [CONFIRMED as an evidence standard]

## 63.6 Correlations used carefully

- Correlation between link growth and rankings is not evidence that links caused the change.
- Published studies of generative-engine visibility use small samples and have been disputed on replication. [DISPUTED: the widely cited GEO study reporting large gains; replications did not reproduce the magnitude]
- Report correlation as a hypothesis to test, not as a mechanism.

## 63.7 A reporting template

1. Question asked.
2. Data source, period and segmentation.
3. Baseline and comparison method.
4. Result with variability.
5. Interpretation, labelled as association or causal.
6. What would change the conclusion.

## 63.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Big move in one week | Noise or test rollout | Four-week rolling average |
| Lift only in aggregate | Mix shift | Segments |
| Result reverses next month | Seasonality | Year-over-year |
| Claim fails to reproduce | Sampling or non-determinism | Re-run the same protocol |
