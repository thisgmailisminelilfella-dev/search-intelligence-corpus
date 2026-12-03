# 46. Ecommerce facets and crawl control

**Scope.** Faceted navigation is the largest source of wasted crawl capacity in commerce. This chapter gives a governance model, the canonical and noindex decision, and the rules for variants, stock states and internal search.

## 46.1 The combinatorial problem

A catalogue with 12 filter attributes, 8 values each, produces 96 single-facet URLs, thousands of pairs and effectively unbounded combinations. Almost none receive links or demand. Almost all are technically indexable by default.

Three failure modes follow:

1. Crawl capacity is spent on combinations nobody searches for.
2. Duplicate and near-duplicate pages compete for the same head queries.
3. New products are discovered slowly because the crawl queue is full of filters.

## 46.2 The three-layer governance model

| Layer | Rule | Treatment |
|---|---|---|
| Indexable facets | One facet, high demand, stable | Index, self-canonical, linked from category copy |
| Crawlable but not indexable | One or two facets, some demand | Allow crawling, noindex, follow links |
| Neither crawlable nor indexable | Three or more facets, sorting, price ranges | Block with robots rules, keep internal links for users |

Rules:

- Decide per facet type, not per URL. Hand-curated decisions do not scale.
- Keep the indexed surface small and linked. Indexed facets must be reachable from category pages with descriptive anchors.
- Multi-facet URLs should not appear in sitemaps.
- Sorting and view parameters should never create distinct URLs; use client-side state or a canonical to the base.

## 46.3 Canonical, noindex or block

| Option | When it is right | When it fails |
|---|---|---|
| Self-canonical | Page has unique value and demand | Many near-duplicates all self-canonicalise |
| Canonical to parent | Variant is a subset of a parent page | Users land on a canonicalised page and bounce |
| noindex, follow | Page useful for users, not for results | Page still consumes crawl capacity |
| robots block | Page has no index value and wastes capacity | Blocks discovery of links inside the page |

Pattern that works for most catalogues: index the small demand-backed facet set; noindex the middle set while keeping it crawlable for link discovery; block the infinite set. [STRONG as a pattern; validate against your own demand data] [EXPERIMENTAL: exact proportions vary]

## 46.4 Pagination

- Pagination is not a duplicate problem; it is a discovery problem. Keep paginated pages crawlable.
- Use plain links, not JavaScript-only pagination, so crawlers can follow the sequence.
- Avoid canonicalising page two to page one; it hides deeper products from discovery. [DISPUTED: some practitioners recommend it to consolidate signals; the discovery cost is real either way]
- Provide a view-all page only if it loads fast and does not contain thousands of products.
- Keep the product count per page reasonable; 24 to 48 is typical. Extreme counts slow rendering and delay discovery.

## 46.5 Variants, stock states and dead products

- Colour and size variants: one indexable parent product page; variants as selectable state, not separate URLs, unless they carry unique demand.
- Out of stock: keep the URL, keep the page, show availability and alternatives. Removing pages destroys accumulated links and rankings. [STRONG]
- Discontinued: redirect to the closest successor or category; never to the home page. A home-page redirect is treated as a soft 404. [CONFIRMED: Google documentation on soft 404s]
- Seasonal: keep URLs stable across seasons and update content; do not create a new URL each year.
- Product structured data should reflect real availability; do not claim in stock for unavailable items. [CONFIRMED: Google product structured data requirements]

## 46.6 Internal search pages

Site search result URLs are almost never worth indexing and are a classic crawl sink.

- Block query-string result pages from crawling.
- Keep the search box useful for users; noindex is not a reason to degrade the experience.
- If a search result page has genuine demand (for example, a curated buying guide), publish it as a static page instead of a query URL.

## 46.7 Measurement

- Track crawl share spent on faceted URLs against indexable product and category URLs.
- Track the ratio of indexed URLs to revenue-generating URLs.
- Track discovery latency for new products separately from new articles.
- Track ranking distribution for indexed facets; a facet that never ranks and never converts should be demoted.

## 46.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| New products slow to index | Facet crawl waste | Crawl share by URL type |
| Category pages do not rank | Facets competing for the same query | Canonical and indexation per facet |
| Rankings lost after stock removal | Pages deleted instead of kept | Status codes for removed products |
| Traffic to paginated pages drops | Pagination canonicalised or blocked | Canonical tags on page two and beyond |
| Structured data warnings | Availability mismatches | Feed and page consistency |
