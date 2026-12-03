# 92. International operations

**Scope.** `docs/44` covers the architecture choice and hreflang, and `docs/78` covers a localisation programme. This chapter is the operating layer above both: who owns each market, what must differ, and the technical behaviours that quietly send the wrong market to the wrong page.

## 92.1 The market register

One row per market, maintained by a named owner:

| Field | Why it exists |
|---|---|
| Market and language | Defines the page set |
| Domain and URL pattern | Prevent ad hoc new patterns |
| Currency and tax display | Prices quoted correctly |
| Legal requirements | Consent, disclosures, returns |
| Support channels and hours | Local expectation |
| Local owner and reviewer | Accountability |
| Launch date and status | Prevents half-launched markets |
| hreflang codes in use | Prevents invalid codes |

Most international failures are ownership failures. A market with no owner has pages that were launched once and never reviewed.

## 92.2 What must differ per market

| Element | Same everywhere | Must differ |
|---|---|---|
| Brand and product names | Yes | Only where legally required |
| Prices | No | Currency, tax, local price points |
| Legal pages | No | Jurisdiction-specific |
| Consent and cookies | Structure | Requirements differ |
| Delivery and returns | Policy shape | Local terms and times |
| Examples | No | Local context and references |
| Support hours | No | Local time zones |

A page that differs in none of these is a translated page. That may be the correct choice, but it should be a choice.

## 92.3 Currency, units and formats

- State the currency explicitly on every price, in the page and in the markup.
- Do not convert prices in the browser without labelling the conversion and its date.
- Use local date and number formats, and mark up dates in ISO 8601 so machines can parse them.
- Keep the price source per market; a global price table with a conversion factor produces wrong quotes at the edges.

[STRONG: a price without a currency is the most common source of a wrong answer about a product]

## 92.4 Consent and legal differences

- Consent banners differ by jurisdiction; the banner must not block crawlers from the content they need.
- Legal pages are per jurisdiction; do not translate one jurisdiction's terms and present them as local.
- Record which markets require a local entity, a local address or a local registration number.

A consent implementation that hides content until interaction is an eligibility risk in every market, not only the regulated ones.

## 92.5 The geo-redirect hazard

Automatic redirection by IP address is the most common international technical fault.

| Behaviour | Risk | Better |
|---|---|---|
| Redirect every visitor by IP | Crawlers see one market only | Serve by URL, suggest by banner |
| Redirect by language header | Caches serve the wrong version | Ignore for crawlers on explicit URLs |
| Redirect on first visit only | Inconsistent for returning users and crawlers | Banner with a choice |
| No choice offered | Users stuck in the wrong market | Visible selector on every page |

A crawler with an address in one country must still be able to fetch the pages of every market. If the redirect prevents it, those pages are effectively blocked. [STRONG: crawlers generally fetch from a limited set of locations]

## 92.6 Duplicate risk between markets

| Case | Risk | Control |
|---|---|---|
| Same language, two markets | Pages compete | Differentiate content, not only hreflang |
| Machine-translated page | Thin duplicate | Review before publishing |
| Global page with local prices | One page, several currencies | Separate pages, or a clear selector |
| Local page that is a copy | No local value | Local specifics required |

## 92.7 CDN and caching behaviour

- Cache keys must include the market or language where the content differs.
- A shared cache that ignores the market serves the wrong currency and the wrong language.
- Check that the cache varies on the header or path that determines the market.
- Verify with a fetch from more than one region, and record the results.

## 92.8 Measurement per market

- One panel per language, not a translated global panel.
- Local query visibility reported per market, with the market's own competitors.
- Conversion rate compared within a market over time, not across markets.
- Support contacts per market as a fit signal.

## 92.9 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| One market never indexed | Geo-redirect or blocked crawler | Fetch by region |
| Wrong language version served | hreflang or cache key | Both directions and cache vary |
| Prices quoted without currency | Price display | Page and markup |
| Local market traffic, no conversion | Payment or delivery mismatch | Local checkout |
| Two markets compete for one query | Missing differentiation | Page-level content |
