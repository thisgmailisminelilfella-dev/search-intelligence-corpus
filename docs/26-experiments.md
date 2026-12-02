# Part VIII — Experimental Research Library

## What has been tested, what it showed, and what to test next

---

## 17.1 The GEO benchmark (Aggarwal et al., KDD 2024)

**Question.** Can content modifications increase visibility in generative engine answers?

**Method.** GEO-bench: 10,000 queries across domains, each paired with the top Google results as the corpus; a simulated generative engine; nine modification methods; visibility measured with position-adjusted word count and subjective impression.

**Reported results.** Improvements of up to roughly 40% on their metrics. Quotation addition, statistics addition, source citation and fluency optimisation performed well; keyword stuffing performed worse than baseline.

**Limitations.** Simulated engine; bespoke metrics; corpus limited to top results; effects concentrated in lower-ranked sources.

**Status.** `[EXPERIMENTAL]`, partially `[DISPUTED]` after later benchmark work reported smaller effects. The structural lesson (specificity and evidence help) is `[STRONG]`; the specific tactic deltas are not.

---

## 17.2 Replication and benchmark critiques

Subsequent academic benchmark work has tested similar interventions across multiple engines and found small or inconsistent effects for the original tactics. The methodological lesson matters more than the result: engine choice, metric definition and corpus construction determine outcomes. Any vendor claiming a universal GEO tactic is overstating the evidence.

---

## 17.3 llms.txt adoption and effect studies

**Question.** Do AI systems read and use llms.txt?

**Method.** Large-scale HTTP scans of top sites; server-log analysis; correlation between llms.txt presence and citation.

**Findings.**

- Adoption estimates range widely (roughly 5–13% of top domains depending on the sample and denominator).
- Google states Search does not use it.
- Server-log studies found little evidence of AI search crawlers fetching it.
- One controlled comparison of vendors with and without llms.txt found no significant citation difference.

**Status.** `[STRONG]` no effect on Google Search; `[HYPOTHESIS]` marginal benefit for coding agents.

---

## 17.4 Featured snippet format tests

**Question.** Does matching the existing snippet format increase the chance of winning it?

**Method.** Practitioner tests: compare pages with paragraph versus list versus table structures for the same query set, over time.

**Findings.** Format matching correlates with selection in many reported cases, but ranking remains a prerequisite and results are confounded by concurrent changes.

**Status.** `[STRONG]` that structure matters; `[EXPERIMENTAL]` that format matching is causal rather than correlational.

---

## 17.5 Internal linking tests

**Question.** Does adding contextual internal links to a target page improve its rankings?

**Method.** Matched pairs of pages; add links to treatment pages only; measure impressions and positions over 4–12 weeks.

**Findings.** Frequently positive for pages with few inlinks; effects are larger for new pages than established ones; confounded by crawl effects.

**Status.** `[STRONG]` that internal links aid discovery and can improve performance; effect size varies.

---

## 17.6 Title and snippet CTR tests

**Question.** Does rewriting titles improve click-through?

**Method.** Split templates; compare CTR at stable positions; control for seasonality.

**Findings.** CTR can move materially, but Google frequently rewrites titles, muting effects. Position-adjusted comparisons are essential.

**Status.** `[STRONG]` that titles affect CTR; `[EXPERIMENTAL]` for specific formulas.

---

## 17.7 Experiment protocols worth running now

### 17.7.1 Answer-first restructuring

Hypothesis: moving a direct answer to the first sentence after the heading increases snippet ownership and AI citation frequency. Assign 40 pages, matched by traffic; hold 40 as control. Measure snippet ownership and citations across a fixed prompt set for 8 weeks.

### 17.7.2 Evidence density

Hypothesis: adding sourced statistics and one expert quotation to a section increases citation frequency. Assign by section within comparable pages; blind coding of citation presence.

### 17.7.3 Entity disambiguation

Hypothesis: consistent full-name usage plus `sameAs` markup reduces misattribution in AI answers. Measure the rate of factual errors about the brand in a prompt panel.

### 17.7.4 Crawler policy effect

Hypothesis: allowing a search crawler that was previously blocked increases citations on that platform within 30 days. Natural experiment: change policy on a subset of domains.

### 17.7.5 Structured data and accuracy

Hypothesis: complete `Product` markup reduces price misstatements in AI answers. Measure error rate before and after across a product sample.

---

## 17.8 Rules for credible experiments

1. Pre-register the hypothesis, metric and analysis.
2. Use a control group.
3. Fix the measurement instrument for the duration.
4. Report effect sizes with uncertainty.
5. Publish null results.
6. Do not generalise across platforms without replication.
7. Separate correlation from causation in the write-up.

Most industry "case studies" fail at least four of these. Treat them as anecdotes that generate hypotheses, not as evidence that settles questions.
