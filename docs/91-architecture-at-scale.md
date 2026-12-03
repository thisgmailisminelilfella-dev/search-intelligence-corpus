# 91. Architecture at scale

**Scope.** `docs/04` covers architecture and internal linking as concepts. This chapter is what changes between ten thousand and ten million URLs: crawl paths, sitemap sharding, index bloat, rendering cost, canonical computation, and the operations that break silently at size.

## 91.1 What changes with size

| At 10,000 URLs | At 1,000,000 URLs | At 10,000,000 URLs |
|---|---|---|
| A crawl takes minutes | A crawl takes hours | A crawl takes days and is partial |
| Nav can reach everything | Nav plus hubs needed | Sections must be independently reachable |
| One sitemap | Sitemap index by section | Sitemap index by section and shard |
| Canonicals set by hand | Canonicals set by template | Canonicals computed from rules in code |
| Internal links by writers | Links by template modules | Links computed from a graph |
| Logs readable by eye | Logs need aggregation | Logs need sampling and storage budget |

At scale the failure is rarely a missing tag. It is a rule that was never encoded, applied inconsistently across millions of pages.

## 91.2 Reachability

The single most valuable property at scale is that every indexable URL is reachable through a stable path.

Rules:

1. Each top-level section has a hub reachable from the global navigation.
2. Each hub has a paginated or alphabetised path that reaches every child, without relying on infinite scroll.
3. No section depends on search or filters for discovery.
4. New sections are linked from the hub in the same release that publishes them.

A section that is reachable only through an on-site search box is, for a crawler, unreachable.

## 91.3 Sitemaps at scale

- One sitemap index per host, listed in robots.
- Child sitemaps segmented by section and by shard of at most 50,000 URLs, and by size as well.
- Only indexable URLs, and only canonical URLs.
- Honest last-modified values; a lastmod that changes for every URL every day is ignored.
- Regenerate on publish, not on a nightly job that rewrites every file.

## 91.4 Index bloat

The most common large-site problem is not missing pages; it is too many pages. Sources, in order of volume:

| Source | Typical share | Control |
|---|---|---|
| Filter and facet combinations | Largest | Rule set, robots, canonical |
| Pagination beyond page 5 | Large | Noindex or crawl block |
| Tracking parameters | Medium | Canonical, never linked |
| Session identifiers | Medium | Never indexed |
| Search result pages | Medium | Block crawl |
| Staging and preview hosts | Small but costly | Authentication, noindex |

Measure bloat as a share: indexed URLs divided by URLs with demand. A ratio above ten on a catalogue usually indicates a rule failure.

## 91.5 Canonical computation

At scale, canonicals cannot be editorial decisions. They must be computed:

1. Define the canonical key per template: the parameter set that identifies a page.
2. Strip everything else deterministically.
3. Resolve conflicts by a fixed precedence, for example demand-bearing variant first.
4. Log the decision for a sample so it can be audited.

A canonical rule that exists only in a document will diverge from the code within a quarter.

## 91.6 Rendering cost

Server rendering millions of pages is expensive. Three rules:

- Cache rendered HTML at the edge with a key that excludes tracking parameters.
- Render the primary content on the server; defer only enhancement.
- Measure the gap between cached and uncached response times for crawlers, because crawl rate follows response time.

## 91.7 Internal links computed as a graph

At scale, links can be generated from a graph rather than written per page:

1. Build a graph of pages and their topics.
2. Link each page to its nearest neighbours by topic and to its hub.
3. Cap outbound contextual links per page at a small number.
4. Recompute on publish, and exclude pages that are not indexable.

A generated link set is only safe if it is auditable: keep the rule, the inputs and a sample of outputs.

## 91.8 Monitoring at scale

| Check | Sample | Frequency |
|---|---|---|
| Render parity | Five templates | Per release |
| Indexed coverage | Per section | Weekly |
| Canonical correctness | 200 random URLs | Monthly |
| Bloat ratio | Per section | Monthly |
| Response time for crawlers | Edge and origin | Continuous |
| Orphans | Full crawl | Monthly |

## 91.9 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| One section invisible | No path from a hub | Reachability |
| Coverage flat despite publishing | Sitemap excludes the section | Sitemap generation |
| Crawl dominated by filters | Rule not encoded | Canonical and robots rules |
| Canonicals inconsistent | Rule implemented per template, not per family | Computation audit |
| Slow crawl after growth | Rendering cost | Response time and caching |
| New pages take weeks to index | No links, no sitemap | Discovery path |
