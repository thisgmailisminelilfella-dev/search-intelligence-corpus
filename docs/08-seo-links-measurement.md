# Part II — SEO (7 of 8)

## Links, authority, measurement and updates

---

## 2.15 Links and digital PR

### 2.15.1 What links do

Links serve as votes of confidence, discovery paths and context. Google documents link analysis and PageRank as ranking systems. The practical model: a link transfers some ability to rank, modulated by the linking page's strength, relevance, placement and attributes; anchor text provides context; topically relevant, editorially governed sources are worth more than irrelevant or paid placements; and link patterns matter because sudden unnatural acquisition is detectable.

### 2.15.2 Link attribute semantics

| Attribute | Effect |
|---|---|
| None | Followed; may pass signals |
| rel=nofollow | Hint that the link is not endorsed; treated as a hint for crawling and indexing |
| rel=sponsored | Paid or compensated link; disclosure required |
| rel=ugc | User-generated content |
| rel=noopener | Security, not SEO |

Since 2019 nofollow is a hint rather than a directive for Google. That does not make link schemes safe; it makes outcomes less predictable.

### 2.15.3 Digital PR that earns links

1. Find a newsworthy angle rooted in original data, expertise or a strong opinion.
2. Produce the asset: original research, survey, benchmark, index, visualisation, tool.
3. Package it for journalists: headline finding, methodology note, quotable statistic, charts, expert contact.
4. Distribute deliberately: beat reporters, industry newsletters, relevant communities.
5. Measure placements, referring domains, authority of placements, referral traffic, brand mentions and downstream rankings.

What does not work durably: mass guest posting on low-quality sites, paid link networks, private blog networks, link exchanges at scale, comment spam, directory spam. These violate spam policies and create fragility.

### 2.15.4 Link analysis procedure

1. Export backlinks from at least two independent indexes; reconcile.
2. Segment by relevance, authority, placement, anchor text, attribute and target page.
3. Identify toxic patterns: irrelevant niches, foreign-language farms, exact-match anchors at scale, sudden spikes.
4. Compare with competitors: referring-domain counts, diversity, topical distribution.
5. Prioritise acquisition by relevance and editorial plausibility, not raw authority scores.
6. Disavow only clear, manual-action-level toxicity; aggressive disavowal can harm.

---

## 2.16 Measurement

### 2.16.1 Search Console capabilities and limits

| Report | Shows | Limits |
|---|---|---|
| Performance | Queries, pages, countries, devices, appearance | Sampled; rare queries anonymised; 16-month window |
| Page indexing | Index status by reason | Delayed; sampled lists |
| Sitemaps | Submitted versus indexed | Not a ranking diagnostic |
| Core Web Vitals | Field data by URL group | Coverage gaps |
| Crawl stats | Requests, response codes, file types | Host level only |
| URL Inspection | Per-URL status, canonical, render | One URL at a time |
| Links | Top linking sites and pages | Incomplete sample |
| Manual actions | Penalties | Manual actions only |

Performance data reports impressions and clicks in Google Search and includes AI Overviews and AI Mode impressions in the aggregate. You cannot separate AI-feature impressions in the standard report; Google provides a separate generative AI performance report for that purpose.

### 2.16.2 Analytics integrity checklist

- Tagging present on all templates.
- Consent mode configured; rejection suppresses data.
- Bot filtering enabled.
- Cross-domain and subdomain tracking configured.
- Internal search and campaign parameters excluded from organic landing reports.
- Time zone and currency consistent.
- No duplicate tags or iframe double-counting.

### 2.16.3 KPI hierarchy

| Level | Metrics | Use |
|---|---|---|
| Business | Revenue, pipeline, qualified leads, CAC, LTV | Board reporting |
| Outcome | Organic conversions, assisted conversions, revenue per session | Channel accountability |
| Visibility | Impressions, ranking distribution, share of voice, AI citations | Leading indicators |
| Engagement | CTR, scroll depth, engaged time | Diagnostic |
| Technical | Indexed ratio, crawl health, CWV pass rate, error rate | Health monitoring |

Never report only visibility. Rankings are not outcomes.

### 2.16.4 Attribution reality

- Last-click under-credits upper-funnel content.
- Dark traffic inflates direct.
- Cross-device journeys break user-level attribution.
- Privacy regulation reduces signal.
- AI answers frequently produce zero-click outcomes; brand lift and search demand are better measures.

Triangulate: incrementality tests with geo holdouts, marketing-mix modelling for large budgets, and self-reported attribution as a qualitative overlay.
