# Part II — SEO (8 of 9)

## Specialisms: local, ecommerce, international, media, migrations

---

## 26.1 Local SEO

### 26.1.1 The three factors, as documented

Google describes local results as relying on relevance, distance and prominence. Practical translation:

- **Relevance**: the business matches the query (category, services, attributes).
- **Distance**: proximity to the searcher or the searched location.
- **Prominence**: how well-known and well-regarded the business is (reviews, citations, links, offline presence).

You can influence relevance and prominence; distance is fixed.

### 26.1.2 Profile completeness checklist

- [ ] Verified ownership
- [ ] Correct primary category and secondary categories
- [ ] Accurate name, address, phone (NAP)
- [ ] Hours, including special hours
- [ ] Service area or storefront setting
- [ ] Website link to the correct location page
- [ ] Services and products with descriptions
- [ ] Attributes (accessibility, payments, amenities)
- [ ] Photos, updated quarterly
- [ ] Q&A monitored and answered
- [ ] Reviews requested systematically and replied to

### 26.1.3 Location page standard

A location page must differ substantively, not just by place name:

1. Staff and specialties.
2. Directions, parking, transit.
3. Local testimonials and case examples.
4. Service availability by location.
5. Local pricing or insurance accepted.
6. Embedded map and hours.
7. `LocalBusiness` structured data with `address`, `geo`, `openingHours`, `sameAs`.

Thin location pages built from a template with a swapped city name are a doorway pattern.

### 26.1.4 Citation consistency procedure

1. Define the canonical NAP string.
2. Audit the top 20 directories and data aggregators.
3. Correct mismatches at the source and via aggregators.
4. Monitor for duplicates and unclaimed listings.
5. Re-audit quarterly.

---

## 26.2 Ecommerce SEO

### 26.2.1 The URL and facet problem

Most ecommerce SEO failures are URL-space failures. Policy:

| URL type | Indexable | Rule |
|---|---|---|
| Product | Yes | Canonical self, unique content |
| Category | Yes | Curated, unique copy, canonical self |
| Facet combination with demand | Selectively | Only high-demand combinations |
| Facet combination without demand | No | `noindex`, not linked internally |
| Internal search | No | `noindex` plus robots block |
| Cart, checkout, account | No | `noindex` |
| Paginated category pages | Yes | Self-canonical, linked |

### 26.2.2 Product page standard

1. Unique title naming the product and differentiator.
2. Above-the-fold answer: price, availability, key specs.
3. Structured `Product` and `Offer` markup matching visible content.
4. Reviews with `AggregateRating` where genuine.
5. Specifications table in HTML.
6. Compatibility and sizing information.
7. Shipping, returns and warranty statements.
8. Internal links to category and related products.

### 26.2.3 Category page standard

- Substantive introductory copy that answers buying questions.
- Curated selection with clear ordering.
- Faceted navigation rules that avoid combinatorial indexation.
- Internal links to buying guides and comparisons.
- Structured data where valid (`CollectionPage`, `ItemList`).

### 26.2.4 Measurement

Segment revenue by landing-page type. Track index coverage by template. Monitor out-of-stock pages (keep them indexable with availability markup if they will return; use 410 only if permanently gone).

---

## 26.3 International SEO

### 26.3.1 Architecture choices

| Structure | Example | Pros | Cons |
|---|---|---|---|
| ccTLD | example.de | Strong local signal | Cost, authority per domain |
| Subdomain | de.example.com | Clear separation | Authority split |
| Subdirectory | example.com/de/ | Consolidated authority | Weaker geo signal |
| Parameter | example.com?lang=de | Cheap | Poor crawling and UX |

### 26.3.2 hreflang rules

1. Every variant references itself and all others, including `x-default`.
2. Use ISO 639-1 language and ISO 3166-1 alpha-2 region codes.
3. Return 200 for every hreflang target; no redirects.
4. Keep canonical consistent with hreflang (self-canonical per locale).
5. Never hreflang between pages with different content intent.

### 26.3.3 Localisation beyond translation

Currency, units, examples, legal requirements, payment methods, support hours, case studies and cultural references. Machine-translated pages often fail to satisfy intent even when they rank.

---

## 26.4 Media SEO

### 26.4.1 Images

- Descriptive filenames and alt text.
- Responsive `srcset` and modern formats.
- Image sitemaps.
- Contextual captions and surrounding text.
- `ImageObject` markup where useful.

### 26.4.2 Video

- Transcripts and captions.
- Chapters and timestamps.
- `VideoObject` markup with `thumbnailUrl`, `duration`, `uploadDate`.
- Embed on a relevant page with explanatory text; video-only pages rank poorly.

### 26.4.3 News

- News sitemaps with accurate dates.
- `NewsArticle` markup.
- Author pages and editorial policy.
- Fast publishing and fast pages.
- Clear distinction between reporting and opinion.

---

## 26.5 Migrations

### 26.5.1 Migration checklist

**Before**

- [ ] Full crawl of the old site with status, canonical, metadata.
- [ ] URL inventory and mapping to new URLs.
- [ ] Redirect map reviewed at URL level.
- [ ] Template parity: metadata, schema, internal links.
- [ ] Analytics and consent configuration.
- [ ] `robots.txt`, `hreflang`, sitemaps prepared.

**During**

- [ ] Deploy redirects before or with the new site.
- [ ] Remove staging blocks from production.
- [ ] Serve 200 for every target URL.
- [ ] Verify sample redirects across templates.

**After**

- [ ] Crawl the new site and diff against the old.
- [ ] Check index coverage for the top revenue URLs.
- [ ] Check logs for 404s and redirect chains.
- [ ] Monitor rankings and revenue by cohort.
- [ ] Keep redirects for at least a year, longer for high-value URLs.

### 26.5.2 The most common migration failures

1. Redirects mapped to the homepage instead of relevant pages.
2. Redirect chains and loops.
3. Lost metadata and structured data.
4. Canonicals pointing to the old domain or staging.
5. `noindex` left in production.
3. Lost internal links to deep pages.
7. Analytics not migrated, causing a false "traffic drop".
