# 104. Appendix K: reference cards

**Scope.** One card per discipline: purpose, the three checks that matter, the three metrics, the three failure modes and the three artefacts. Print or pin them; each card should be readable in under two minutes.

## 104.1 Classical search card

**Purpose.** Make pages eligible, discoverable and answerable for query demand.

**Three checks.** Can a crawler fetch it? Is it indexed? Does it rank for the query it targets?

**Three metrics.** Indexed coverage per section, qualified organic sessions, demand coverage per cluster.

**Three failure modes.** A noindex or robots accident; a template that renders empty; a facet family that floods the crawl.

**Three artefacts.** URL inventory, template register, change log.

## 104.2 Answer-engine card

**Purpose.** Make passages extractable and answers usable at the moment of need.

**Three checks.** Does the first sentence answer the question? Is the passage self-contained? Is there one question per heading?

**Three metrics.** Share of target queries with a snippet, share where a competitor owns it, click-through rate after the snippet.

**Three failure modes.** The buried answer; two competing answers on one page; a format that mismatches intent.

**Three artefacts.** Brief with an answer field, query-to-page map, snippet sample with dates.

## 104.3 Generative-engine card

**Purpose.** Be retrievable, extractable and attributable in synthesised answers.

**Three checks.** Is the page retrieved for the prompt set? Is the cited passage accurate? Is the citation to the page you intend?

**Three metrics.** Presence share per engine, accurate representation share, competitor share on the same panel.

**Three failure modes.** Non-determinism treated as measurement; a panel edited between cycles; a citation mapped to a tracking URL.

**Three artefacts.** Panel file with versions, capture record with screenshots, per-engine report with diagnosis.

## 104.4 Measurement card

**Purpose.** Turn observations into decisions without overclaiming.

**Three checks.** Is there a baseline with a date? Is there a comparison period? Is there a control set?

**Three metrics.** Qualified conversion rate, revenue per organic session, presence share with its noise band.

**Three failure modes.** A dashboard with no control; a metric without a definition; an attribution model left unstated.

**Three artefacts.** Definitions sheet (`docs/95`), pre-registration, monthly report with a decision.

## 104.5 Operations card

**Purpose.** Keep thousands of pages consistent without page-by-page work.

**Three checks.** Is the rule written? Is it encoded in a template? Has it been verified in a crawl?

**Three metrics.** Bloat ratio, time to publish, review overdue share.

**Three failure modes.** A rule that exists only in a document; an unowned decision; a change with no entry in the log.

**Three artefacts.** Decision records, instrument pack, operating calendar.

## 104.6 Content card

**Purpose.** Publish pages that answer real demand and survive scrutiny.

**Three checks.** Is the target question real? Is the answer in the first two sentences? Is every specific claim sourced?

**Three metrics.** Qualified sessions per cluster, conversion rate by intent, share of pages past review date.

**Three failure modes.** Unsourced specifics; three pages answering one question; a refresh with no before record.

**Three artefacts.** Brief with evidence and non-goals, refresh queue ranked by revenue, review gate record.

## 104.7 The card that crosses all six

**Purpose.** Decide where to start when everything looks broken.

**Three checks.** Is the page fetchable and rendered? Is it indexed? Only then ask whether it ranks or is quoted.

**One metric.** The failing stage, named in one sentence.

**Three failure modes.** Recommending content for an access problem; recommending a migration for a content problem; recommending both at once.

**One artefact.** A diagnosis with the stage, the evidence and the next check.

## 104.8 How to use the cards

1. Read the card for the discipline that owns the symptom, not the discipline you work in.
2. Run the three checks in order; stop at the first failure.
3. Record the result with a date.
4. Change one thing; re-run the same three checks.
