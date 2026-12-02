# Part II — SEO (6 of 8)

## Structured data and machine-readable information

---

## 2.12 Purpose and limits

Structured data makes explicit what a parser would otherwise infer: entity type, attributes and relationships. It supports rich results, entity understanding and machine consumption by AI systems. It is not a ranking factor in itself, and markup that contradicts visible content is a policy violation.

Rich-result eligibility is not guaranteed. Google documents which features use which markup and warns that eligibility does not ensure display. Features are also withdrawn: FAQ rich results were restricted to authoritative government and health sites in 2023, and HowTo rich results were reduced. Markup that no longer yields a visual result may still aid understanding; do not promise stakeholders rich results the platform no longer shows.

---

## 2.13 Implementation rules

- **JSON-LD** is recommended: decoupled from markup, less error-prone.
- Place it in the head or body; multiple blocks are allowed.
- Use `@id` to link entities across blocks.
- Validate with the Schema Markup Validator and the engine's rich-results test.
- Keep markup synchronised with the visible page, including price, rating and availability.
- Server-render it; markup injected only after hydration may not be seen.

### 2.13.1 Core types by page

| Page type | Types | Key properties |
|---|---|---|
| Organisation, sitewide | Organization, WebSite | name, url, logo, sameAs, contactPoint |
| Article | Article, BlogPosting, NewsArticle | headline, author, datePublished, dateModified, image, publisher |
| Product | Product, Offer, AggregateRating, Review | name, sku, offers, price, availability, ratingValue |
| Local business | LocalBusiness subtypes | address, geo, openingHours, telephone, priceRange |
| FAQ | FAQPage | mainEntity, Question, Answer |
| How-to | HowTo | step, tool, supply, totalTime |
| Breadcrumb | BreadcrumbList | itemListElement |
| Video | VideoObject | contentUrl, thumbnailUrl, duration, uploadDate |
| Event | Event | startDate, location, offers |
| Course | Course | provider, hasCourseInstance |
| Person | Person | jobTitle, worksFor, sameAs, alumniOf |
| Dataset | Dataset | distribution, license, creator |

### 2.13.2 Common errors

| Error | Consequence | Fix |
|---|---|---|
| Missing required properties | Ineligible | Add required fields per type |
| Mismatched price or rating | Manual action risk | Sync with visible content |
| Unsupported type | Ignored | Use documented types |
| Conflicting entities | Ambiguous understanding | Consolidate with @id |
| Markup only after JavaScript | Not seen at parse time | Server-render JSON-LD |
| Self-serving reviews on own business | Ineligible or policy issue | Remove self-reviews |

### 2.13.3 An entity graph that works

A practical pattern for organisations:

1. One `Organization` node with a stable `@id` (the homepage URL plus a fragment).
2. One `WebSite` node with `publisher` pointing to the organisation's `@id`.
3. `Person` nodes for authors, with `worksFor` pointing to the organisation.
4. `Article` nodes referencing `author` and `publisher` by `@id` rather than repeating full objects.
5. `sameAs` arrays linking to authoritative external profiles.

This produces a coherent graph that parsers can merge, instead of dozens of disconnected fragments.

---

## 2.14 Why structured data matters more in AEO and GEO

Extraction and synthesis systems benefit from explicit claims. A well-marked-up product states its price, availability and rating unambiguously; a well-marked-up article states its author, publication date and subject. This reduces the chance that a generative system misstates your facts, and increases the chance that it can quote you with confidence.

The effect is indirect and difficult to isolate in measurement. Treat structured data as an accuracy and eligibility investment, not as a lever with a predictable ranking return.
