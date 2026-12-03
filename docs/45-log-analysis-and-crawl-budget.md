# 45. Log-file analysis and crawl-budget engineering

**Scope.** Server logs are the only complete record of what crawlers actually requested. Search Console samples and aggregates; logs do not. This chapter covers what to measure, how to verify bot identity, and how to spend crawl capacity deliberately.

## 45.1 What logs answer that Search Console cannot

- Exact request counts and bytes served, split by bot, URL pattern and hour.
- Crawl frequency per directory and per template, not per property.
- Whether a crawler fetched CSS and JavaScript, and what status those subrequests returned.
- How the host responded to pressure: 429 and 503 rates, retry behaviour and recovery time.
- Discovery latency: time from a link being published to the first fetch.
- The long tail that reports never show, including URLs that are fetched and never indexed.

Caveat: logs only contain requests that reach your origin. If a CDN, WAF or edge rule answers first, log at that layer instead. [CONFIRMED as an operational fact]

## 45.2 Verifying crawler identity

Never trust User-Agent alone.

- Verify by reverse DNS, then forward-confirm the result, or check against published IP ranges (Google publishes googlebot.json, Bing publishes bingbot.json). [CONFIRMED: vendor documentation]
- Google crawls with a family of tokens, not one: Googlebot, Googlebot-Image, Googlebot-Video, Googlebot-News, AdsBot, and GoogleOther variants. User-triggered tools can fetch from ordinary user IPs. [CONFIRMED: Google crawler documentation]
- OpenAI documents GPTBot, OAI-SearchBot and ChatGPT-User; Anthropic documents ClaudeBot, Claude-User and Claude-SearchBot; Perplexity documents PerplexityBot and Perplexity-User. [STRONG: vendor documentation, December 2026]
- Blocking by user agent alone either lets spoofers through or blocks genuine crawlers when strings change. Verify, then decide.

## 45.3 The crawl capacity model

A workable approximation:

capacity = requests per second the origin tolerates x seconds of crawl, adjusted by response time and error rate.

Documented behaviour that matters:

- Crawl rate adapts to host response speed. Faster responses tend to increase crawl rate; slow responses throttle it. [CONFIRMED: Google documentation on crawl rate]
- 5xx responses cause backoff and can persist for hours to days. 429 signals explicit pressure. [CONFIRMED: Google documentation on HTTP status codes]
- Soft 404s consume fetches for URLs that will never be indexed. [CONFIRMED]

Consequence: a single deploy that returns 500s across a large section can cost days of crawl capacity. Treat error-rate spikes as an SEO incident, not only an infrastructure incident.

## 45.4 A log dashboard worth having

| Metric | Definition | Alert threshold |
|---|---|---|
| Crawl share by bot | Requests per verified bot over total | Shift greater than 30 percent week over week |
| Status mix | Share of 2xx, 3xx, 4xx, 5xx per section | 5xx above 0.5 percent of crawler requests |
| Bytes per indexable URL | Average response size for 200 responses | Above template budget |
| Discovery latency | Median hours from link addition to first fetch | Above 72 hours for priority pages |
| Repeated fetches | Requests per URL per week | High and flat for stable URLs |
| Render subrequests | Share of CSS and JS requests returning 200 | Any 4xx or 5xx on critical files |

## 45.5 Prioritisation levers

1. Fix access first. Blocked CSS, blocked JavaScript and 5xx errors stop everything else from mattering.
2. Remove waste. Parameter URLs, session identifiers, calendar widgets and infinite scroll variants consume capacity without contributing indexable pages.
3. Segment sitemaps by type and by freshness. Keep product, article and media sitemaps separate so failures are visible and diagnosable.
4. Use lastmod honestly. A sitemap that claims everything changed today loses credibility with crawlers. [STRONG]
5. Improve internal link priority. Crawlers follow importance as expressed by links; orphaned sections are fetched late or never.
6. Reduce page cost. Less JavaScript to render means more pages fetched per unit of capacity.

## 45.6 Worked example

Illustrative arithmetic, not a benchmark:

- 4 million URLs, of which 1.2 million are faceted parameter combinations nobody links to.
- Average response 450 ms, 600 KB HTML plus 1.4 MB of scripts.
- Crawler fetches 250,000 requests per day at the current rate.

Removing the faceted set changes the population to 2.8 million URLs, roughly 40 percent smaller. Fixing the script weight reduces render cost per page. Together these change how much of the site is re-crawled per week. The arithmetic determines the plan; do not quote industry averages as if they were your numbers.

## 45.7 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| New pages fetched late | Weak internal links, low crawl share | Discovery latency by section |
| High fetches, low indexation | Soft 404s, thin pages, parameter waste | Status mix and repeated fetches |
| Crawl drop after release | 5xx or 429 from a bad deploy | Error rate by hour against release time |
| Content never rendered | Blocked scripts or render timeouts | Render subrequests in logs |
| Sitemap ignored | Stale or false lastmod, no internal links | lastmod accuracy and link depth |
| Capacity spent on dead URLs | Redirect chains, expired products | 3xx and 4xx volume by section |
