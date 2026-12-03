# 95. Appendix B: definitions and formulas

**Scope.** Definitions and formulas used across the corpus, written so that two people computing the same number get the same result. Every formula states its unit, its denominator and its limitation.

## 95.1 Definitions

| Term | Definition used here |
|---|---|
| Impression | A result shown for a query, counted per surface |
| Click | A visit originating from a result |
| Zero-click | Visibility with no resulting session |
| Presence | Appearing in an answer or citation, with or without a click |
| Citation | A source named or linked in a generated answer |
| Grounding | Retrieval of sources at answer time |
| Retrieval | Selection of passages for a query |
| Passage | A self-contained block extracted from a page |
| Extractability | How easily a passage can be lifted without context |
| Canonical | The URL chosen to represent duplicates |
| Indexable | Permitted and intended to appear in an index |
| Crawl budget | The rate at which a crawler requests a site |
| Orphan | An indexable URL with no internal inlinks |
| Crawl depth | Clicks from the home page to a URL |
| Discovery latency | Days from first internal link to first crawl |
| Re-crawl interval | Days between crawls of one URL |
| Facet | A filter value that generates a URL |
| Variant | A version of a product or page sharing one canonical |
| Qualified session | A session that reaches a defined intent event |
| Control set | Pages or queries not changed by a test |
| Holdout | A market or query set deliberately untreated |
| Panel | A frozen, versioned set of queries or prompts |
| Noise band | The range within which a change cannot be distinguished |
| Attribution | The rule assigning credit to a channel |
| Incrementality | The effect of the work compared with no work |
| Structured data | Machine-readable description of the page |
| Entity | A thing that facts attach to |
| sameAs | A link asserting identity with another profile |
| Evidence label | A marker stating how well a claim is supported |

## 95.2 Traffic and engagement

**Click-through rate** equals clicks divided by impressions, for the same query set, date range and surface. Limitation: it mixes surfaces and cannot separate zero-click substitution from a ranking loss.

**Qualified conversion rate** equals qualified conversions divided by qualified sessions, where qualified means a defined intent event, not all sessions. Limitation: the definition must be frozen; a change in the definition invalidates the series.

**Revenue per organic session** equals organic revenue divided by organic sessions, with the attribution method stated. Limitation: last-click attribution overcredits the final query.

## 95.3 Presence and answer measurement

**Presence share** equals prompts where you are cited or represented, divided by prompts run, per engine and panel version. Limitation: non-deterministic answers mean one run is not a measurement.

**Accurate representation share** equals prompts where every checked fact about you is correct, divided by prompts where you appear. Limitation: depends on a written rubric and a checked fact list.

**Noise band** for a presence share p with n prompts: standard error is the square root of p times one minus p divided by n. A difference smaller than about two standard errors is not distinguishable from noise.

| p | n | Standard error | Practical noise band |
|---|---|---|---|
| 0.20 | 100 | 0.04 | about 8 points |
| 0.20 | 200 | 0.028 | about 6 points |
| 0.50 | 100 | 0.05 | about 10 points |
| 0.10 | 100 | 0.03 | about 6 points |

Values are exact binomial arithmetic. The independence assumption is optimistic, because prompts cluster, so the real band is wider. [CONFIRMED for the arithmetic; STRONG for the correction]

**Prompts needed to detect an effect** is roughly 7.7 times p times one minus p divided by the square of the difference, for a 95 percent confidence level and equal group sizes. At p equal to 0.2 and a difference of 0.1, that is about 62 prompts per group.

## 95.4 Indexation and crawling

**Index coverage** equals indexed URLs divided by indexable URLs, per section. Limitation: the counted indexed figure is an estimate from outside the index.

**Bloat ratio** equals indexed URLs divided by URLs that received at least one organic session in 90 days. A ratio above ten on a catalogue usually indicates a rule failure.

**Crawl allocation share** equals verified crawler requests to a section divided by all verified crawler requests. Limitation: only verified traffic counts, and verification depends on reverse DNS.

**Error rate** equals 5xx responses divided by all responses to a bot, over 28 days. Limitation: rate alone hides bursts; record the longest burst duration too.

**Discovery latency** equals days between the first internal link to a URL and the first verified crawl request for it. Track the median per section, not the mean, which is distorted by outliers.

**Re-crawl interval** equals the median days between consecutive crawls of one URL in a fixed sample. Limitation: changed and unchanged URLs should be reported separately.

## 95.5 Content and operations

**Markup validity rate** equals pages with zero validation errors divided by pages sampled, per template.

**Review overdue share** equals pages past their review date divided by published pages in the reviewed set.

**Time to publish** equals the median days from approved brief to live page, per month.

**Reciprocal hreflang coverage** equals pages in a language set with correct return links divided by pages in the set.

**Holdout lift** equals treated outcome minus control outcome, divided by control outcome. State the matching method and the period.

**Cost per panel run** equals all prompt-run costs divided by prompts run. Use it to decide the cadence, not the panel size.

## 95.6 How to report these

1. State the denominator and the date range with every number.
2. State the method: counted, sampled, estimated or vendor-supplied.
3. Report the noise band alongside any change in a sampled measure.
4. Never mix a counted number with an estimated one in the same table without labelling both.
