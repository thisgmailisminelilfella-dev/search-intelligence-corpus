# Part XI — Reasoning Frameworks

## How to think about unfamiliar search problems

---

## 21.1 The core loop

1. **Frame the outcome.** What business result is at stake?
2. **Locate the stage.** Eligibility, relevance, quality, presentation, or measurement.
3. **Generate competing explanations.** At least three, including "the data is wrong".
4. **Specify discriminating evidence.** What observation separates the explanations?
5. **Collect the cheapest discriminating evidence first.**
6. **Decide, act, and define falsification.**
7. **Re-measure against a control.**

---

## 21.2 Epistemic rules

- Separate **mechanism** (how it works) from **correlation** (what co-occurs) from **claim** (what someone says).
- Ask what would falsify the belief. If nothing could, it is not a belief about the world.
- Prefer primary documentation over commentary; prefer replicated experiments over single tests.
- Distinguish "not documented" from "false". Absence of evidence is not evidence of absence, but it is not a licence to assert.
- State confidence explicitly: confirmed, strong, experimental, hypothesis, disputed, outdated.
- When two credible sources conflict, report the conflict rather than choosing silently.

---

## 21.3 Common reasoning failures

| Failure | Example | Correction |
|---|---|---|
| Metric substitution | Optimising rankings when revenue is the goal | Tie every metric to an outcome |
| Single-cause thinking | "Traffic fell because of the update" | Enumerate and test alternatives |
| Survivorship | "This tactic worked for a big site" | Ask about failures and base rates |
| Post hoc | "We changed X, then Y rose" | Use controls and timing checks |
| False precision | "This will add 23% traffic" | Give ranges and assumptions |
| Platform generalisation | "It works in Google, so it works in ChatGPT" | Verify per platform |
| Authority deference | "Google's John said..." | Separate statement from documentation |
| Novelty bias | "AI changes everything" | Identify which mechanism actually changed |

---

## 21.4 Worked scenario: a B2B site losing traffic

**Facts.** Organic sessions down 28% over three months. Revenue down 12%. Indexed pages stable. No manual action.

**Competing explanations.**

1. SERP feature expansion absorbed clicks for informational queries.
2. A core update reassessed content quality.
3. Competitor content improved for commercial queries.
4. Analytics or consent change under-reported sessions.
5. Seasonality or demand shift.

**Discriminating evidence.**

- Segment by query class: if informational clicks fell but commercial held, explanation 1 gains weight.
- Check dates against confirmed updates: explanation 2.
- Compare rankings for the top 50 commercial queries: explanation 3.
- Audit tag firing and consent rates: explanation 4.
- Year-over-year category demand: explanation 5.

**Decision rule.** Do not act until at least two explanations are eliminated. The most common error is rewriting content when the analytics tag broke.

---

## 21.5 Worked scenario: "Why is our competitor cited and we are not?"

**Facts.** A competitor appears in AI Overviews for 40% of priority prompts; you appear in 5%. You outrank them for several head terms.

**Hypotheses.**

1. Their pages answer sub-questions you do not cover.
2. Their passages are more self-contained.
3. Their source authority is stronger for these topics.
4. Their content is fresher.
5. Their structured data is more complete.
6. Your pages are indexed but not snippet-eligible.

**Procedure.** Run the prompt panel, record cited URLs, fetch those pages, and compare section-by-section: heading phrasing, answer placement, specificity, evidence, tables, dates. Check index status and snippet eligibility for your equivalents.

**Typical finding.** The competitor has a dedicated section for each sub-question, each opening with a direct answer. Your page covers the topic in continuous prose. The fix is structural, not a secret tactic.

---

## 21.6 Worked scenario: conflicting evidence

**Situation.** One study says quotations increase AI citation by 40%; another finds no effect.

**Reasoning.** Compare engines, metrics, corpora, sample sizes and publication incentives. The first used a simulated engine and bespoke metrics; the second tested production systems with smaller effects. Neither is decisive. The practical conclusion: include quotations because they improve credibility and readability, not because they reliably increase citations.

**Rule.** When evidence conflicts, act on the mechanism that both studies agree exists (specificity and evidence), and label the tactical claim as uncertain.

---

## 21.7 Knowing when you do not know

Signals that you lack sufficient information:

- You cannot name the platform's index that would serve the answer.
- You have not seen the page's raw HTML.
- You have no baseline measurement.
- You are reasoning from a single case study.
- The recommendation would be identical for every site.

In these situations, the correct output is a request for specific evidence, not a confident recommendation.
