# 84. Vertical playbook: marketplaces and user-generated content

**Scope.** When most of the inventory is created by users, the site's quality is partly outside its control. This chapter covers indexation strategy for user content, quality control that does not kill supply, duplicates and expiries, ratings integrity and abuse.

## 84.1 The demand shape

| Property | Marketplace | Consequence |
|---|---|---|
| Content ownership | Users and sellers | Quality varies by contributor |
| Volume | Very large, uneven | Indexation must be selective |
| Lifespan | Listings expire | Decay is structural, not accidental |
| Duplication | Reposted and copied listings | Canonical rules matter |
| Trust | Fraud and spam | Moderation is a visibility control |
| Seasonal demand | Sharp peaks | Freeze structural changes in peak |

## 84.2 Indexation strategy

Three tiers, decided by rules rather than by hope:

| Tier | Content | Rule |
|---|---|---|
| Always index | Categories, guides, seller profiles with history | Stable, curated |
| Index if quality passes | Individual listings with sufficient content and a live status | Automated quality gate |
| Never index | Empty searches, filter combinations, expired listings | robots and canonical |

The quality gate is the important invention. A listing enters the index when it meets stated criteria, and leaves when it fails them. Without a gate, a marketplace either indexes millions of thin pages or blocks everything and loses its long tail.

## 84.3 Quality gate criteria

Accept a listing for indexation when it has:

1. A title and description written by the seller, above a minimum length.
2. At least one image that is not a placeholder.
3. A live status and a price with a currency.
4. A category and a location where relevant.
5. No moderation flag and no report above a threshold.

Re-check the gate on edit and on a schedule, because a listing can degrade after it is accepted.

## 84.4 Expired and duplicate listings

| Case | Page treatment | Signal treatment |
|---|---|---|
| Sold or closed recently | Keep briefly with a clear status and alternatives | Keep indexed for a short window, then noindex |
| Expired with no equivalent | Informative page or 410 | Remove from sitemap |
| Seller reposted | New listing, old redirects to the new | Canonical or 301 |
| Copied from another site | Takedown process, canonical not applicable | Moderation plus noindex |

A marketplace that keeps sold listings forever accumulates millions of pages that answer a question whose answer is no longer available. Replacing a listing page with a useful alternatives page is usually better than deleting it.

## 84.5 Ratings and reviews integrity

- Only display ratings that come from real transactions.
- Mark up the rating only where the reviews are visible.
- Do not aggregate ratings from different products or periods into one score.
- Remove reviews that violate policy and record removals.
- Never buy or incentivise ratings; detection is expensive and the trust cost is not recoverable.

[CONFIRMED: structured data for ratings must match visible reviews; reviews that are not genuine risk policy action]

## 84.6 Seller and contributor entities

- One stable profile per seller or contributor, with history and identifiers.
- Keep the profile through name changes; use a redirect for old handles.
- Structured data for the profile as an organisation or person, with sameAs where the seller has a verified presence.
- Do not allow sellers to publish arbitrary markup on their own pages.

## 84.7 Abuse and spam

| Abuse | Visible symptom | Control |
|---|---|---|
| Keyword-stuffed listings | Thin pages indexed | Content gate plus moderation |
| Redirected seller pages | Unexpected destinations | Prohibit off-site redirects |
| Cloaked listings | Different content to crawlers | Render parity checks |
| Fake reviews | Rating spikes | Transaction verification |
| Scraped inventory | Duplicate content | Takedown process and canonicals |

## 84.8 Measurement

- Indexed listings as a share of live listings, by category.
- Share of organic sessions landing on a listing that converts, which is the quality test.
- Sold-listing pages still receiving impressions after 90 days, which measures decay control.
- Moderation volume and time to decision, which constrains the gate.

## 84.9 A worked gate

Illustrative, invented: a marketplace with 6 million listings found 4.1 million indexed and a conversion rate near zero on listing landing pages. A gate requiring a seller-written description, one real image and a live price reduced indexed listings to 1.6 million. Organic sessions fell by 12 percent, and conversions from organic rose by 41 percent.

The numbers are placeholders. The trade is the lesson: indexing fewer pages raised the value of the pages that remained.

## 84.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Millions indexed, no conversions | Thin listings | Quality gate |
| Long tail disappeared after a cleanup | Gate too strict | Gate thresholds |
| Sold listings dominate impressions | No expiry policy | Status and noindex rule |
| Duplicate listings compete | No canonical on reposts | Repost rule |
| Rating markup lost | Reviews not visible or unverified | Visible review check |
