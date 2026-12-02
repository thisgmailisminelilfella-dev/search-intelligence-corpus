# Part II — SEO (5 of 8)

## Technical performance and Core Web Vitals

---

## 2.10 Core Web Vitals, precisely

### 2.10.1 The metrics

| Metric | Measures | Good | Poor | Percentile |
|---|---|---|---|---|
| Largest Contentful Paint | Loading: largest visible element renders | 2.5 s or less | Over 4.0 s | 75th |
| Interaction to Next Paint | Responsiveness across the page lifecycle | 200 ms or less | Over 500 ms | 75th |
| Cumulative Layout Shift | Visual stability | 0.1 or less | Over 0.25 | 75th |

First Input Delay was retired and replaced by INP; support for FID ended on 9 September 2024. Any template still listing FID is out of date.

Assessment uses field data at the 75th percentile: a page passes when 75 percent of real-user views meet the good threshold. Lab data from Lighthouse is diagnostic, not the ranking input.

### 2.10.2 What page experience does and does not do

Google describes page experience as aligning with what core ranking systems seek to reward. Core Web Vitals are used by ranking systems, but they behave as a tiebreaker-class signal rather than a dominant one. Content relevance and quality dominate. A fast page with thin content does not outrank a slow page with excellent content.

The commercial argument for performance is stronger than the ranking argument: speed affects conversion, bounce, crawl rate and infrastructure cost.

### 2.10.3 LCP procedure

1. Identify the LCP element per template with field data and lab traces.
2. Classify the bottleneck: server time, resource load delay, resource load time, render delay.
3. Server time: caching, response time, database queries, redirects, TLS.
4. Load delay: preload the LCP image or font; remove lazy-loading above the fold; cut render-blocking CSS and JS.
5. Load time: compress and size images, use responsive sources, serve from a CDN.
6. Render delay: server-render the LCP element; reduce main-thread work; defer non-critical JS.
7. Verify with field data over 28 days. Lab wins that do not move field data did not help users.

### 2.10.4 INP procedure

INP is about long tasks and event handling.

1. Find the worst interactions from real-user monitoring.
2. Break long tasks above 50 ms using scheduler yielding or chunking.
3. Reduce main-thread work: third-party scripts, hydration, large DOM, expensive layout.
4. Optimise handlers: debounce, avoid synchronous layout reads, use passive listeners.
5. Defer non-critical JS; load third parties after interaction or on idle.
6. Audit hydration strategy at framework level.
7. Re-measure segmented by device class.

### 2.10.5 CLS procedure

1. Set explicit dimensions or aspect ratios on images, video, iframes and ads.
2. Reserve space for dynamic content: cookie banners, embeds, personalisation.
3. Avoid inserting content above existing content.
4. Use font-display swap with matched fallback metrics.
5. Animate with transform and opacity, not layout properties.
6. Measure in the field; lab CLS often misses late-loading ads.

### 2.10.6 Performance budget

| Item | Budget |
|---|---|
| HTML document | Under 100 KB compressed |
| Critical CSS | Under 50 KB |
| Initial JS | Under 170 KB compressed |
| LCP image | Under 200 KB |
| Fonts | Two families, four weights maximum, subset |
| Third-party scripts | Five maximum, each justified and async |
| TTFB at p75 | Under 800 ms |

Budgets are enforced in CI, not in documents. A budget that is not tested is a wish.

---

## 2.11 Crawl and infrastructure health

### 2.11.1 The checks that catch most outages

- Origin response time by template.
- 5xx rate by template and by deployment.
- Redirect chains introduced by releases.
- `robots.txt` and `.htaccess`/edge rules diffed on deploy.
- TLS certificate expiry monitoring.
- CDN cache hit ratio for HTML and assets.
- DNS TTL and failover behaviour.

### 2.11.2 Release checklist for SEO

1. Crawl the staging environment and diff against production.
2. Confirm status codes, canonicals, robots meta, hreflang and structured data.
3. Confirm internal links resolve to 200.
4. Confirm no `noindex` on production templates.
5. Compare rendered HTML to raw HTML.
6. Run the performance budget.
7. Verify analytics and consent behaviour.
8. Monitor logs and index coverage for 72 hours after release.

### 2.11.3 The most expensive technical failures

| Failure | Why it is expensive | Detection |
|---|---|---|
| Accidental sitewide noindex | Removes the site from results | Index status, `site:` check |
| robots.txt blocking assets | Breaks rendering | URL Inspection, render test |
| Redirect chain on primary navigation | Wastes equity, slows crawl | Crawl diff |
| Canonical pointing to staging | Deindexes production | Canonical audit |
| WAF blocking verified bots | Crawl collapse | Logs by verified IP |
| JavaScript error on product template | Empty renders | Rendered-HTML sampling |

Every one of these is preventable with a release checklist and a post-deploy monitor. None requires advanced SEO knowledge; all require operational discipline.
