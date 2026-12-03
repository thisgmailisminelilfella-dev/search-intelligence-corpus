# 103. Appendix J: sample plans for five situations

**Scope.** Five starting positions, each with a first 30 days and a quarter plan. The plans are illustrative and assume one to three people; adapt the order, not only the dates.

## 103.1 Situation A: no baseline, no data

**Symptoms.** Nobody knows coverage, rankings or presence. Work starts after a decline.

**First 30 days.** Capture the baseline from `docs/68`: crawl inventory, indexed counts per section, a 100-query ranking sample, a 50-prompt panel, field vitals, 28 days of logs.

**Quarter.** Fix one template's rendering and canonical rule. Do not publish content until access is established. Write one decision record for the canonical rule.

## 103.2 Situation B: a sudden decline after a release

**Symptoms.** A sharp fall within days, with a deploy in the window.

**First 30 days.** Classify and preserve evidence from `docs/87`. Fetch the affected templates. Check robots, status codes and render parity. Revert the release if the fault is reproducible; otherwise fix forward and confirm crawl.

**Quarter.** Add pre-release crawl and render checks, a robots diff and an error alarm. Write the post-incident review within two weeks of stability.

## 103.3 Situation C: large catalogue, thin pages

**Symptoms.** Hundreds of thousands of URLs indexed, low revenue per session, crawl concentrated on filters.

**First 30 days.** Measure the bloat ratio and the facet families from `docs/46` and `docs/91`. Write a facet rule set: index, canonicalise, block. Apply it in one template and confirm in a crawl.

**Quarter.** Self-canonicalise variants with demand, retire or consolidate thin pages, and measure revenue per session before and after. Keep one template unchanged as a control.

## 103.4 Situation D: content programme with no answer traction

**Symptoms.** Pages rank, are not quoted, and sessions do not convert.

**First 30 days.** Build a 100-prompt panel and run it three times. Diagnose the three states per prompt. Rewrite the opening passage on the ten pages with the highest revenue proximity, one change per page, dated.

**Quarter.** Pre-register one test with a control set from `docs/76`. Fix pricing units and comparison criteria, which are the most common causes of wrong answers. Re-run the panel; keep the negative results.

## 103.5 Situation E: multi-market launch

**Symptoms.** Two markets live, the rest planned, no owner per market.

**First 30 days.** Write the market register from `docs/92`. Confirm the architecture and URL pattern. Check geo-redirect behaviour by fetching each market from outside it. Validate hreflang in both directions.

**Quarter.** Localise the ten commercial pages for one market with a named reviewer. Freeze the panel per language. Measure for eight to twelve weeks before the next market.

## 103.6 What all five plans share

| Element | Why it is in every plan |
|---|---|
| A baseline with a date | Without it, no later comparison |
| One or two changes per quarter | Attribution requires few changes |
| A control set | Without it, platform effects are mistaken for work |
| A named owner and a review date | Unowned work does not ship |
| A change log with measured results | The only institutional memory |
| An explicit non-goal | Prevents scope from doubling |

## 103.7 Diagnostic table

| Situation | Wrong first move | Right first move |
|---|---|---|
| No baseline | Buying a tool | Capture the baseline |
| Sudden decline | Rewriting content | Fetch the affected templates |
| Thin catalogue | Publishing guides | Apply a facet rule |
| No answer traction | Writing new pages | Fix passage structure |
| Multi-market | Translating everything | Write the market register |
