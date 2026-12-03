# 62. Diagnostic case bank

**Scope.** Twelve constructed diagnostic exercises. They are not client stories and contain no proprietary data; each is a plausible pattern assembled to train reasoning. Treat the numbers as illustrations of method, not as benchmarks.

## Case 1: traffic half, rankings intact

Evidence: positions stable for 200 tracked queries; clicks down 48 percent; impressions stable; branded search flat.

Diagnosis: the SERP changed, not the site. Likely added answer surfaces or changed result layout.

Action: verify presence in the answer surface; measure zero-click share; do not rebuild content that still ranks.

## Case 2: new section never indexes

Evidence: 400 URLs submitted, 3 percent indexed after 60 days; crawl requests to the section near zero; internal links only from one hub page.

Diagnosis: discovery failure. The section is nearly orphaned.

Action: link from the top 20 relevant pages; add to navigation; re-check in 14 days.

## Case 3: sudden drop after a release

Evidence: ranking loss within 24 hours of deploy; crawl requests returning 5xx for 6 hours; error rate normalised afterwards but rankings did not recover.

Diagnosis: crawl backoff after a server error burst.

Action: verify error resolution, request crawl via sitemaps and internal links, expect multi-week recovery. Add pre-deploy 5xx checks.

## Case 4: rankings up, revenue flat

Evidence: non-brand clicks up 35 percent; conversion rate down 30 percent; top new queries informational.

Diagnosis: wrong intent captured. The programme optimised for traffic.

Action: rebalance the map toward commercial clusters; measure qualified sessions, not sessions.

## Case 5: competitor cited, never you

Evidence: you are cited in 8 percent of panel prompts; a competitor in 61 percent; your page ranks first in classical search for the same questions.

Diagnosis: retrieval difference, likely extractability. Your ranking page buries the answer.

Action: restructure the passage; one question per heading; add summary table. Re-test the panel.

## Case 6: duplicate consolidation to the wrong page

Evidence: two near-identical pages, one canonicalised to the other, but the canonical target is the weaker page.

Diagnosis: canonical set by a template rule, not by content quality.

Action: consolidate to the stronger page with a 301 and merge content; fix the template rule.

## Case 7: Core Web Vitals regress after a redesign

Evidence: field LCP 2.1 s to 3.9 s on mobile only; new hero image; third-party chat widget loaded early.

Diagnosis: new render-blocking resources and a larger LCP element.

Action: defer the widget, resize and preload the hero, re-measure field data after 28 days.

## Case 8: migration loss confined to one template

Evidence: category pages lost 70 percent of clicks; product pages flat; redirects verified; category titles changed with the redesign.

Diagnosis: title and content change on the template, not the migration.

Action: restore the previous title and H1 pattern, then test changes one at a time.

## Case 9: sitemap ignored

Evidence: 2 million URLs in one sitemap, lastmod set to the current date for all; crawl share low.

Diagnosis: lastmod is not credible and the file is too large to diagnose.

Action: split by type, set honest lastmod, remove non-indexable URLs.

## Case 10: local pack absence

Evidence: no appearance for city plus service queries; listing hours differ from the site; two phone numbers in use.

Diagnosis: local data inconsistency.

Action: unify name, address, phone and hours across site, listing and markup; audit monthly.

## Case 11: content decay across an aging library

Evidence: 60 percent of pages older than three years; impressions down slowly across all clusters; no refresh queue.

Diagnosis: normal decay without maintenance.

Action: rank clusters by revenue, refresh the top 20 with current evidence, measure against control pages.

## Case 12: attribution dispute

Evidence: marketing claims a 40 percent lift after an AI visibility campaign; no control group; branded search rose 12 percent in the same period.

Diagnosis: no counterfactual. The claim cannot be separated from seasonality.

Action: define holdout markets; compare matched periods; report association, not causation.

## How to use the bank

1. Read the evidence first, then state a diagnosis before the action.
2. Name the failing stage: access, extraction, selection or measurement.
3. State what evidence would change the diagnosis.
4. Never copy a case as your own result.
