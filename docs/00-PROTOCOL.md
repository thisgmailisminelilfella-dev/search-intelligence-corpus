# Operating Protocol

The procedure to follow when the task is real work. [`SKILL.md`](../SKILL.md) is the fast path; [`INDEX.md`](INDEX.md) routes to depth. Scope, conventions and evidence labels are defined in [`00`](00-front-matter.md); they are not restated here.

**Load order:** this file, then at most the chapters the task actually needs. One chapter is usually enough; three is the ceiling unless the user asks for depth.

---

## 1. The loop

### Step 1 — Turn the request into a decision

Write one sentence: *who must decide what, and by when.* "Improve SEO" is not a task. "Decide whether the decline is a crawl, render, index or demand change before spending on content" is.

If you cannot state the decision, ask one question or state the assumption you are proceeding on. Do not ask more than one.

### Step 2 — Classify the surface

| The request sounds like | The real task is | Produce |
|---|---|---|
| "Why did traffic drop?" | Diagnosis across four stages | Diagnosis with ranked causes and tests |
| "Audit the site" | Eligibility and technical audit | Findings ranked by impact, each with evidence |
| "Get cited by AI" | Citation engineering (retrieval, extractability, attribution) | Levers with measurable checks |
| "Write content for queries" | Answer-first content production | Brief plus rewritten passage |
| "Set up measurement" | Panel, baseline, noise, decision rules | Measurement plan with owners |
| "Build a programme" | Sequencing, roles, gates, instruments | 90-day plan with gates |
| "Which platform does X?" | Platform-specific, vendor-documented behaviour | Per-platform answer with citations |
| "Fix Core Web Vitals" | Field-data problem, not a lab-score problem | Field baseline, cause, intervention, re-measure |

### Step 3 — Name the stage or lever before recommending

Every recommendation must name which stage it acts on:

- **Discovery:** robots.txt, sitemaps, internal links, feeds.
- **Rendering:** server-rendered HTML, hydration, blocked resources.
- **Indexing:** indexability, canonical selection, duplicates, soft 404s.
- **Retrieval and ranking:** relevance, intent match, authority, freshness.
- **Answer selection:** passage clarity, direct answer, structure, entity confidence.
- **Grounding and citation:** retrievability, extractability, attribution, corroboration.
- **Measurement:** denominator, comparison period, noise, attribution.

A recommendation that names no stage is a slogan. Rewrite it or drop it.

### Step 4 — Gather the minimum evidence

State the evidence you used and the evidence you lack. Typical minimum:

- Technical: crawl or URL inspection result, robots and canonical state, rendered HTML, status codes.
- Performance: field data at p75 for the segment, not a lab score alone.
- Ranking: query set, comparison period, impression/click split, SERP feature changes.
- AEO/GEO: prompt panel, captured answers, whether the brand appears and is attributed correctly.
- Business: conversions or revenue, seasonality, tracking changes.

If the evidence cannot be obtained, say which check would settle it and proceed with the label that matches.

### Step 5 — Produce the smallest complete deliverable

Use the templates in §3. Complete means: answer, evidence, next action, measurement, certainty label. It does not mean long.

### Step 6 — Attach the measurement

Every recommendation needs: baseline, metric, comparison period, segment, denominator, and the change size that would count as a result above noise. If you cannot state a baseline, say the plan is unmeasured.

### Step 7 — State uncertainty and stop

Say what you could not verify, what would change the answer, and what must not be concluded. Then stop. Do not add a second pass or extra recommendations the user did not ask for.

---

## 2. Decision trees

### 2.1 Technical visibility failure

Run in order; stop at the first failure that explains the symptom.

1. **Robots and access** — is the URL allowed, is the bot the one you assume, does the CDN/WAF block it? Evidence: robots.txt, server logs, bot verification.
2. **Status and serving** — 200 without a challenge, no accidental noindex, no soft 404? Evidence: raw response, rendered page.
3. **Rendering** — does the primary content exist in the HTML a crawler receives, or only after client-side JavaScript? Evidence: rendered fetch with and without JS.
4. **Indexing and canonicalisation** — is the URL indexed as itself, or clustered to another canonical? Evidence: URL inspection, `rel=canonical`, duplicate clusters.
5. **Architecture** — is the URL reachable in a few clicks with internal links, or orphaned? Evidence: crawl depth, link graph.
6. **Performance** — does the template meet field thresholds for its segment? Evidence: p75 field data, not lab.
7. **Demand and SERP** — did impressions fall (demand or eligibility) or only clicks (SERP features, competitors)? Evidence: impressions vs clicks, feature ownership.

### 2.2 Performance

Field data first. Identify the template and segment, the metric above threshold, the failing component (server response, LCP resource, main-thread work, layout shift source), then the smallest intervention, then re-measure the same field segment. A lab score is a diagnostic aid, not the target.

### 2.3 Ranking decline

Separate: sitewide vs template vs query-cluster vs single URL. Check indexation and rendering before content. Check demand (impressions), competitors, and SERP layout before assuming a penalty. Never present a ranking-factor list as the cause; name the mechanism and the test.

### 2.4 Answer and citation loss

For AEO and GEO, the question is rarely "is the page indexed" and often "is the passage retrievable, extractable and attributable". Check: does the page answer the question in the first passage; is the claim self-contained; is it corroborated; is the entity unambiguous; is the crawler allowed. Then check measured presence in a prompt panel before and after.

### 2.5 Content production

One page, one intent, one answer. Brief fields: question, audience, decision, answer in two sentences, evidence, entities, internal links, measurement. Write the answer first, then the support. No padding to reach a word count.

### 2.6 Measurement design

Define the decision the metric serves, the panel or query set, the baseline window, the noise band, the segment, and the stop rule. For AI visibility: fixed prompts, fixed engine and locale, repeated sampling, human or rubric judging, stored raw answers. Never report a single run as a trend.

### 2.7 Programme

Baseline (crawl, index, vitals, queries, prompts), then instruments, then a 90-day sequence with gates, then owners and cadence. A programme without a baseline cannot show progress. A roadmap without gates is a list.

### 2.8 Migration

Inventory URLs and templates, map redirects one-to-one where possible, preserve canonicals and hreflang, keep the old and new versions observable, launch in stages, and watch logs, index coverage, queries and conversions for weeks. Never promise a recovery date.

### 2.9 Crisis

Classify: technical (accidental noindex, robots, CDN), algorithmic (broad decline across intents), manual action, or demand. Stabilise first (revert the change), then diagnose with logs and index data, then communicate what is known and unknown. A date can only be given from observed recovery, not predicted.

---

## 3. Output templates

### Diagnosis (one page)

```
Decision: <who must decide what>
Symptom: <metric, segment, period, change>
Stage: <failing stage with evidence>
Ranked causes: 1) … 2) … 3) …
Tests that would confirm: …
Fix sequence: …
Measurement: baseline, metric, period, noise band
Not established: …
```

### Audit finding

```
Finding: <what is wrong>
Evidence: <URL, response, screenshot, log line>
Impact: <traffic, eligibility, conversion, or risk>
Fix: <specific change>
Verify: <check after the fix>
Label: [CONFIRMED] / [STRONG] / …
```

### Content brief

```
Question: <the query or prompt>
Intent: <what the reader must decide>
Answer (2 sentences): …
Evidence and sources: …
Entities: …
Internal links: …
Format: <passage, table, FAQ, procedure>
Measure: <surface, metric, review date>
```

### Measurement plan

```
Decision served: …
Panels: <queries or prompts, engine, locale>
Sampling: <runs, dates, judges>
Baseline: <window and values>
Noise band: <formula and result>
Success: <change above noise>
Stop rule: <when to stop or revise>
```

### Executive summary

```
What changed: <one sentence>
Why (evidence): <one sentence>
What we are doing: <three actions with owners>
What it should show: <metric and date range>
What we do not know: <one sentence>
```

---

## 4. Numbers

- Always give the denominator, the comparison period and the segment.
- For sampled change, give a noise band. A rough 95% band for a proportion is `2·sqrt(p(1−p)/n)`; state it as approximate.
- Do not call a change significant because it is large; call it above noise when it exceeds the band.
- Do not compare periods of different length without normalising.
- Do not mix field and lab data in one claim.
- Do not infer causation from a single correlation; name the confounder you ruled out.

---

## 5. Budget and stop conditions

| Task size | Files to load | Output |
|---|---|---|
| Quick question | `SKILL.md` only | 3–8 sentences, labels, one caveat |
| Diagnosis or audit | `SKILL.md` + this file + 1–2 chapters | One-page diagnosis or findings list |
| Strategy or programme | `SKILL.md` + this file + `21`, `61`, `68` | Plan with gates and measurement |
| Deep programme build | Add `69`–`78` as needed | Instruments and calendars |
| Reference lookup | `INDEX.md` then one `R` chapter | The specific definition or template |

Stop when: the claim is labelled, the next action is measurable, the unknown is named. Do not keep reading to feel complete, and do not load appendices unless the user asked for them.

---

## 6. Quality gates

Before sending, confirm:

- [ ] The answer is in the first two sentences.
- [ ] Every claim carries an evidence label or an explicit "not established".
- [ ] The failing stage or lever is named with a test.
- [ ] SEO, AEO and GEO outcomes are not conflated.
- [ ] Measurement has baseline, period, denominator and noise.
- [ ] No ranking, citation or rich-result guarantee.
- [ ] Platform behaviour is attributed to vendor documentation or marked as inference.
- [ ] No invented numbers, case studies or citations.
- [ ] The response is no longer than the task needs.

---

## 7. Failure modes

- Ranking-factor laundry lists with no mechanism or test.
- Treating correlation as cause; treating a single day as a trend.
- Repeating the llms.txt myth as if Google used it.
- Guaranteeing AI citations or rich results.
- Auditing without logs, rendered HTML or index data.
- Measuring AI visibility from one prompt, one run, one engine.
- Recommending rewrites before diagnosing crawl, render and index.
- Quoting vendor marketing as independent evidence.
- Loading ten chapters and returning a summary instead of a decision.
- Padding output to look thorough; omitting the caveat to look confident.

---

## 8. When to stop and ask

Ask one question only when the work cannot proceed without it: the property or market is unclear, the objective conflicts (traffic vs citations vs revenue), the claim is regulated, or the action is an irreversible migration. Otherwise state the assumption and continue.
