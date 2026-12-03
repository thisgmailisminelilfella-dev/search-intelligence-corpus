# 59. Monitoring AI visibility

**Scope.** This chapter covers tooling and instrumentation for generative visibility: what to track, what not to trust, and how to build a programme that produces evidence rather than screenshots.

## 59.1 The measurement stack

| Layer | What to instrument | Frequency |
|---|---|---|
| Access | Crawler requests by token and IP | Continuous |
| Retrieval | Indexed URL count per engine's index where available | Weekly |
| Citation | Prompt panel results across engines | Weekly to monthly |
| Accuracy | Representation of key facts in answers | Monthly |
| Business | Branded search, qualified sessions, revenue | Monthly |

## 59.2 Building a prompt panel

A panel is a fixed set of real questions asked repeatedly across engines, regions and sessions.

Design rules:

1. 50 to 200 questions drawn from real user phrasing, not generated marketing questions.
2. Fixed region and language per panel; record device and signed-in state.
3. Ask the same questions on the same day each cycle.
4. Record full answers, citations and the position where you appear.
5. Store screenshots and raw text; a claim you cannot reproduce is worthless.

## 59.3 Avoiding known measurement traps

| Trap | Why it misleads | Mitigation |
|---|---|---|
| Non-deterministic answers | Same prompt gives different sources | Repeat each prompt three times, record distribution |
| Personalisation | Signed-in and history affect results | Use fixed fresh sessions |
| Location and language | Results differ by region | Fix locale per panel |
| Single engine generalisation | Engines retrieve differently | Report per engine, never averaged as one number |
| Vendor scores | Proprietary models with no method | Treat as estimates, not measurement |

[STRONG: known properties of generative systems and commercial tooling]

## 59.4 Comparing against competitors

- Use the same panel and the same day for every brand in the set.
- Report share of prompts cited, not average rank, which is not a meaningful concept in synthesis.
- Track share of accurate representation, not only presence; being cited wrongly is a liability.
- Prefer a small, stable panel over a large unstable one.

## 59.5 Reporting format

One page per engine per month:

1. Prompts asked, region and date.
2. Share cited, share represented accurately, share where a competitor was cited.
3. Three example citations with the quoted passage.
4. Diagnosis per failing prompt: not retrieved, retrieved not cited, cited inaccurately.
5. Actions for the next cycle, one per diagnosed cause.

The report is a diagnostic, not a scoreboard. If it does not change an action, stop producing it.

## 59.6 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Scores swing wildly | Non-determinism and vendor models | Repeat-prompt distribution |
| You appear in one region only | Locale and crawl access | Per-region panel and robots logs |
| Presence high, revenue flat | Citation to a non-commercial page | Which URL was cited |
| Competitor cited more often | Different evidence quality | Their citation passage versus yours |
| Report with no actions | Panel not connected to decisions | Redesign around diagnosed causes |
