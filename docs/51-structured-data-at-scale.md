# 51. Structured data at scale

**Scope.** Structured data is a machine-readable description of a page, not a ranking trick. At scale it becomes an engineering system with validation, ownership and monitoring.

## 51.1 What structured data actually does

| Effect | Status |
|---|---|
| Eligibility for rich results | [CONFIRMED: documented per type] |
| Entity clarity for retrieval systems | [STRONG for search; [HYPOTHESIS] for generative engines] |
| Improved machine understanding of page content | [STRONG] |
| Direct ranking improvement | [DISPUTED: Google states structured data is not a ranking signal by itself] |

Use it to be understood and to be eligible, never to rank.

## 51.2 The types that matter

Priority order, based on documented rich-result support and universal usefulness:

1. Organization and WebSite on the home page, including sameAs links and site search action.
2. BreadcrumbList on every interior page.
3. Article or BlogPosting with author, datePublished and dateModified.
4. Product with Offer and availability where commerce applies.
5. FAQPage only where the page actually contains the questions and answers.
6. LocalBusiness where physical locations exist.
7. VideoObject where video is primary content.
8. Person for author entities with credentials.

## 51.3 Implementation rules

- JSON-LD in the document head or body; it is the recommended format. [CONFIRMED: Google documentation]
- One canonical description per entity. Conflicting duplicates on the same page cause validation errors.
- Structured data must match visible content. Mismatches risk manual action for misleading markup. [CONFIRMED: Google structured data policy]
- Do not mark up content the user cannot see; hidden FAQs and reviews are a violation.
- Keep URLs absolute and canonical-consistent.
- Do not generate markup per page manually at scale; generate from the data layer that also renders the page.

## 51.4 The generation architecture

A durable pattern:

1. **Source of truth.** One data model (product, article, author, location) feeds both rendering and markup.
2. **Template function.** One function per type maps the model to JSON-LD.
3. **Validation in CI.** Validate output on a sample of pages per template before deploy.
4. **Monitoring after deploy.** Aggregate Search Console enhancement reports weekly; alert on new error classes.
5. **Deprecation.** Remove types whose rich results were retired; keep the data model clean.

This pattern prevents the common failure where markup is added by hand, drifts from the page, and is never updated.

## 51.5 Validation and monitoring

- Validate a sample of every template in CI, not every page.
- Track enhancement reports by type and by error class weekly.
- Track rich-result impressions and clicks per type; markup that produces no impressions is either unsupported or misapplied.
- Watch for duplicate entities across multiple pages, particularly Organization and Product.

## 51.6 Common failures

| Failure | Consequence | Fix |
|---|---|---|
| Markup added by hand | Drift from page | Generate from data model |
| Multiple Organization blocks | Conflicting entities | One block per site |
| FAQ markup without visible Q&A | Policy violation | Remove or render the content |
| Missing dateModified | Stale knowledge for machines | Maintain dates from CMS |
| Invalid prices or availability | Lost rich results | Validate from inventory feed |
| Author entities missing | Weaker provenance signals | Add Person markup with credentials |

## 51.7 Structured data and generative engines

Generative systems extract facts from HTML and from linked entity data. Structured markup can make entity relationships clearer, but published GEO research has not established consistent citation effects, and replications dispute large claims. [HYPOTHESIS] [DISPUTED: specific citation gains reported in one study]

Practical position: treat structured data as hygiene for understanding, not as a citation lever. Do it because it is correct, not because it promises inclusion.

## 51.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Enhancement report errors rising | Template change or feed mismatch | Validation sample per template |
| Rich results lost | Type deprecated or markup invalid | Enhancement report by type |
| Wrong entity shown | Conflicting markup on page | Organization and Product blocks |
| No rich-result impressions | Markup valid but unsupported | Documentation for that type |
| Prices wrong in results | Feed and page disagree | Inventory source of truth |
