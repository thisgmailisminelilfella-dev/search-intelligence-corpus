# Part IV — GEO (4 of 6)

## Microsoft: Bing generative search and Copilot

---

## 7.1 Where Microsoft's answers come from

Microsoft's generative experiences — Copilot, AI-generated summaries in Bing, and partner integrations — ground on the Bing index. This makes Bing index health a prerequisite for visibility in Microsoft's AI surfaces, independent of Google performance.

Documented components:

- Bingbot crawls and indexes the web.
- Bing ranking systems select candidate pages.
- Copilot synthesises an answer with citations to sources.
- Bing Webmaster Tools exposes an AI Performance report.

---

## 7.2 The AI Performance report

Bing documents a report that shows how content is used in AI-generated answers across supported experiences. Reported metrics include:

| Metric | Meaning |
|---|---|
| Pages cited in AI answers | How often a URL is visibly cited |
| Average cited pages | Unique pages cited per day |
| Grounding queries | The key phrases used to retrieve the cited content |
| Page-level citation activity | Which URLs are cited most |
| Citation share | Share of citations for a grounding query belonging to your site |
| Intents and topics | Thematic grouping of grounding queries |

This is one of the few first-party datasets for generative visibility. Its limitations: it covers Microsoft surfaces only, labels for niche topics may be broad, and it reports citations rather than business outcomes.

---

## 7.3 Technical prerequisites

1. **Bingbot access.** Confirm no robots.txt or WAF block, and verify by IP.
2. **Index coverage.** Use Bing Webmaster Tools' index reports; Bing does not always mirror Google.
3. **Fast discovery.** Submit sitemaps and use IndexNow for near-instant notification of changes.
4. **Clean HTML.** Copilot's retrieval favours text that is available without heavy rendering.
5. **Structured data.** Helps disambiguate entities and facts.
6. **Page-level AI preferences.** Decide training and grounding policy deliberately, not by default.

---

## 7.4 Content patterns that suit Copilot

Copilot answers tend to be task-oriented and often compare options. Content that performs:

- Explicit comparisons with tables.
- Step-by-step procedures with prerequisites.
- Clear definitions with scope statements.
- Current pricing and availability stated in text.
- Pages that answer a question in the first paragraph.

Because Bing's index is smaller than Google's in some verticals, competition for retrieval can be lower; a page that ranks modestly in Google may still be retrievable in Copilot for a specific sub-query.

---

## 7.5 Controls and policy

Microsoft's documented controls include:

- **AI Training preference** at page level via meta tag or HTTP header, overriding robots.txt.
- **AI Grounding preference** with Allow, DisallowExtended and Disallow.
- **NOCACHE / NOARCHIVE** legacy tags affecting inclusion and linking in Copilot-style experiences.

A publisher who wants citations but not third-party grounding can use DisallowExtended, which permits grounding in Microsoft-operated experiences while excluding grounding services Microsoft provides to third parties. This is a more granular control than most platforms offer, and it is worth understanding before opting out entirely.

---

## 7.6 Measurement caveats

- Citation counts are not traffic.
- Grounding queries may be broad or misclassified for niche domains.
- Citation share depends on the comparison set, which is not fully exposed.
- The report covers Microsoft surfaces only; do not generalise to other platforms.

Use the report to find *which pages* are citation-worthy and *which queries* trigger them, then improve those pages and expand coverage around those queries. That is a more reliable use than treating citation counts as a KPI.
