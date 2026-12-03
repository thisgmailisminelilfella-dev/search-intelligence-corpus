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

## 58.2 Identity consistency

Facts that must match everywhere they appear:

1. Legal name and trading name.
2. Logo and brand marks.
3. Founders and key people, with current roles.
4. Headquarters location and contact details.
5. Product names and version names.
6. Social and professional profiles.

A single mismatch creates a competing entity. Audit quarterly. [STRONG]

## 58.3 sameAs and disambiguation

- Use sameAs links to authoritative profiles (official social accounts, registry entries, known databases).
- Do not use sameAs for every mention that appears in the press; those are citations, not identities.
- Include Wikidata where a real item exists; do not create items for marketing purposes. [CONFIRMED: Wikidata notability rules]
- Keep the official site canonical for the entity; avoid duplicate about pages under different paths.

## 58.4 Author entities

Authors are the strongest provenance signal available to most sites.

- One author page per person at a stable URL.
- Person structured data with name, role, credentials and sameAs.
- Bio content that demonstrates topical expertise, not a description of hobbies.
- A consistent author name across every article; aliases fragment identity.

## 58.5 Products and offers

- Product markup with brand, identifiers and offers.
- Availability and price from the inventory source of truth, never hand-maintained.
- A stable product URL per product; variant URLs only where demand justifies them.
- Versioning: keep the same product page across versions where possible, and describe changes in the copy.

## 58.6 Measuring entity health

Practical checks, monthly:

1. Search for the brand name and the founder name; inspect the panel or the assistant answer.
2. Search for the product line; check that the official page is the first source used.
3. Ask an engine a question about the company; verify facts against official data.
4. Check for competing entities: similarly named companies, misspellings, old names.

## 58.7 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Wrong founder or role | Stale profile data | Official about page and sameAs |
| Two entities for the brand | Name variants | Structured data and legal name |
| Product facts wrong | Feed mismatch | Inventory source of truth |
| Author not credited | Inconsistent name or no author page | Author entity and markup |
| Old brand name still shown | No redirect or no disambiguation | Old site and updated profiles |
