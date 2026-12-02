# Part II — SEO (1 of 6)

## Strategy, the pipeline and crawling

SEO is the practice of improving a site's eligibility for, and position in, organic search results in order to produce business outcomes. It is a subset of digital marketing with an unusual property: most of its inputs are controlled by a third party that publishes only part of its rulebook. Competence therefore requires a firm grasp of documented mechanics and disciplined inference where documentation stops.

Part II covers: strategy and the pipeline (this file); rendering; indexing and canonicalisation; architecture, URLs and on-page work; technical SEO, structured data and links; measurement, specialisms and scale.

---

## 2.1 What SEO actually is

### 2.1.1 Definition and scope

Three clauses carry weight:

- **Eligibility** — being crawlable, indexable and selectable at all. Most "SEO problems" in enterprise are eligibility problems, not ranking problems.
- **Position** — relative ordering for queries that matter. Position is a means, not an end.
- **Business outcomes** — revenue, leads, retention, cost reduction, brand preference. Rankings that do not connect to an outcome are a hobby.

### 2.1.2 The four failure classes

| Class | Description | Typical evidence |
|---|---|---|
| Eligibility failure | Page cannot appear (blocked, noindexed, erroring, duplicate-selected) | Index status report, logs, `site:` checks |
| Relevance failure | Page appears but not for the right queries | Query/page mismatch in Search Console |
| Quality/trust failure | Eligible and relevant but ranks poorly against stronger sources | SERP comparison, content audit |
| Presentation failure | Ranks but earns too few clicks or poor conversion | CTR by position, SERP feature analysis |

Each class has different remedies, costs and timelines. Misdiagnosis here is the most expensive error in the discipline.

### 2.1.3 SEO's real constraints

- **You do not control the ranking function.** You influence inputs.
- **You cannot buy position in organic results** (paid placement is labelled).
- **Effects are lagged and noisy.** Most changes need weeks to months and are confounded by seasonality, competitors and algorithm updates.
- **Diminishing returns are structural.** Moving from position 40 to 10 is usually cheap; 10 to 3 is expensive; 3 to 1 may be impossible for structural reasons (brand demand, entity strength).
- **Attribution is imperfect.** Dark traffic, AI answers and privacy restrictions break naive last-click models.

A professional states these constraints early. Promising "position 1 for X by date Y" signals inexperience or dishonesty.

### 2.1.4 Relationship to AEO and GEO

SEO earns rank; AEO earns extraction; GEO earns citation and grounding. They share crawl and index foundations and diverge at retrieval and presentation. A page can rank first and never be cited in an AI answer; a page can be cited and rank on page three. Treating these as one objective produces incoherent work. Part V resolves the conflicts.

---

## 2.2 The end-to-end pipeline

### 2.2.1 Google Search, step by step

1. **Discovery.** Googlebot finds URLs via links, sitemaps, redirects and prior crawl state.
2. **Crawling.** Googlebot fetches the URL, respecting `robots.txt`, recording status, headers and content.
3. **Parsing.** HTML is parsed; links, text, metadata and structured data are extracted.
4. **Rendering (conditional).** JavaScript-dependent pages are queued for the Web Rendering Service.
5. **Indexing.** Content is analysed, duplicate-clustered, canonicalised and stored with signals.
6. **Serving.** At query time, candidates are retrieved, scored, reranked and assembled into a SERP with features.
7. **Presentation.** Title links, snippets, breadcrumbs, sitelinks and rich results are generated.

What matters most:

- A page blocked at step 2 cannot be rescued by content quality.
- A page whose main content exists only after step 4 may be indexed late or wrongly.
- A near-duplicate at step 5 may never be selected.
- A poor title or snippet at step 7 loses clicks despite ranking.

### 2.2.2 Bing and other engines

Bing documents a similar pipeline with different emphasis: Bingbot crawling, index construction, its own ranking systems, and extra submission channels (IndexNow, URL Submission API). Bing powers Microsoft Copilot's web grounding and several partner surfaces, which makes Bing index health disproportionately important for AI visibility in Microsoft's ecosystem.

Other engines (Yandex, Baidu, Naver, Seznam, Brave) have their own crawlers, guidelines and regional weight. Multinational strategies must not assume Google's behaviour generalises.

---

## 2.3 Crawling in depth

### 2.3.1 robots.txt semantics

RFC 9309 defines the protocol. Key rules:

- Rules are grouped by `User-agent`; the most specific matching group applies.
- `Allow` and `Disallow` use prefix matching with `*` wildcards and `$` end-anchors.
- The **longest matching rule wins**; on a tie, `Allow` wins (Google's implementation).
- Crawlers fetch `/robots.txt` at the host root; subdomains and protocols are separate origins.
- A 5xx response may cause the crawler to pause; a 4xx (other than 429) is treated as allow-all.

Rules that prevent self-inflicted damage:

1. Never block CSS or JS if you rely on rendering.
2. Never block URLs you want indexed "to save crawl budget". Use `noindex` instead, but only on crawlable pages.
3. Do not combine `Disallow` and `noindex`: if the crawler cannot fetch the page, it cannot see the `noindex`.
4. Test changes in staging with a robots tester, then monitor the index status report for unintended exclusions.
5. Keep `Sitemap:` directives in `robots.txt` for discovery redundancy.

### 2.3.2 Crawl budget, formally

Crawl demand is driven by perceived importance, perceived freshness and inventory size. Crawl capacity is driven by host load, response health and duplicate content.

The practical equation: *useful crawl = total crawl × share of requests to indexable canonical URLs × share of those that are valuable*. Improving the second and third factors is usually cheaper than increasing the first.

### 2.3.3 Log-file analysis: a complete procedure

1. **Collect** 30–90 days of raw access logs: user agent, URL, status, bytes, response time, referrer.
2. **Normalise** into a table: timestamp, host, path, query, status, user agent, response_ms, bytes.
3. **Classify bots** by verified Googlebot reverse DNS or published IP ranges; user-agent strings alone are spoofable.
4. **Segment** by directory/template, status and bot type (search versus AI versus other).
5. **Quantify** requests per URL, unique URLs per day, status mix, response-time percentiles and crawl waste.
6. **Compare to inventory** by joining sitemap and internal-link data: crawled-but-not-linked and linked-but-never-crawled sets.
7. **Find anomalies**: high crawl on parameter URLs, repeated fetches of unchanged pages, crawl spikes after deployments, 5xx clusters by template.
8. **Act** with ticket-sized changes, each with expected effect and measurement plan.
9. **Re-measure** after 2–4 weeks with identical metrics.

| Finding | Likely cause | First action |
|---|---|---|
| 60%+ of requests are parameter URLs | Faceted navigation exposed to crawlers | Robots rules or `noindex` on low-value facets; canonicalise the rest |
| High 5xx rate on one template | Origin instability under load | Fix infrastructure; crawl recovers with health |
| New URLs crawled within hours, old ones rarely | Freshness bias plus weak internal linking to old content | Improve internal links and update genuinely |
| Crawl of `noindex` pages | Tag applied after crawl, or blocked resources | Ensure `noindex` is served with 200 and not blocked |
| Massive crawl of internal search results | Search pages indexable | Block with robots plus `noindex`; remove links |

### 2.3.4 Sitemaps at scale

- Generate sitemaps from the canonical URL set, not from the database.
- Segment by type (products, articles, images, video) so diagnostics are readable.
- Use `lastmod` only when it reflects substantive change.
- For very large sites, use an index and keep each child under limits.
- Monitor sitemap read errors and index coverage by segment.
