# Part II — SEO (3 of 8)

## Site architecture and internal linking

### 2.6.1 Why architecture is a ranking input

Internal links aid discovery, distribute link equity, and encode topical relationships through anchor text and co-location. A page six clicks from the homepage with three internal links is structurally disadvantaged relative to a page two clicks deep with forty contextual links. Google documents link analysis as a ranking system; internal links are part of that analysis, and they are the part you fully control.

### 2.6.2 Architecture patterns

| Pattern | Best for | Risks |
|---|---|---|
| Flat (everything within three clicks) | Small sites, strong hubs | Diluted equity if everything links everywhere |
| Hub-and-spoke (pillar plus cluster) | Topical authority, content marketing | Orphan spokes if linking is one-directional |
| Silo (strict hierarchy) | Large catalogs, clear taxonomy | Cross-silo discovery is weak |
| Faceted graph | Ecommerce with many attributes | Combinatorial explosion; needs strict control |
| Directory and location matrix | Local and marketplace sites | Thin pages at scale |

### 2.6.3 Internal linking procedure

1. **Map the graph.** Crawl the site; export inlinks, outlinks, click depth and anchor distribution per URL.
2. **Identify priority URLs.** Revenue pages, strategic content, pages with external links but few internal ones.
3. **Compute click depth.** Aim for three clicks or fewer for commercial pages, four for supporting content.
4. **Audit anchors.** Descriptive, varied and relevant, or generic?
5. **Find orphans.** Pages with zero internal inlinks, excluding navigation.
6. **Design link modules.** Contextual body links, related-content blocks, breadcrumbs and hub pages.
7. **Implement in templates**, not one-offs, so the pattern scales and persists.
8. **Measure** crawl frequency, rankings and impressions for linked targets.

### 2.6.4 Anchor text: what is defensible

- Descriptive anchors help users and engines understand the target.
- Over-optimised exact-match anchors at scale look manipulative; diversify naturally.
- Sitewide footer links pass little value and can look unnatural if keyword-rich.
- Internal anchors are lower risk than external links but still subject to spam systems if abusive.
- The most durable internal anchors read like a sentence a human would write in context.

`[STRONG]` descriptive anchors aid relevance; `[DISPUTED]` the precise weight of anchor text in modern ranking; `[CONFIRMED]` manipulative link schemes are penalisable.

### 2.6.5 Prioritising the link graph

1. Orphan pages that matter commercially (zero inlinks).
2. Revenue pages deeper than four clicks.
3. Pages with strong external links but weak internal support.
4. Cluster gaps: entities mentioned but not linked to their canonical page.
5. Template-level improvements that propagate to a large URL set.

Do not begin with sitewide footer rewrites; they look manipulative, often pass little value, and change thousands of pages at once, which makes measurement impossible.

### 2.6.6 Architecture diagnostics

- **Click-depth distribution:** a histogram of internal click depth by template.
- **Orphan rate:** orphan URLs divided by indexable URLs.
- **Link concentration:** share of internal links pointing to the top 1% of pages.
- **Anchor diversity:** unique anchor phrases per target, and share of exact-match anchors.
- **Hub coverage:** whether every spoke links to its hub and every hub to its spokes.
- **Cross-cluster leakage:** links between unrelated clusters that add noise to topical signals.

A healthy content site usually shows most commercial pages within three clicks, an orphan rate near zero, and anchor text that varies naturally with the sentence context.
