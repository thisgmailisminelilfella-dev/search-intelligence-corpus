# 58. Entities and the knowledge graph

**Scope.** Every engine organises knowledge around entities: people, organisations, products, places and concepts. This chapter covers entity hygiene and how to build consistent machine-readable identity.

## 58.1 The entity hierarchy

| Level | Example | Owner |
|---|---|---|
| Concept | A category definition | Nobody, consensus dependent |
| Organisation | Your company | You |
| Product | A product line | You |
| Person | An author or founder | Partly you |
| Place | A location | You, with the map listing |

You control the lower levels and influence the upper levels. Claims you cannot substantiate at the concept level are the main source of entity confusion.

The hierarchy matters because engines resolve a mention to the most specific entity they can. If your product is described only at the concept level, the engine may answer questions about it with a competitor's definition of the category.

## 58.2 Identity consistency

Facts that must match everywhere they appear:

1. Legal name and trading name.
2. Logo and brand marks.
3. Founders and key people, with current roles.
4. Headquarters location and contact details.
5. Product names and version names.
6. Social and professional profiles.

A single mismatch creates a competing entity. Audit quarterly. [STRONG]

A practical audit table: for each fact, record the official value and every place it appears, then mark matches and mismatches.

| Fact | Official value source | Checked places |
|---|---|---|
| Legal name | Registry or company documents | Site footer, about page, markup, social bios |
| Phone | The number you actually answer | Site, listings, markup, directories |
| Founder role | Current official bio | Site, press page, profiles, markup |
| Product names | Product documentation | Catalogue, help centre, feeds |

## 58.3 sameAs and disambiguation

- Use sameAs links to authoritative profiles: official social accounts, registry entries, known databases.
- Do not use sameAs for every press mention; those are citations, not identities.
- Include Wikidata where a real item exists; do not create items for marketing purposes. [CONFIRMED: Wikidata notability rules]
- Keep the official site canonical for the entity; avoid duplicate about pages under different paths.

Disambiguation is the work of making sure a wrong entity does not absorb your facts. Common causes: a similarly named company, a former brand name, a person with the same name, a translated brand name.

When you find a competing entity, the fix is almost always a correction at the source, not a new page. Publish the current name and role on the official site, keep old names visible in a changelog, and ensure redirects do not point at a stale description.

## 58.4 Author entities

Authors are the strongest provenance signal available to most sites.

- One author page per person at a stable URL.
- Person structured data with name, role, credentials and sameAs.
- Bio content that demonstrates topical expertise, not a description of hobbies.
- A consistent author name across every article; aliases fragment identity.

The attribution rule: the author named on the page, in the markup, and in the byline should be the same string. Engines resolve strings, and three variants of one name resolve to three candidates.

## 58.5 Products and offers

- Product markup with brand, identifiers and offers.
- Availability and price from the inventory source of truth, never hand-maintained.
- A stable product URL per product; variant URLs only where demand justifies them.
- Versioning: keep the same product page across versions where possible, and describe changes in the copy.

A common failure: a discontinued product keeps an old price in markup, and the answer engine quotes a number that no longer exists. Remove offers you cannot fulfil rather than leaving stale ones.

## 58.6 Measuring entity health

Monthly checks:

1. Search the brand name and the founder name; inspect the panel or assistant answer.
2. Search the product line; check that the official page is the first source used.
3. Ask an engine a question about the company; verify facts against official data.
4. Check for competing entities: similar names, misspellings, former names.
5. Record accuracy separately from presence; being represented wrongly is worse than being absent.

A simple scorecard per entity: presence (appears in answers), accuracy (facts correct), coverage (the facts you care about are all represented), and control (the official page is the cited source). Score each 0 to 2 and track monthly; the movement is more useful than the absolute score.

## 58.7 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Wrong founder or role | Stale profile data | Official about page and sameAs |
| Two entities for the brand | Name variants | Structured data and legal name |
| Product facts wrong | Feed mismatch | Inventory source of truth |
| Author not credited | Inconsistent name or no author page | Author entity and markup |
| Old brand name still shown | No redirect or no disambiguation | Old site and updated profiles |
| Entity merged with a namesake | Weak identifiers | Registry identifiers and sameAs |
