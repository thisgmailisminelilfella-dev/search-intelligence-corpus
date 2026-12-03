# 74. Log pipeline: build and operate

**Scope.** Server logs are the only complete record of what engines actually requested. Most teams have the data and no pipeline. This chapter specifies a small pipeline that answers five questions reliably.

## 74.1 The five questions logs answer

1. Which bots request our pages, and are they who they claim to be?
2. Which sections do they spend their requests on, and which do they ignore?
3. What response codes do they receive, and where do they fail?
4. How long does a new URL take to be discovered, crawled and re-crawled?
5. Did a change alter crawl behaviour, and when?

If a dashboard does not answer one of these, it is a vanity chart. Five questions keep the pipeline small enough to maintain.

## 74.2 Pipeline stages

| Stage | Input | Output | Owner |
|---|---|---|---|
| Collect | Web server or CDN logs | Raw files, 28 to 90 days | Engineering |
| Rotate | Raw files | Compressed archive, dated | Engineering |
| Parse | Raw files | One row per request with normalised fields | Engineering |
| Verify | Parsed rows | Verified bot flag per row | Engineering |
| Aggregate | Verified rows | Daily tables per bot per section | Search lead |
| Report | Aggregates | One page with five answers | Search lead |

Keep the pipeline to these stages. A pipeline with a machine-learning anomaly detector and no bot verification answers nothing.

## 74.3 Bot verification

A user agent string is a claim, not an identity. Any client can send a string that says it is a search engine's crawler.

Verification procedure, in order:

1. **Reverse DNS lookup** on the client IP. Confirm the hostname belongs to the operator's documented domain.
2. **Forward-confirmed reverse DNS.** Resolve the hostname back to the same IP. This prevents forged reverse records.
3. **Published ranges.** Where the operator publishes address ranges, check membership. Treat the ranges as the strongest signal.
4. **Consistency.** Check that the claimed user agent matches the network operator. A Googlebot claim from an unrelated network is not Googlebot.

[CONFIRMED: engine documentation instructs site owners to verify crawler identity by reverse DNS and published ranges; the exact verification wording differs per engine]

Then classify remaining traffic as unverified, and report it separately. Unverified requests may be scrapers, monitoring tools, or legitimate but undocumented clients. They are not crawl budget.

## 74.4 Fields worth normalising

| Field | Notes |
|---|---|
| Timestamp in UTC | Local time zones ruin comparison across regions |
| Method and path | Strip query strings for the section aggregate, keep them for the facet analysis |
| Status code | Separate 2xx, 3xx, 4xx, 5xx |
| Response bytes | Detects accidental heavy pages served to bots |
| Verified bot | The flag computed above |
| Section | A mapping from path pattern to section, maintained in one file |
| Asset or page | Pages only for crawl analysis; assets inflate counts |

## 74.5 Aggregates that answer the questions

- Requests per verified bot per section per day.
- Status code mix per bot per section.
- Share of requests to non-indexable URLs: canonicalised, redirected, noindex, parameter variants.
- Discovery latency: days from first internal link to first crawl, per section.
- Re-crawl interval: median days between crawls for a fixed sample of URLs.

A high request count with a high share of non-indexable URLs is the most common finding. The crawler is spending capacity confirming that thousands of URLs should not be indexed.

## 74.6 What crawl budget means in practice

It is a rate limit, not a quota you can spend on demand. Engines decide how much to crawl based on site health, response speed and how much the site changes.

What you can influence:

- reduce non-indexable URLs reachable by crawl;
- keep response times low and error rates near zero;
- keep important pages linked and stable;
- publish honest last-modified dates and sitemaps.

What you cannot influence reliably: the absolute number of requests, the timing of a re-crawl after an error, and the scheduling order. [STRONG]

## 74.7 Interpreting anomalies

| Pattern | Likely meaning | Action |
|---|---|---|
| Requests collapse after a release | Server errors or robots blocking | Check status codes and robots diff |
| Requests spike to one section | New internal links or sitemap entries | Confirm the section is indexable |
| Crawl stops for weeks | Site-wide errors or manual action | Check coverage and messages |
| Crawl concentrated on facets | Parameter variants reachable | Apply canonical and robots rules |
| Verified bot share falls, unverified rises | Scraping increase | Do not change crawl strategy on this alone |

## 74.8 Retention, privacy and scrutiny

- Retain raw logs for 90 days, aggregates for 13 months. Longer raw retention rarely changes a decision.
- Pseudonymise client IPs after the verification step; the verification needs the full address, the reports do not.
- Never join log data to personal data. The privacy risk is large and the analytical gain is negligible.
- Write down who can query the logs, and why.

## 74.9 Report template

One page per month: verified bot volume per bot, top ten sections by request, non-indexable share, error rate, discovery latency for new sections, and any change in behaviour with the release that preceded it.

## 74.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Huge crawl, no index change | Non-indexable URLs or unverified traffic | Non-indexable share and verification |
| New section never crawled | Not linked, blocked, or in no sitemap | Internal links and robots |
| Crawl rate falls after a release | Errors, redirects or slower responses | Status codes and latency |
| Two bots behave identically | Verification is not working | Reverse DNS results |
| Reports disputed by engineering | Unverified traffic counted as crawl | Verification flag |
