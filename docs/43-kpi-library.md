# KPI Library

## Definitions, formulas and cautions

Every metric here states what it measures, how it is computed, and what it cannot tell you. Definitions must be shared across teams before reporting begins.

---

## 34.1 Visibility metrics

| Metric | Definition | Formula | Cannot tell you |
|---|---|---|---|
| Indexed URL count | URLs eligible to appear | Count from index report | Whether they rank or earn clicks |
| Index coverage rate | Share of inventory indexed | Indexed ÷ indexable inventory | Quality of the indexed set |
| Ranking distribution | Count of queries by position band | Query count per band | Traffic or revenue |
| Average position | Mean rank across a query set | Sum of positions ÷ queries | Click potential; heavily skewed by features |
| Share of voice | Share of impressions or rankings vs. a competitor set | Own ÷ total in set | Profitability |
| SERP feature ownership | Share of queries where a feature links to you | Owned features ÷ tracked queries | Whether the feature produced value |
| AI citation rate | Share of prompts where you are cited | Cited prompts ÷ total prompts | Accuracy of what was said |
| AI citation share | Share of citations in an answer belonging to you | Own citations ÷ all citations | Traffic or conversion |
| AI accuracy rate | Share of claims about you that are correct | Correct claims ÷ total claims | Whether anyone saw them |

---

## 34.2 Traffic and engagement

| Metric | Definition | Caution |
|---|---|---|
| Organic sessions | Sessions from organic search | Dark traffic misclassification |
| Organic clicks | Clicks recorded in Search Console | Sampled and aggregated |
| CTR | Clicks ÷ impressions | Changes with SERP layout and features |
| Engaged sessions | Sessions meeting engagement criteria | Platform definition varies |
| Bounce rate | Single-page sessions | Not a ranking signal |
| Scroll depth | Share of page scrolled | Instrumentation-sensitive |
| Returning users | Users with prior sessions | Consent and cookie restrictions |

---

## 34.3 Outcome metrics

| Metric | Definition | Formula |
|---|---|---|
| Conversion rate | Conversions ÷ sessions | Define conversion explicitly |
| Revenue per session | Revenue ÷ sessions | Exclude tax and shipping consistently |
| Assisted conversions | Conversions with organic in the path | Attribution model dependent |
| Pipeline influenced | Value of deals with organic touchpoints | CRM-dependent |
| Customer acquisition cost | Spend ÷ new customers | Allocate fixed costs deliberately |
| Support deflection | Tickets avoided through self-service content | Estimated, not measured directly |
| Branded search volume | Searches containing the brand | Confounded by offline marketing |

---

## 34.4 Technical metrics

| Metric | Definition | Threshold |
|---|---|---|
| LCP p75 | 75th percentile largest contentful paint | 2.5 s good, 4.0 s poor |
| INP p75 | 75th percentile interaction latency | 200 ms good, 500 ms poor |
| CLS p75 | 75th percentile layout shift | 0.1 good, 0.25 poor |
| TTFB p75 | 75th percentile time to first byte | Aim under 800 ms |
| 5xx rate | Server errors ÷ requests | Near zero for crawlers |
| Crawl waste | Requests to non-canonical or non-indexable URLs ÷ total | Lower is better |
| Time to first crawl | Median days from publication to first fetch | Lower is better |

---

## 34.5 Experiment metrics

| Metric | Use |
|---|---|
| Treatment effect | Difference between treatment and control |
| Confidence interval | Uncertainty around the effect |
| Minimum detectable effect | Smallest effect the design can detect |
| Statistical power | Probability of detecting a true effect |

A test with 20 pages and a 10% baseline citation rate cannot detect a 2-point improvement. Say so before running it.

---

## 34.6 Reporting rules

1. Every metric has one definition, published and versioned.
2. Every report states the date range, filters and data source.
3. Every comparison states the baseline.
4. Every claim of change states the confidence level.
5. Every dashboard links to the definition.
6. No metric is reported without its business interpretation.

A KPI without a definition is an argument waiting to happen.
