# Part VII — Tools and Technology Directory

## Capabilities, limits and selection logic

Tool capabilities and prices change; verify before purchase. This directory classifies tools by what they actually do, flags their data sources, and states the limits that matter.

---

## 16.1 Crawling and technical auditing

| Tool | Purpose | Data source | Limits |
|---|---|---|---|
| Screaming Frog | Desktop crawler, log analysis, custom extraction | Fetches pages directly | JS rendering limited; licence tiers by URL count |
| Sitebulb | Crawler with prioritised issue explanations | Direct fetch plus APIs | Desktop; learning curve |
| JetOctopus | Cloud crawler for large sites | Direct fetch, log ingestion | Enterprise pricing |
| Deepcrawl (Lumar) | Cloud crawling and monitoring | Direct fetch | Enterprise pricing |
| Botify | Log analysis and crawl orchestration | Logs plus fetch | Enterprise |
| Oncrawl | Cloud SEO data platform | Logs, fetch, analytics | Enterprise |
| Ahrefs Site Audit | Cloud crawl | Ahrefs crawler | Crawl frequency limits by plan |
| Semrush Site Audit | Cloud crawl | Semrush crawler | Page limits by plan |

**Selection logic:** desktop crawlers for projects under ~250k URLs; cloud crawlers when you need scheduling, log ingestion or multi-user access; log analysers when crawl behaviour itself is the question.

---

## 16.2 Keyword and demand research

| Tool | Strength | Weakness |
|---|---|---|
| Google Keyword Planner | First-party search volume ranges | Ranges; advertiser framing |
| Search Console | Actual queries and impressions | Only your own data |
| Ahrefs Keywords Explorer | Large database, SERP history | Modelled volumes |
| Semrush Keyword Magic | Broad database, intent labels | Modelled volumes |
| Moz Keyword Explorer | Priority scoring | Smaller index |
| AlsoAsked / AnswerThePublic | Question discovery | Visual, not quantitative |
| Glimpse | Trend normalisation | Paid add-on |

**Selection logic:** use first-party data (Search Console, site search, sales) for decisions; use third-party databases for discovery and relative comparison, never as precise truth.

---

## 16.3 Rank tracking and SERP data

| Tool | Notes |
|---|---|
| Semrush, Ahrefs, SE Ranking, AccuRanker | Daily tracking, feature detection, share of voice |
| DataForSEO, SerpApi | API access for custom pipelines |
| Google Search Console | Actual impressions and positions, sampled |

**Limits:** personalisation, location, device and feature changes affect measurements. Track a stable keyword set with fixed settings and report trends, not single-day values. Automated scraping of Google results may violate terms of service; use permitted APIs.

---

## 16.4 Backlinks

| Tool | Index size | Notes |
|---|---|---|
| Ahrefs | Large, frequently refreshed | Best for link velocity and anchors |
| Semrush | Large | Strong competitive views |
| Majestic | Historical, trust metrics | Useful for legacy profiles |
| Moz | Smaller | Domain authority is proprietary |
| Search Console Links | Google's sample | Incomplete but first-party |

**Limits:** every index is partial. Reconcile at least two sources before making disavow or outreach decisions.

---

## 16.5 Content, entities and AI visibility

| Category | Examples | What to verify |
|---|---|---|
| AI visibility tracking | Profound, Peec AI, Otterly, custom prompt panels | Prompt methodology, locale, sampling |
| Entity research | Wikidata, Google Knowledge Graph Search API, schema validators | Coverage and freshness |
| Content analysis | Clearscope, Surfer, MarketMuse | Whether recommendations are evidence-based or stylistic |
| Originality detection | Copyscape, Originality.ai | False positives on technical text |

**Warning:** AI visibility tools mostly sample prompts and parse answers. Their numbers are only as good as their prompt sets and cadence. Ask for the prompt list, the locale and the sampling method before trusting a dashboard.

---

## 16.6 Analytics and log processing

| Tool | Use |
|---|---|
| GA4, Adobe Analytics, Matomo, Plausible | Traffic and conversion measurement |
| BigQuery export | Raw event analysis |
| Logstash, GoAccess, custom Python | Log parsing |
| Looker Studio, Power BI, Metabase | Reporting |
| CrUX dashboard, PageSpeed Insights, WebPageTest | Performance field and lab data |

---

## 16.7 Automation and APIs

- **Search Console API** — query and page data, sitemap management, URL inspection.
- **Bing Webmaster API** — submissions, URL inspection, AI performance data where exposed.
- **IndexNow** — instant URL notification for participating engines.
- **PageSpeed Insights API** — lab and field performance.
- **Schema validators** — programmatic validation in CI.
- **LLM APIs** — classification, clustering, drafting with human review.

Automation should remove toil, not judgement. Any automated change to indexable content needs validation and a rollback path.

---

## 16.8 Building versus buying

Build when: the workflow is core to your advantage, you need proprietary joins, or vendor pricing scales badly with URLs.

Buy when: the data is expensive to obtain (backlinks, SERP history), the category changes fast, or the team lacks engineering capacity.

A pragmatic stack for a mid-sized site: Search Console plus one cloud crawler, one keyword database, one rank tracker, one backlink index, a log pipeline, a BI layer, and a small internal script library for joins and monitoring. That covers 90% of decisions.
