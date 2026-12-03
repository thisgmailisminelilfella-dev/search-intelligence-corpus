# 72. Internal linking system design

**Scope.** Internal links do three jobs: they let crawlers discover pages, they pass context about what a page is about, and they move people between pages. Most sites do the third badly and the first two by accident. This chapter turns linking into a rule set owned by a template, not a habit owned by whoever writes the page.

## 72.1 The three jobs

| Job | Mechanism | Failure when neglected |
|---|---|---|
| Discovery | Crawler follows links | New sections stay unindexed for months |
| Context | Anchor text and surrounding text describe the target | Target ranks for the wrong intent |
| Navigation | Users move toward a decision | High bounce, low depth, weak conversion |

A link that serves none of these is decoration. A link that serves discovery but not context sends a misleading signal, which is worse than no link.

## 72.2 The three layers

| Layer | Who owns it | Rule |
|---|---|---|
| Global navigation | Design and engineering | Every commercially important section is one click from the home page |
| Hub and spoke | Content strategy | Each hub links to every spoke, and each spoke links back to its hub |
| Contextual | Writers | Three to five links per page, to the pages a reader needs next |

The layers fail independently. A site can have perfect navigation and orphaned articles, or dense contextual links and a navigation menu that hides the money pages.

## 72.3 Discovery rules

1. Every URL intended for indexation must be reachable through an HTML anchor, not only through a script-driven menu or an on-click event.
2. Maximum depth from the home page: three clicks for commercial pages, four for supporting content.
3. No orphans. A monthly crawl comparison identifies pages with zero internal inlinks.
4. Sitemaps do not substitute for links. A sitemap assists discovery; it does not create context.
5. Pagination must expose a crawlable path to deeper pages, not only an infinite-scroll script.

[CONFIRMED: crawlers follow anchors in HTML; links created only after script interaction are unreliable for discovery]

## 72.4 Anchor text rules

- Describe the target, not the action. Read the pricing table is weaker than accounting software pricing.
- Vary anchors naturally; identical anchors across thousands of links look mechanical and give no extra context.
- Never use click here, read more or learn more for a page you care about.

- Internal anchors should match the target's primary intent, not the source's topic.

- Do not keyword-stuff anchors. Five exact-match anchors are enough to describe a page; five hundred is a pattern.

## 72.5 Canonical and linking interaction

A link to a canonicalised URL passes signals to the canonical target. That is usually what you want, but it has a cost: the duplicate receives no context of its own. Decide deliberately:

| Situation | Link to | Why |
|---|---|---|
| Facet with search demand | The canonical landing page | Consolidates signals |
| Variant with no demand | The canonical | Avoids splitting |
| Variant with real demand | A self-canonical page | The demand justifies a page |

## 72.6 Measuring linking health

Four measurements, monthly, from a crawl:

1. **Depth distribution.** Share of indexable URLs within three clicks, and the median depth.
2. **Inlink distribution.** The pages with the fewest inlinks, sorted, alongside their revenue.
3. **Orphan count.** Indexable URLs with zero inlinks, and their age.
4. **Anchor diversity.** For the top 50 targets, the number of distinct anchor phrasings.

A useful derived metric is the ratio of inlinks to importance. If your twenty most valuable pages have fewer inlinks than your twenty most-linked pages, the linking is following navigation convenience rather than value.

## 72.7 Common failures

| Failure | Symptom | Fix |
|---|---|---|
| Script-only navigation | New sections unindexed | Add HTML anchors in the menu |
| Internal nofollow | Pages crawl slowly | Remove nofollow from internal links |
| Facet explosion | Crawl budget consumed | Canonical and robots rules per facet |
| Orphaned campaign pages | Never indexed | Link from the hub and the sitemap |
| Every page links everywhere | No context signal | Reduce to three to five contextual links |

## 72.8 Linking for answer engines

Answer systems extract passages, and passage adjacency influences which passage is retrieved alongside which. Two practical rules:

- Put the link inside the passage that explains why the target matters. A link at the end of an unrelated paragraph contributes nothing.
- Link from the question to the answer page, not from a generic related-posts block.

[HYPOTHESIS: passage-level adjacency may influence retrieval; the mechanism is not documented, so treat it as a low-cost habit rather than a strategy]

## 72.9 A worked example

Illustrative numbers, invented: a site has 12,000 indexable URLs, a median depth of five clicks, and 1,800 orphans. After moving the three revenue sections into the global navigation and adding hub pages for the four content clusters, the median depth falls to three, orphans fall to 120, and indexed URLs in those sections rise from 34 percent to 78 percent over ten weeks.

The numbers are placeholders. The method is the point: measure depth and orphans before the change, apply template-level rules, and re-measure after eight to ten weeks, which is roughly the time a crawl and index cycle needs to reflect the change.

## 72.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| New section unindexed after a month | No HTML links, or too deep | Crawl depth and anchor presence |
| Rankings for a target do not move | Anchors describe the wrong intent | Anchor distribution for the target |
| Crawl budget exhausted on facets | Facets linked without rules | Facet canonical and robots policy |
| High bounce on hub pages | Hub links to everything | Reduce to prioritised spokes |
| Internal links added, no change | Links are nofollow or script-only | Rendered HTML inspection |
