# 80. Vertical playbook: ecommerce and retail

**Scope.** `docs/46` covers facet governance and canonical rules. This chapter is the programme around them: priority order, product data truth, the out-of-stock policy, and measurement that connects visibility to revenue.

## 80.1 The demand shape

| Property | Retail | Consequence |
|---|---|---|
| Query volume | High, long-tail, intent-rich | Deep category and facet coverage pays |
| Intent | Mostly transactional | Ranking on informational terms is often worthless |
| Catalogue size | Large, with variants | Template rules decide everything |
| Inventory change | Daily | Stale data misinforms engines and buyers |
| Price competition | Constant | Price pages need a unit and a date |
| Seasonality | Sharp | Compare year on year, not month on month |

## 80.2 Priority order

1. **Eligibility of the catalogue.** Are product pages indexed, rendered and canonical to themselves?
2. **Product data truth.** Price, availability, identifiers, variants.
3. **Category and facet coverage.** The pages that capture demand the product pages cannot.
4. **Comparison and buying-guide content.** The pages that support evaluation.
5. **Local and store information**, if the business has physical locations.

Most programmes start at step four. Steps one and two explain most of the traffic that cannot be recovered by content.

## 80.3 Product data truth

A product page is only as good as its data source. Four fields cause most of the errors:

| Field | Failure | Consequence |
|---|---|---|
| Price | Stale or regional price in markup | Wrong price quoted in a result or an answer |
| Availability | Default in stock | Buyer arrives at an unavailable item |
| Identifiers | Missing or duplicated | Two pages for one product |
| Variants | Each variant its own canonical | Split signals, duplicated content |

Rules: read price and availability from the inventory system of truth, state the currency and tax treatment, keep one canonical per product with variants selectable, and never hand-maintain a price in a template.

[STRONG: structured data must reflect the visible page; a mismatch between markup and page is a policy violation as well as a trust failure]

## 80.4 Facet governance in operation

A facet rule set, written once and applied in the template:

1. Which facets are indexable: those with demand and unique supply.
2. Which facets are crawlable but canonicalised: those with supply but no demand.
3. Which are blocked from crawling: combinations with no supply and no demand.
4. Which parameters are for tracking only: never indexable, never linked.

The operating test: pick a facet combination at random each month and confirm the rule was applied. A rule set that is not tested is a document, not a control.

## 80.5 Out-of-stock and discontinued products

| Situation | Page treatment | Signals |
|---|---|---|
| Temporarily out of stock | Keep the page, show availability, show alternatives | Keep indexed |
| Discontinued, successor exists | Keep the page, redirect the buy action, link the successor | Keep indexed, remove the offer |
| Discontinued, no successor | Keep an informative page, remove the offer | Keep indexed if demand exists |
| Seasonal | Keep the page, date the availability | Keep indexed |

Deleting a page with demand is a loss that is hard to recover. Leaving an offer on an unavailable product is a trust failure that is worse.

## 80.6 Measurement

- Revenue per session from organic, and revenue per indexed page.
- Conversion rate by category, with seasonality handled by year-on-year comparison.
- Share of catalogue indexed, and the indexed-to-revenue ratio.
- Out-of-stock rate on pages receiving organic traffic.
- Search demand coverage: the share of demand clusters with a page.

Do not report keyword rankings for a catalogue. Report category-level visibility and revenue.

## 80.7 Common failures

| Failure | Symptom | Fix |
|---|---|---|
| Facets indexed without rules | Crawl spent on combinations | Rule set and canonical |
| Variants all canonical to the parent | Variant demand lost | Self-canonical where demand exists |
| Out-of-stock pages removed | Recovery takes months | Keep pages with availability |
| Prices in markup hand-maintained | Wrong price quoted | Read from inventory |
| Seasonality compared month on month | False panic every year | Year-on-year comparison |

## 80.8 A seasonal operating calendar

1. Eight to ten weeks before peak: audit the top categories for eligibility and data truth.
2. Six weeks before: confirm facet rules and crawl capacity.
3. Four weeks before: publish buying guides for the peak categories.
4. Peak: monitor errors, stock and response times daily; change nothing structural.
5. Two weeks after: review pages that gained and lost; record the changes for next year.

## 80.9 A worked example

Illustrative, invented: a retailer with 300,000 URLs found 180,000 facet combinations indexable, 40 percent of products canonicalised to a parent, and 9 percent of organic landing pages out of stock. Applying a facet rule set, self-canonicals where demand existed and an out-of-stock page policy raised organic revenue per session by roughly a fifth over a quarter without publishing a new article.

The numbers are placeholders. The sequence is the point.

## 80.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Catalogue indexed, no traffic | Intent mismatch on categories | Category-to-demand mapping |
| Traffic, low conversion | Price or availability wrong | Data truth audit |
| Crawl spent on combinations | Facets indexable without demand | Facet rule set |
| Product pages compete with each other | Variants not consolidated | Canonical rule per variant |
| Sharp annual decline | Seasonal comparison error | Year-on-year data |
