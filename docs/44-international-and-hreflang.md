# 44. International search architecture and hreflang

**Scope.** How to serve the right language and region without splitting authority, and how to diagnose the failures that follow a rushed international launch.

## 44.1 Choosing an architecture

| Model | Example | Strength | Cost |
|---|---|---|---|
| ccTLD | example.de | Unambiguous geo signal, clean legal separation | Link equity split, expensive operations |
| Subdomain | de.example.com | Independent infrastructure and releases | Reads as a separate site to users and crawlers |
| Subfolder | example.com/de/ | Consolidated authority, one measurement property | Less freedom to vary infrastructure per market |

Decision rules:

- Choose subfolders when authority consolidation and single-property measurement dominate, which is the normal case for content-led sites. [STRONG]
- Choose ccTLDs when local legal, payment, tax or trust requirements are material, or when a market is run by a separate entity. [STRONG]
- Choose subdomains when infrastructure genuinely must differ between markets (different CDN, CMS or hosting region) while the brand stays unified.
- Do not mix models inside one market. A market served by both a ccTLD and a subfolder splits signals and cannibalises itself; if that already happened, plan a migration with 301s and canonical cleanup before adding anything new.

## 44.2 How hreflang actually works

hreflang is a targeting annotation. It is not a redirect and not a ranking signal.

Mechanics:

- Each page declares every other page in its cluster, including itself. One-way declarations are discarded. [CONFIRMED: Google Search Central, localized versions documentation]
- Codes use ISO 639-1 language, optionally with ISO 3166-1 alpha-2 region: en, en-GB, en-US, pt-BR, zh-Hant, es-419.
- x-default marks the fallback for users whose language and region match nothing in the cluster. Point it at a selector page or a genuinely global page, not at a random market.
- Use absolute URLs and one source of truth per cluster. HTML head, HTTP headers and sitemap annotations that disagree produce unpredictable behaviour. [STRONG]
- A region without a language is invalid; language is required.
- Keep annotations on every page of the cluster, including newly added locales, and remove them when a locale is retired.

## 44.3 What hreflang does not do

- It does not create rankings or improve position. It helps the engine pick the appropriate localised URL to display. [STRONG: Google documentation frames hreflang as a targeting signal, and Google has stated it is not used for ranking]
- It does not prevent duplicate consolidation. Canonical tags and genuine content differences do.
- It does not override automatic redirects. If a redirect sends every visitor to one locale, crawlers may never fetch the others and the cluster cannot be verified. [STRONG]
- It does not rescue thin localisation. Near-identical machine-translated pages are frequently treated as duplicates; more annotations do not change that.

## 44.4 The localisation depth ladder

Level 1, language: translated UI, unchanged commercial detail. Rarely sufficient for commercial queries.

Level 2, locale conventions: currency, date and number formats, units, address and phone formats, local payment methods, local shipping terms.

Level 3, local substance: local inventory or availability, local pricing and promotions, local case studies and proof, locally relevant entities, legal and compliance pages.

Level 4, local operation: local support hours and language, local PR, local link relationships, local content ownership.

Most international programmes are sold as Level 2 and measured as if they were Level 3. State the level explicitly in the plan and in the reporting, so expectations match investment. [HYPOTHESIS: conversion impact varies by category and market; treat any figure as market-specific until tested]

## 44.5 The automatic redirect trap

IP-based or Accept-Language redirects feel user-friendly and are frequently fatal to discovery. Three mitigations:

1. Serve a dismissible banner with a locale selector instead of redirecting. Users can still switch; crawlers can still fetch every version.
2. If redirects are mandatory, exempt verified crawler IP ranges and rely on hreflang for targeting.
3. Keep the redirect rule simple enough to test: one rule per market, documented, with exact host and path patterns.

## 44.6 Near-duplicate localisation

Machine translation of a page keeps structure, headings and often the same internal links. Consequences:

- duplicate consolidation can pick the wrong version for a query;
- the local version earns no local long-tail queries because it does not contain local vocabulary;
- internal links cross locales, diluting each market own graph.

Repair order: rewrite title, H1 and opening paragraph with local vocabulary; add local entities and proof; localise internal links so each locale links to its own equivalents; keep a small number of deliberate cross-locale links (for example, a regional hub).

## 44.7 Measuring per market

- Segment every metric by locale. Aggregation hides one broken market behind nine working ones.
- Track indexation per locale: submitted versus indexed, and the reported reason for exclusion.
- Track locale query sets separately; translations do not produce the same demand.
- Watch cross-locale overlap: if two locales rank for the same queries, the architecture is not separating cleanly.
- Watch bot activity per locale. A market with traffic but no crawler activity has an access problem, not a content problem.

## 44.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Wrong locale shown in results | Missing or one-way hreflang, IP redirect | Return links, x-default, redirect rules |
| Local pages not indexed | Geo blocking, thin duplication, no local links | robots and geo rules, index status per locale |
| Traffic but no conversion | Level 1 localisation | Currency, payment, shipping, local proof |
| Wrong URL wins a duplicate cluster | Canonical and hreflang contradict | Canonical tag per locale page |
| Loss confined to one market | Local legal change or hreflang edit | Release log for that market |

## 44.9 Launch checklist

1. Architecture chosen and documented, one model per market.
2. Return links complete, verified by a crawler that renders JavaScript.
3. x-default points at a real global or selector page.
4. Equivalent pages have unique titles, H1s and opening paragraphs.
5. Locale internal links resolved, not pointing at the default market.
6. Canonicals consistent with hreflang, no contradictions.
7. No automatic redirect for verified crawlers.
8. Locale-level reporting configured before launch, not after.
