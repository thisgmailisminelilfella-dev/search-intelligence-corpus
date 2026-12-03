# 59. Monitoring AI visibility

**Scope.** Tooling and instrumentation for generative visibility: what to track, what not to trust, and how to build a programme that produces evidence rather than screenshots.

## 59.1 The measurement stack

| Layer | What to instrument | Frequency |
|---|---|---|
| Access | Crawler requests by token and IP | Continuous |
| Retrieval | Indexed URL count per engine's index where available | Weekly |
| Citation | Prompt panel results across engines | Weekly to monthly |
| Accuracy | Representation of key facts in answers | Monthly |
| Business | Branded search, qualified sessions, revenue | Monthly |

Each layer has a different owner. Access belongs to engineering, retrieval and citation to search, accuracy to content and brand, business to analytics. A programme that assigns all five to one person produces a scoreboard and no actions.

## 59.2 Building a prompt panel

A panel is a fixed set of real questions asked repeatedly across engines, regions and sessions.

Design rules:

1. 50 to 200 questions drawn from real user phrasing, not generated marketing questions.
2. Fixed region and language per panel; record device and signed-in state.
3. Ask the same questions on the same day each cycle.
4. Record full answers, citations and the position where you appear.
5. Store screenshots and raw text; a claim you cannot reproduce is worthless.

Panel parameters to record with every run:

| Parameter | Why it matters |
|---|---|
| Engine and model version, if shown | Behaviour changes between versions |
| Region and language | Retrieval and indexing differ by locale |
| Signed-in or signed-out | Personalisation changes answers |
| Date and time | Answers move within hours |
| Prompt wording verbatim | Paraphrase changes retrieval |
| Follow-up turns, if used | Context alters later answers |

## 59.3 Avoiding known measurement traps

| Trap | Why it misleads | Mitigation |
|---|---|---|
| Non-deterministic answers | Same prompt gives different sources | Repeat each prompt three times, record the distribution |
| Personalisation | History and account affect results | Fixed fresh sessions |
| Location and language | Results differ by region | Fix locale per panel |
| Single-engine generalisation | Engines retrieve differently | Report per engine, never one averaged number |
| Vendor scores | Proprietary models with no method | Treat as estimates, not measurement |

[STRONG: known properties of generative systems and commercial tooling]

A second-order trap is denominator drift. Adding prompts to a panel changes every historical share. Version the panel and never compare across versions; start a new series instead.

## 59.4 Sampling error and how much to repeat

With a panel of 100 prompts and presence in 20 of them, the observed share is 20 percent. Because answers vary between runs, repeat each prompt three times and treat the per-prompt result as the average. Presence across prompts is then a proportion with a binomial standard error of roughly the square root of p times one minus p divided by n. At p equal to 0.2 and n equal to 100, that is about 4 percentage points. Differences below roughly 8 points between two months are not distinguishable from noise.

[CONFIRMED: standard binomial arithmetic; the assumption of independent prompts is an approximation, since clustered prompts are correlated and the true error is larger]

Practical implication: report month-over-month changes only when they exceed the noise band, or increase the panel rather than the frequency of reporting.

## 59.5 Comparing against competitors

- Use the same panel and the same day for every brand in the set.
- Report share of prompts cited, not average rank, which is not meaningful in synthesis.
- Track share of accurate representation, not only presence; being cited wrongly is a liability.
- Prefer a small, stable panel over a large unstable one.

## 59.6 Reporting format

One page per engine per month:

1. Prompts asked, region and date.
2. Share cited, share represented accurately, share where a competitor was cited.
3. Three example citations with the quoted passage.
4. Diagnosis per failing prompt: not retrieved, retrieved not cited, cited inaccurately.
5. Actions for the next cycle, one per diagnosed cause.

The report is a diagnostic, not a scoreboard. If it does not change an action, stop producing it.

## 59.7 Per-engine diagnosis

Failures look similar in a scorecard and different in a diagnosis. Three distinct states:

- **Not retrieved.** The engine never sees the page. Check crawl access, robots policy, index presence and internal linking.
- **Retrieved, not cited.** The passage exists but is weaker than the alternative. Check extractability, specificity and evidence.
- **Cited inaccurately.** The passage is ambiguous or undated. Check wording and qualifiers.

Each state has a different owner and a different fix. A single presence number collapses all three.

## 59.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Scores swing wildly | Non-determinism and vendor models | Repeat-prompt distribution |
| Present in one region only | Locale and crawl access | Per-region panel and server logs |
| Presence high, revenue flat | Citation to a non-commercial page | Which URL was cited |
| Competitor cited more often | Different evidence quality | Their citation passage versus yours |
| Report with no actions | Panel not connected to decisions | Redesign around diagnosed causes |
| Scores changed after a panel edit | Denominator drift | Version the panel and restart the series |
