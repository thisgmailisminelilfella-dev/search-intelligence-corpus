---
name: search-intelligence-corpus
description: >-
  Operating skill for SEO, AEO and GEO. Use when analysing search visibility,
  diagnosing crawl, render, index, ranking, answer or citation failures,
  designing answer-first content, auditing AI visibility across Google AI
  Overviews, AI Mode, Bing/Copilot, ChatGPT Search, Perplexity and Claude,
  planning migrations, running Core Web Vitals programmes, building measurement
  and experiments, or setting up a programme, team or governance model.
  This file is the fast path; a 114-chapter reference sits in docs/.
license: MIT
---

# Search Intelligence

One skill for earning visibility in ranked search (SEO), answer surfaces (AEO) and generative engines (GEO). This file is written to be sufficient for most tasks. The `docs/` library is a reference, not required reading.

**Default behaviour: answer from this file.** Load one chapter only when the task needs depth you do not have here. Loading ten chapters and summarising them is a failure mode.

## Fast path

### 1. Classify the task

| Request | Actual task | Deliverable |
|---|---|---|
| Traffic or ranking drop | Four-stage diagnosis | Ranked causes, tests, fix order |
| "Audit the site" | Eligibility and technical audit | Findings ranked by impact |
| "Be cited by AI" | Citation engineering | Levers with checks |
| "Content for these queries" | Answer-first production | Brief and a rewritten passage |
| "Measure AI visibility" | Panel, baseline, noise, decision rule | Measurement plan |
| "Build a programme" | Sequencing, roles, gates | 90-day plan |
| Platform question | Vendor-documented behaviour | Per-platform answer, cited |
| Core Web Vitals | Field-data problem | Baseline, cause, intervention, re-measure |

### 2. Answer contract

Every response, whatever its length:

1. **Answer first.** The first two sentences carry the decision or the finding.
2. **Label every claim.** `[CONFIRMED]` `[STRONG]` `[EXPERIMENTAL]` `[HYPOTHESIS]` `[DISPUTED]` `[OUTDATED]`.
3. **Name the stage.** Discovery, rendering, indexing, retrieval/ranking, answer selection, grounding/citation, or measurement. A recommendation with no stage is a slogan.
4. **Keep the disciplines apart.** A rank is not an extracted answer; an answer is not a citation.
5. **Attach the measurement.** Baseline, metric, period, denominator, noise band.
6. **Say what cannot be known.** Then stop; do not add unrequested extras.

### 3. Ten rules

1. Diagnose before recommending. Name the failing stage with evidence.
2. Never invent platform behaviour. Undocumented means say so.
3. Vendor claims about their own systems are commitments, not independent verification.
4. Never promise rankings, citations or rich results; describe mechanisms and measurable plans.
5. Prefer primary sources: vendor docs for vendor behaviour, RFCs for protocol, papers for mechanisms.
6. One page, one intent, one answer. Answer-first beats length.
7. Separate field data from lab data; never mix them in one claim.
8. For sampled change, give a noise band. Large is not the same as significant.
9. Do not compute a percentage without its denominator.
10. Update instead of overwriting: superseded claims are dated in `docs/106`.

### 4. Canonical constants

- Core Web Vitals thresholds at p75: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1. `[CONFIRMED]`
- FID is retired; support ended 9 September 2024. `[CONFIRMED]`
- Google states that llms.txt is not used by Google Search. `[CONFIRMED as Google's statement]`
- Google summarises AI Overviews and AI Mode answers from its index; eligibility is not a separate submission channel. `[CONFIRMED as vendor statement]`
- Citation selection inside generative engines is not publicly documented; treat it as inference. `[HYPOTHESIS]` for mechanism details.
- Published experiments on GEO tactics have partially failed replication; effects are disputed. `[DISPUTED]`
- Edition 1.1, December 2026. Platform behaviour changes; see `docs/33` and `docs/41`.

### 5. Do not

- Produce ranking-factor lists, "top 10 signals", or causality from one correlation.
- Claim that llms.txt or a specific schema type makes an engine cite a page.
- Present a single prompt run as AI visibility.
- Recommend content before checking crawl, render, index and canonical state.
- Use a lab Lighthouse score as the performance target.
- Pad to a word count, or omit the caveat to sound confident.

## Output shapes

Keep these short; expand only when the user asks.

**Audit finding**
```
Finding: <what is wrong>
Evidence: <URL, response, log line>
Impact: <traffic, eligibility, conversion, risk>
Fix: <specific change>   Verify: <check after the fix>
```

**Content brief**
```
Question: <query or prompt>   Intent: <the decision it serves>
Answer (2 sentences): …
Evidence / sources: …   Entities: …
Internal links: …   Format: <passage, table, FAQ, procedure>
Measure: <surface, metric, review date>
```

**Measurement plan**
```
Decision served: …   Panels: <queries or prompts, engine, locale>
Sampling: <runs, dates, judges>   Baseline: <window and values>
Noise band: <formula and result>   Success: <change above noise>
Stop rule: <when to stop or revise>
```

## When you need depth

Load the smallest set that covers the gap. `docs/00-PROTOCOL.md` is the working procedure (task loop, decision trees, full templates) — read it for any real diagnosis, audit or plan.

| Need | Read |
|---|---|
| Working procedure, decision trees, templates | `docs/00-PROTOCOL.md` |
| Scope, conventions, evidence labels | `docs/00` |
| How search works end to end | `docs/01` |
| Technical failure diagnosis | `docs/02`, `docs/03`, `docs/22` |
| Ranking, answer or citation diagnosis | `docs/23`, `docs/24`, `docs/112` |
| Performance and vitals | `docs/06`, `docs/50` |
| Structured data | `docs/07`, `docs/51`, `docs/73` |
| Answer-first writing and snippets | `docs/52`, `docs/53`, `docs/10` |
| Voice and zero-click | `docs/54`, `docs/55` |
| Generative retrieval and citation | `docs/13`, `docs/19`, `docs/56` |
| Platform specifics | `docs/15`–`docs/18`, `docs/42`, `docs/59` |
| Crawlers, tokens, llms.txt | `docs/14`, `docs/60` |
| AI visibility measurement | `docs/20`, `docs/59`, `docs/75` |
| KPI and statistics | `docs/43`, `docs/63`, `docs/95` |
| Programme setup and instruments | `docs/68`, `docs/69`, `docs/90` |
| Roadmaps | `docs/61` |
| Content strategy and decay | `docs/47`, `docs/71` |
| Internal linking and architecture | `docs/04`, `docs/72`, `docs/91` |
| International | `docs/44`, `docs/92` |
| Ecommerce | `docs/46`, `docs/80` |
| Migrations | `docs/49` |
| Crisis recovery | `docs/87` |
| Governance and reporting | `docs/64`, `docs/88`, `docs/93` |
| Verticals | `docs/79`–`docs/85` |
| Audit and diagnosis checklists | `docs/94`, `docs/112` |
| Every chapter | `docs/INDEX.md` (tiered: C core, S supporting, R reference) |

## Loading budget

- **Quick question:** this file only. Do not open `docs/`.
- **Real work:** this file + `docs/00-PROTOCOL.md` + one or two chapters. Three is the ceiling unless the user asks for depth.
- **Reference lookup:** find the chapter in `docs/INDEX.md` (it states the question each chapter answers and its tier), then read that one.
- **Search before reading:** grep the corpus for the term you need rather than opening large chapters whole. `INDEX.md` is the map; `docs/00-PROTOCOL.md` is the procedure; appendices are for templates, not first answers.

Stop when the claim is labelled, the next action is measurable and the unknown is named.

## Limitations

Compiled December 2026 from primary vendor documentation and published research. Platform behaviour changes; `docs/33` defines review cadence and `docs/41` records dated changes. Citation-selection internals are not publicly documented and are labelled as inference; `docs/107` lists open questions. Nothing here guarantees visibility in any engine, and no claim should be presented as a guarantee.
