# 73. Structured data implementation patterns

**Scope.** Structured data at scale is an engineering problem, not a copywriting one. This chapter covers how to generate markup from a source of truth, which types are worth emitting, and how to detect drift before it misinforms an engine.

## 73.1 What markup does and does not do

- It describes the page to machines in a form they can parse without inference.
- It can make a page eligible for a rich result; eligibility is not a guarantee of display.
- It does not improve ranking by itself. [CONFIRMED: search engine documentation states structured data is not a ranking factor]

Three legitimate goals, in order of value: accurate entity description, eligibility for a specific surface, and consistency between the page and the machine-readable claim.

If the markup contradicts the visible page, the page loses trust and may lose eligibility. A missing property is a smaller failure than a false one.

## 73.2 The generation architecture

Markup maintained by hand drifts within a quarter. The reliable pattern has four layers:

1. **Source of truth.** A product database, a CMS record, a registry entry, a schedule. Not a spreadsheet someone updates.
2. **Server-side template.** One template per page type, emitting JSON-LD from the record.
3. **Validation gate.** A build step that validates the emitted markup against the schema and against the visible page.
4. **Monitoring.** A weekly sample that compares emitted markup with the live page.

| Layer | Owner | Failure if missing |
|---|---|---|
| Source of truth | Data or engineering | Prices and availability go stale |
| Template | Engineering | Inconsistent output across pages |
| Validation | Engineering | Invalid markup ships silently |
| Monitoring | Search lead | Drift discovered by an engine, not by you |

## 73.3 Type-to-template matrix

| Page type | Primary type | Supporting types | Notes |
|---|---|---|---|
| Article | Article or NewsArticle | Person, Organization, BreadcrumbList | Author must be a real entity |
| Product | Product | Offer, AggregateRating, Brand | Price from inventory only |
| Category | CollectionPage | ItemList, BreadcrumbList | Keep the list stable |
| Home | Organization or WebSite | Logo, sameAs | One organization per brand |
| Location | LocalBusiness subtype | OpeningHoursSpecification, GeoCoordinates | Match the map listing |
| FAQ page | FAQPage | Question, Answer | Only on question-first pages |
| Recipe | Recipe | HowTo steps, Person | Visible steps required |
| Event | Event | Place, Offer, Performer | Dates must be current |
| Job posting | JobPosting | Organization, Place | Salary and dates required |
| Video | VideoObject | Person, Clip | Transcript and thumbnail |

Emit the smallest set that describes the page. Five irrelevant types add noise and increase the chance that one is wrong.

## 73.4 Format and placement

JSON-LD in the document head or body is the default. It keeps markup out of visible content and is easier to generate from data.

Microdata and RDFa are valid, but they couple markup to the template's HTML, which makes changes expensive and validation harder. Use them only where the existing stack already does.

One block is easier to validate than five. Where several types describe one page, emit a single graph with an identifier per node and reference between nodes.

## 73.5 The graph and identifier pattern

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {"@type": "Organization", "@id": "https://example.com/#organization", "name": "Example"},
    {"@type": "WebPage", "@id": "https://example.com/page#webpage", "publisher": {"@id": "https://example.com/#organization"}}
  ]
}
```

The identifiers are illustrative. The pattern matters: stable identifiers let engines reconcile entities across pages, and references avoid repeating the same organization block on every page.

## 73.6 Required and recommended properties

| Type | Required in practice | Commonly missing and worth adding |
|---|---|---|
| Article | Headline, datePublished, author, image | dateModified, publisher, mainEntityOfPage |
| Product | Name, image, offers or review | sku, brand, aggregateRating where real |
| Organization | Name, url | logo, sameAs, contactPoint, address |
| LocalBusiness | Name, address, telephone | openingHours, geo, priceRange |
| FAQPage | Question and acceptedAnswer pairs | Nothing beyond visible content |
| BreadcrumbList | Position, name, item | Nothing |

## 73.7 Validation pipeline

1. Validate every emitted block against the schema's required properties at build time.
2. Validate against the search engine's own testing tool on a sample of each template.
3. Compare the emitted values with the rendered page: price, availability, dates, author, rating.
4. Fail the build on invalid markup; warn on missing recommended properties.

A build that fails on invalid markup prevents the most expensive class of error, which is thousands of pages carrying the same malformed claim.

## 73.8 Monitoring for drift

Weekly, sample ten URLs per template and check: markup present, values matching the page, dates current, and identifiers unchanged. Monthly, check the error count in the engine's report where one exists.

Drift causes, in order of frequency: a data source change, a template change, a hand-edited page, a localisation copy that lost the property, and an expiry that removed an offer.

## 73.9 Common errors

| Error | Consequence | Fix |
|---|---|---|
| Markup for content not on the page | Policy violation, eligibility loss | Remove or make the content visible |
| Stale price or availability | Wrong answer quoted by an engine | Read from the inventory source |
| Duplicate Organization blocks with different names | Entity confusion | One block per page, one identifier |
| Author as a string instead of an entity | Weak provenance | Author page and Person node |
| Dates in the wrong format | Parsing failure | ISO 8601 with time zone |
| Rating markup with no visible reviews | Policy violation | Only markup ratings that exist |

## 73.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Rich result lost after a release | Template change removed a property | Diff emitted markup before and after |
| Wrong price in a result | Stale data source | Inventory source of truth |
| Errors rising across many templates | Shared component change | Validation gate output |
| Entity shows two names | Identifier instability | Organization block and sameAs |
| Eligibility gained, no display change | Selection is not eligibility | Do not chase display |
