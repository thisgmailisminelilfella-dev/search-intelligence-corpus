# 47. Content strategy: topical maps, decay and refresh

**Scope.** How to plan coverage deliberately, detect decay before it costs revenue, and decide between refreshing, consolidating and removing.

## 47.1 Building a topical map

A topical map is a structured inventory of the questions a domain should answer, organised by intent and by entity, not a keyword list.

Structure:

1. Core entity and its attributes (what it is, who it serves, what it costs, how it works).
2. Comparisons and alternatives (versus, best for, switching from).
3. Problems and symptoms (why it fails, how to fix).
4. Procedural pages (how to set up, configure, migrate).
5. Proof and evaluation (case studies, benchmarks, reviews).
6. Reference pages (definitions, standards, specifications).

Rules:

- Each cluster needs a hub page that links to every child and is linked from the hub above it.
- One page should own one primary question. Pages that answer several questions compete with themselves.
- Map before writing. Writing without a map produces orphan articles that cannot be found internally or externally.

## 47.2 Demand modelling without invention

- Use first-party demand sources first: internal site search logs, support tickets, sales objections.
- Use search-engine query data second. Note that keyword tools estimate; they do not measure.
- Use prompt-style questions third, gathered from real user phrasing in forums and support channels.
- Never present an estimate as a measurement. Label modelled volume as a model. [CONFIRMED as a research-hygiene rule; the underlying estimates are not verifiable]

## 47.3 Coverage versus depth

Two distinct failure modes:

| Failure | Symptom | Remedy |
|---|---|---|
| Wide and shallow | Many pages, none rank | Consolidate into fewer, deeper pages |
| Deep and narrow | A few strong pages, no coverage | Extend the map outward from ranked pages |

Diagnose which one you have before commissioning content. Agencies default to wide and shallow because it produces more deliverables; that is rarely the better business decision.

## 47.4 Detecting decay

Decay signals, ordered by reliability:

1. Impressions falling while position holds, which suggests demand change rather than competition.
2. Position falling while impressions hold, which suggests competition or a technical regression.
3. CTR falling while position holds, which suggests the snippet or the intent has changed.
4. Conversions falling while traffic holds, which suggests intent mismatch or a page-experience problem.
5. Crawl frequency falling for a previously well-crawled URL. [EXPERIMENTAL as a leading indicator]

Always compare against your own baseline and against a control set of unchanged pages. Seasonal effects are large in many categories; a year-over-year comparison is often more informative than week over week.

## 47.5 The refresh decision tree

1. Is the page still accurate? If no, correct it first; accuracy precedes optimisation.
2. Does the page match the current intent? If the query now expects a comparison and the page is a definition, restructure rather than rewrite.
3. Is the page thin compared with competitors that outrank it? Add substance, examples and evidence rather than filler.
4. Does the page have unique proof (data, screenshots, tests)? If not, the fastest gain is usually original evidence, not more words.
5. Is the page duplicated by a stronger internal page? Consolidate with a 301 and merge the content.
6. Does the page no longer serve any user? Remove it and return 404 or 410; keep it redirecting only if it has external links worth preserving.

## 47.6 Consolidation and pruning

- Pruning is a legitimate operation; content debt is real. Removing low-value pages can improve crawl efficiency and internal link clarity.
- Redirect only pages with external links. Redirecting every removed page to the home page creates soft 404s at scale. [CONFIRMED]
- Merge before deleting: the best paragraphs of a weak page usually belong on a stronger one.
- Record removals in a change log so future analysis can distinguish a deliberate prune from an accidental loss.

## 47.7 Governing a content system

Minimum governance for a programme that scales:

- An owner per cluster, not per page.
- A review cadence per cluster type: fast-changing pages quarterly, evergreen annually.
- A defined evidence standard for claims, with sources recorded.
- A template that enforces structure without forcing identical prose.
- A deprecation policy for retiring pages.

## 47.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Many pages, no rankings | Wide and shallow | Internal links and duplication |
| Traffic decline with stable rankings | Demand or seasonality | Year-over-year baseline |
| Rankings decline with stable traffic | Competition or technical regression | Indexation and render status |
| High bounce on ranked pages | Intent mismatch | Query-to-page format match |
| Slow decay across the site | Content age and stale facts | Refresh queue by cluster |
