# 81. Vertical playbook: publishers and news

**Scope.** Publishers have the opposite problem to most sites: they produce fresh content constantly, and most of it decays. This chapter covers freshness without churn, archive value, author provenance, paywalls, syndication and the crawler decisions only publishers face.

## 81.1 The demand shape

| Property | Publishers | Consequence |
|---|---|---|
| Volume | Very high, fast decay | Most pages earn little after a week |
| Authority | Concentrated in a few pages | Archive maintenance has high yield |
| Freshness | Central to news surfaces | Time signals must be honest |
| Duplication | Syndication is normal | Canonicals decide which copy counts |
| Provenance | Authors and sources | Entity work is unusually valuable |
| Licensing | AI crawlers and content use | Policy is a business decision |

## 81.2 Freshness signals that are honest

- Publish dates that reflect first publication; update dates that reflect substantive change.
- Do not rewrite the date on an unchanged article. It is detectable and it damages trust.
- Keep the original publication date visible on updates, with a changelog where the change is material.
- Use article structured data with both dates and a stable identifier.

[STRONG: engines use dates as signals for freshness and for disambiguating changing facts; a false date misleads both]

## 81.3 The archive

Most publisher value sits in pages older than a year. Three maintenance actions:

1. Find the evergreen pages: those still receiving impressions after twelve months.
2. Refresh them with current facts and a visible update note, keeping the URL stable.
3. Consolidate near-duplicate coverage of one story into a single page, redirecting the rest.

A useful rule: for every new article published, one stale article is reviewed. The ratio keeps the archive from decaying faster than it is maintained.

## 81.4 Authors and provenance

Authors are the strongest provenance signal a publisher has.

- One author page per person at a stable URL, with role, expertise and sameAs links.
- Consistent author naming across articles, bylines and markup.
- A corrections policy that is visible and linked from articles.
- Citations to primary sources in the article, not only in a link list.

[HYPOTHESIS: author identity and corrections policy are associated with citation and trust, but the weight engines assign is not documented]

## 81.5 Paywalls and first-click rules

| Approach | Effect on crawling | Effect on readers |
|---|---|---|
| Full paywall, no preview | Page may be treated as a paywall page | No discovery value |
| Metered paywall | Crawler sees the article | Discovery plus conversion |
| First-click free | Crawler and reader see the article | Discovery, then subscription |
| Cloaking, serving crawlers different content | Policy violation | Risk of manual action |

Serving crawlers content that readers cannot see is cloaking and is a policy violation. [CONFIRMED: search engine documentation prohibits cloaking]

The practical position: let crawlers see what a first-time reader sees, and put the paywall after that. If the business requires a hard paywall, accept the discovery cost and state it.

## 81.6 Syndication and canonicals

Syndicated copies compete with originals. Rules:

- The original publishes first, with a self-canonical.
- Syndicated copies point their canonical at the original where the agreement allows.
- Where the agreement forbids a canonical, the copies should be distinguishable and dated, and the original should be the only version with the full update history.

## 81.7 AI crawler policy as a business decision

Three positions, each defensible, each with a cost:

1. **Allow crawling and grounding.** Discovery in answers, no direct licensing revenue, possible substitution.
2. **Allow training, block grounding.** Training data use without answer-time citation. Fewer citations, less substitution.
3. **Block both.** No machine use. Less visibility in answers, more direct traffic from loyal readers.

Use robots.txt and documented tokens per engine, and record the decision with a date and an owner, because it will be revisited. [CONFIRMED: engines publish separate tokens for training and for answer-time retrieval; policies differ per engine]

There is no position that avoids the trade-off. Choose deliberately and write down why.

## 81.8 Measurement

- Subscriber conversion from organic and from answers, by section.
- Return visitor and loyalty rates, which are the real publisher metric.
- Archive pages receiving impressions after twelve months, and their revenue contribution.
- Share of coverage in answer engines for the topics you own.

## 81.9 Common failures

| Failure | Symptom | Fix |
|---|---|---|
| Dates rewritten on old articles | Trust loss, no freshness gain | Honest dates and changelog |
| Archive never maintained | Slow decline across the library | Review ratio per publish |
| Syndicated copies indexable as originals | Split signals | Canonical or differentiation |
| Hard paywall with no preview | No discovery | Metered or first-click |
| No author pages | Weak provenance | Author entities |

## 81.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| News pages do not appear in fresh surfaces | Slow publication or blocked crawler | Logs at publication time |
| Old articles decline slowly | Decay without maintenance | Archive impressions |
| Two copies of one story compete | Syndication canonicals | Canonical on the copy |
| Answers cite competitors for your beat | Their archive is stronger | Coverage and provenance audit |
| Traffic from answers, no subscriptions | Paywall position | First-click and meter settings |
