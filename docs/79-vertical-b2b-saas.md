# 79. Vertical playbook: B2B software

**Scope.** First in a series of vertical playbooks. Software businesses have a distinctive demand shape: few searchers per deal, long cycles, and documentation that often outperforms marketing. The generic advice in this corpus mostly applies; this chapter covers what changes.

## 79.1 The demand shape

| Property | Software | Consequence |
|---|---|---|
| Search volume | Low per term, high intent per searcher | Traffic is a poor objective |
| Cycle length | Weeks to months | Attribution needs multi-touch |
| Research pattern | Multiple people per purchase | Content for evaluators, not one buyer |
| Documentation demand | High and specific | Docs are a primary acquisition surface |
| Integration demand | Long-tail, high intent | The largest structured opportunity |
| Trust requirement | High | Evidence and security pages matter |

Optimise for qualified trials or demos, not sessions. A programme reporting sessions in this vertical will be measuring noise.

## 79.2 The four surfaces that earn demand

1. **Documentation.** The highest-intent surface after pricing. It answers the questions users have immediately before and after signing up.
2. **Comparison and alternatives pages.** Evaluators search for alternatives by name. These pages must be honest, dated and specific about criteria.
3. **Pricing and packaging.** Almost always the highest-intent page and the most under-maintained. Keep it current, crawlable and structured.
4. **Integrations and templates.** The long tail of task-specific demand: how to do X with tool Y.

## 79.3 The template and index traps

| Trap | Symptom | Fix |
|---|---|---|
| Documentation behind a login | Docs never indexed | Public docs, gated extras separately |
| Help centre with noindex | Support answers invisible | Index public answers, gate private ones |
| Client-rendered app shell | Empty pages for crawlers | Server-render marketing and docs |
| Parameter-based docs versions | Thousands of near-duplicates | Canonical to the current version |
| Changelog noise | Crawl spent on low-value pages | Keep the current release indexable, archive the rest |

[CONFIRMED: noindex excludes a page from search results; a noindexed help centre cannot be found through search]

## 79.4 Programmatic pages, with guardrails

Template-generated pages for integrations, comparisons and use cases can earn large long-tail demand. The failures are predictable:

- Pages generated with no unique data: just a template with the name swapped.
- Pages generated for combinations nobody searches.
- Pages that duplicate an existing page for the same query.
- Pages that go stale when the integration or use case changes.

Guardrails: generate only combinations with demonstrated demand, include real data per page (setup steps, limits, pricing, support notes), assign an owner and a review interval, and canonicalise or remove the rest.

## 79.5 What assistants get asked about software

| Question shape | Who answers it well |
|---|---|
| Does X integrate with Y | Documentation with a clear compatibility table |
| How much does X cost for a team of ten | Pricing page with a stated unit and billing period |
| X versus Y for a specific use case | Comparison page with criteria and a conditional verdict |
| How do I do Z in X | Documentation with numbered steps and version |
| Is X suitable for regulated industry | Trust page with certifications and dates |

Software answers are frequently wrong because pricing pages hide the unit, documentation hides the version, and comparison pages hide the criteria. Fixing those three raises accuracy more than writing new pages.

## 79.6 Measurement

- Qualified sessions: visitors who reach pricing, documentation or a signup form.
- Trials started and activated, by source page where possible.
- Demo requests, with the page that preceded them.
- Pipeline and closed revenue attributable to organic, with the model stated.
- Support deflection from documentation, if tracked.

Do not report keyword rankings as the objective. In this vertical, a ranking on a definitional term is often worth nothing.

## 79.7 Common mistakes

| Mistake | Why it hurts | Alternative |
|---|---|---|
| Blog posts targeting high-volume generic terms | Traffic, no qualification | Documentation and comparison pages |
| Comparison pages with no criteria | Not credible, not citable | Criteria table and dated sources |
| Pricing page with no unit | Assistants quote wrong prices | State unit, period and currency |
| Gating all documentation | No indexable surface | Gate only advanced material |
| Ignoring integrations demand | The largest opportunity | Structured pages with real data |

## 79.8 A 90-day skeleton

1. Weeks 1 to 2: access and index audit of documentation and pricing; baseline panel.
2. Weeks 3 to 6: fix rendering, gating and canonical rules; make pricing and docs indexable.
3. Weeks 7 to 10: rewrite comparison and pricing pages with criteria, units and dates.
4. Weeks 11 to 13: launch the top ten integration pages with real setup data; re-run the panel.

## 79.9 A worked example

Illustrative, invented: a software company with 4,000 pages found 1,100 help articles noindexed, pricing with no unit stated, and 60 integration pages with no compatibility data. After making public help articles indexable, stating the unit and billing period, and adding compatibility tables to the top ten integrations, qualified sessions from organic rose by a third over one quarter, while total sessions rose by a tenth.

The numbers are placeholders. The pattern is the finding: qualification improved because the pages answered the question the evaluator was asking.

## 79.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Traffic, no trials | Definitional intent | Page-to-intent mapping |
| Pricing page ranks, quotes are wrong | No unit or currency stated | Pricing page structure |
| Documentation not indexed | noindex or login | Robots and auth |
| Assistants recommend a competitor for integration questions | No compatibility data | Integration pages |
| Trials start, activation is low | Docs do not match the product | Onboarding docs review |
