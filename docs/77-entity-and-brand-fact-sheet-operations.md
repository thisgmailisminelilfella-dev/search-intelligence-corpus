# 77. Entity and brand fact-sheet operations

**Scope.** Every engine, panel and assistant answers questions about your organisation from facts it has collected. This chapter makes the facts deliberate: one sheet, one owner, a publication pipeline and an audit that catches drift.

## 77.1 Why a fact sheet exists

Facts about an organisation appear in dozens of places: site pages, markup, social profiles, directories, listings, press releases, help centres, app stores, partner sites. Each place is maintained by a different person at a different time.

Without a single source, four failures follow:

1. **Drift.** Two addresses, two phone numbers, two founding years.
2. **Stale claims.** A discontinued product still described as current.
3. **Competing entities.** A former name and a current name resolve to two organisations.
4. **Costly corrections.** Fixing one fact requires finding every place it appears, with no list.

The fact sheet is the list. It is not a marketing document and should not read like one.

## 77.2 The fields

| Group | Fields |
|---|---|
| Identity | Legal name, trading name, former names with dates, registration identifiers, founding date |
| People | Founders, current executives with titles, board, spokespeople, authors |
| Products | Product names, versions, lifecycle status, category descriptors |
| Places | Registered address, operating locations, service areas, time zones |
| Contact | One canonical phone, support email, press contact, hours |
| Properties | Domains owned, app names, official profiles, identifiers such as sameAs targets |
| Claims | Substantiated claims with evidence and an expiry date |
| Exclusions | Facts you will not state, and why |

Each field carries: the value, the source, the date verified, the owner and the places it is published.

## 77.3 The single-source rule

The sheet is authoritative. Every other place is a copy. That has three consequences:

- A copy is never edited first. The change starts in the sheet.
- A copy that disagrees is a defect, not an alternative view.
- A copy that cannot be updated is removed or clearly dated as historical.

The publication pipeline: change the sheet, update the site and markup from it where possible, then update the copies on a written distribution list. A fact that is published in a place not on the list is a fact you do not control.

## 77.4 People and role changes

Role changes are the most common source of wrong answers about a company.

- Record a start and end date for every role, not only the current holder.
- Keep former executives on the sheet with their dates; deleting them creates a gap that engines fill from stale sources.
- Publish the change on the official page first, then on profiles, then in press.
- Update the author page and the Person markup in the same release as the site page.

[STRONG: stale role data is a frequent cause of incorrect assistant answers about organisations]

## 77.5 Claims and substantiation

A claim register turns marketing language into defensible statements.

| Claim type | Requirement | Example |
|---|---|---|
| Measurement | Method, sample, date | Survey of 1,200 customers, November 2026 |
| Certification | Issuer, scope, validity | Certificate number and expiry |
| Comparison | Criteria, source, date | Published price list, 1 December 2026 |
| Performance | Definition and conditions | Under stated test conditions |
| Opinion | Named author and role | Attributed to a named person |

Rules:

1. Every comparative or performance claim has a source, a date and an owner.
2. Claims in regulated sectors are reviewed by the person accountable for compliance, not by marketing.
3. Claims expire. Set an expiry date and re-verify at the interval.
4. Do not publish a claim in markup, an ad, a page and a press release with three different numbers.

## 77.6 Update triggers

| Event | Fields to update | Deadline |
|---|---|---|
| Leadership change | People, roles, press contact | Same day as the announcement |
| Product rename or retirement | Products, lifecycle, URLs | With the release, not after |
| Address or phone change | Places, contact, listings | Before the change takes effect |
| Acquisition or merger | Identity, former names, legal entity | Before the public announcement |
| Pricing change | Claims, comparison pages, feeds | At the moment of the change |
| Certification expiry | Claims and badges | Before expiry, not after |

## 77.7 Where facts are published

Maintain one list, with an owner per row: site footer and about page, organization markup, social profiles, business listings, app store entries, help centre, developer documentation, press kit, partner directories, investor pages and feeds.

The list is the audit. Each quarter, sample five rows and verify them against the sheet.

## 77.8 Stewardship

One named owner for the sheet. One reviewer for claims. One technical owner for markup and feeds. A quarterly review with a written diff, and a changelog with dates.

A sheet without an owner is a document that describes the company as it was two years ago.

## 77.9 A worked audit

Illustrative, invented: an audit of one mid-sized company found four phone numbers in use, two founding years on different pages, a former chief executive still described as current on two profiles, and a certification badge three months past expiry. The fixes were one canonical number in the sheet, one founding year with a source, dated roles for the former executive, and removal of the expired badge.

No ranking changed as a direct result. The assistant answers about the company became consistent, which was the point.

## 77.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Assistant gives the wrong chief executive | Stale profiles | Sheet roles with dates |
| Two addresses appear | Copies not on the distribution list | Sheet and listing audit |
| Founded date varies by source | No single source | Registration document |
| Product described as current after retirement | Lifecycle not tracked | Product status field |
| Expired certification still shown | No expiry tracking | Claims register |
