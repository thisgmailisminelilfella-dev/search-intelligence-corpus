# 49. Site migrations and replatforming

**Scope.** Migrations are the highest-risk routine SEO operation. This chapter gives a staged procedure that keeps discovery, ranking and measurement intact.

## 49.1 What can break

| Layer | Failure | Consequence |
|---|---|---|
| URLs | Different paths, no redirects | Loss of ranking for every unmapped URL |
| Structure | Different internal linking model | Crawl priorities invert |
| Rendering | Client-side only where previously server-rendered | Content not visible to many crawlers |
| Metadata | Missing titles, canonicals, hreflang | Duplicate consolidation and mis-targeting |
| Analytics | Tag change without parity | Measurement blind spot exactly when needed |

## 49.2 The inventory stage

Before any code moves, build three artefacts:

1. **URL inventory.** Every URL that received at least one click, impression or link in the last 12 months, with status, title, canonical and template.
2. **Traffic and link value per URL.** Rank URLs by clicks and by referring domains. This ordering determines redirect priority and review order after launch.
3. **Redirect map.** One-to-one mapping where possible; nearest intent match otherwise. Never point bulk URLs at the home page. [CONFIRMED: home-page redirects are treated as soft 404s]

## 49.3 Pre-launch checks

- Staging environment blocked from indexing, with authentication or robots rules verified.
- Redirects tested in staging for status code, destination and chain depth.
- Canonical tags set on the new templates.
- Sitemaps generated for the new URL set, old sitemaps retained until redirects are live.
- hreflang clusters rebuilt for the new URL patterns.
- Structured data validated against the new templates.
- Analytics, tag manager and search console verification migrated, with both properties live during the transition.
- Logging enabled from day one.

## 49.4 Launch sequence

1. Deploy redirects and new site in the same release. A window where old URLs 404 and new URLs exist creates an avoidable incident.
2. Verify server responses immediately: sample the 100 highest-value URLs, confirm 301 and correct destination.
3. Submit new sitemaps; keep old sitemaps serving for at least 90 days.
4. Confirm robots rules on the new host and remove any staging blocks.
5. Watch error rates and crawl share per host for the first 72 hours.
6. Keep the old platform serving redirects for at least a year, not a week.

## 49.5 First 90 days

Week 1: status codes, crawl volume, index comparison, error spikes.
Weeks 2 to 4: index coverage parity, ranking comparison for the top 500 queries, structured-data errors, Core Web Vitals field data.
Weeks 5 to 8: traffic and conversion comparison against the same period last year, not just week over week.
Weeks 9 to 13: residual 404s, redirect chains, broken internal links, and the decision to retire the old platform redirect layer.

## 49.6 The comparison method

- Compare like with like: same date range, seasonality adjusted, and only URLs that existed in both periods.
- Separate migration effect from demand change: track branded queries and the site as a whole against a control set (a section you did not move).
- Use both ranking and click data; rankings stabilise before clicks in most migrations. [STRONG]

## 49.7 Common mistakes

- Redirecting to the home page at scale.
- Redirect chains of three or more hops that lose the signal and the user.
- Changing URL structure and content at the same time as the platform; the diagnosis becomes impossible.
- Dropping hreflang because the new CMS does not support it.
- Forgetting the CDN and edge rules; redirects that never reach origin.
- Removing the old sitemap before the new index is established.
- Switching analytics tags without overlap, losing the baseline.

## 49.8 Rollback plan

Define rollback before launch: who decides, what triggers it, what state the old platform must be kept in, and how long that costs. A migration without a rollback plan is a bet, not a project.

Triggers worth pre-agreeing: indexable pages down more than 30 percent after 14 days; error rate above 1 percent on crawled URLs; traffic down more than 15 percent against the seasonal baseline after 30 days; one or more business-critical templates losing all ranking.

## 49.9 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Rankings lost across the board | Redirects missing or wrong destination | Status of top URLs |
| Traffic down, index stable | Rendering or content change | Rendered HTML on new templates |
| Duplicate consolidation to wrong URL | Canonical or hreflang not migrated | Canonical tags per template |
| Clicks down, rankings stable | Titles and snippets changed | SERP appearance for top queries |
| Crawl collapse | robots or CDN blocking | Log status mix and robots fetch |
| Conversions down only | Checkout or form change | Funnel steps versus baseline |
