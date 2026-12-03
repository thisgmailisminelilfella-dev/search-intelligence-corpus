# 70. Query and prompt panel design

**Scope.** Every measurement in this corpus depends on a chosen set of queries or prompts. This chapter is the method for choosing that set so it measures what you claim, and so a second person can reproduce it.

## 70.1 The panel is an instrument, not a list

A keyword list is a wish. A panel is a measuring instrument with a sampling frame, a size, a version and a refresh policy.

Four properties define a usable panel:

1. **Sampling frame.** How the queries were drawn: real query data, support logs, sales calls, or prompt logs from an assistant.
2. **Size.** Enough queries to detect the change you care about, and few enough to run every cycle.
3. **Version.** A frozen file, dated, with a changelog.
4. **Refresh policy.** When queries are added or retired, and how the series is restarted.

## 70.2 Where queries come from

| Source | What it gives | Bias to correct |
|---|---|---|
| Search engine query reports | Real demand with impressions | Skewed to what you already rank for |
| Site search logs | Internal demand and vocabulary | Skewed to existing navigation |
| Support tickets and chat logs | Problems in the customer's words | Skewed to failures |
| Sales call notes | Buying questions | Skewed to late-stage intent |
| Prompt logs from assistants | How people ask machines | Skewed to early adopters |
| Community and forum questions | Long-tail phrasing | Skewed to vocal minorities |

Use at least three sources. A panel drawn from one source measures that source, not demand.

## 70.3 Intent classes and how many queries each needs

| Class | Example shape | Share of panel | Why |
|---|---|---|---|
| Definitional | What is X | 15 percent | Answer surface, low commercial value |
| Comparative | X vs Y, best X for Z | 20 percent | High commercial value, citation sensitive |
| Procedural | How to do X | 15 percent | Extraction friendly, support deflection |
| Problem | Why does X fail, X error | 20 percent | Support cost, high trust value |
| Commercial | X pricing, X alternatives | 20 percent | Revenue proximity |
| Local | X near me, X in city | 10 percent | Only for multi-location businesses |

Adjust the shares to your business, then freeze them. Changing shares mid-series invalidates the comparison.

## 70.4 Sizing the panel

Sizing is arithmetic, not intuition. If presence is around 20 percent and you want to detect a move to 30 percent, a panel of 100 gives a standard error near 4 points, so a 10-point move is detectable and a 4-point move is not.

[CONFIRMED: binomial arithmetic; the independence assumption is optimistic because queries cluster, so the real detectable difference is larger]

Practical rules:

- 50 queries for a rough signal, reported with wide uncertainty.
- 100 to 200 queries for a programme that reports monthly.
- 300 or more only if you can run it consistently; an unrunnable panel measures nothing.
- Split large panels into clusters and report cluster-level movement, since a single aggregate number hides opposite movements.

## 70.5 Prompt phrasing rules

Prompt panels are more sensitive to wording than keyword panels, because generative retrieval depends on the exact ask.

1. Record the prompt verbatim, including punctuation and case.
2. Use the phrasing a real person would type or say, not marketing language.
3. Avoid prompts that name your brand unless brand visibility is the subject.
4. Include the qualifiers real users add: price, region, year, audience.
5. Do not paraphrase between cycles; a paraphrase is a new prompt and a new series.
6. Keep a small set of paraphrases per intent to measure wording sensitivity deliberately, labelled as such.

## 70.6 The freeze and version discipline

A panel file contains: version number, date, owner, query list with intent class, notes on known issues, and the changelog of additions and retirements.

Rules:

- Never edit a live panel. Create version n+1, keep the old file, and mark the date the new version took effect.
- When a query is retired, its history is retired with it. Do not backfill.
- Report the panel version on every chart. A chart without a version is not evidence.

## 70.7 Refresh policy

| Trigger | Action | Consequence |
|---|---|---|
| New product line | Add 5 to 10 queries in the next version | Series continues with a marked break |
| Demand shift | Add a new cluster, retire dead queries | Report old and new separately |
| Engine change | No change to the panel | Attribution becomes ambiguous; note the date |
| Panel too long to run | Cut the lowest-value cluster | Document the cut and the reason |

## 70.8 Avoiding panel bias

- Do not select queries where you already rank first; the panel will show a ceiling you created.
- Do not select only branded queries; the panel becomes a brand tracker, which is a different instrument.
- Do not translate a panel carelessly across markets; query phrasing is market-specific. Build a separate panel per language.
- Do not use a competitor's published panel as your own; their frame is unknown.

## 70.9 A worked panel entry

The panel below is illustrative, with invented values:

| Field | Example value |
|---|---|
| Version | 3 |
| Date frozen | 1 December 2026 |
| Region and language | United Kingdom, English |
| Query | compare accounting software for freelancers |
| Intent class | Comparative |
| Source | Site search, 84 sessions in 90 days |
| Baseline presence | Cited in 1 of 3 runs, engine A |
| Owner | Search lead |

The row is useful because a second person can re-run it and get a comparable answer. That is the whole test.

## 70.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Panel shows no movement ever | Queries chosen where you always appear | Sampling frame |
| Movement every month in both directions | Panel too small or unstable | Size and noise band |
| Numbers not reproducible | No verbatim record or version | Panel file discipline |
| Report contested by stakeholders | Frame drawn from one biased source | Add sources and document |
| Cost of running panel too high | Too many queries, too many engines | Cut clusters, keep cadence |
