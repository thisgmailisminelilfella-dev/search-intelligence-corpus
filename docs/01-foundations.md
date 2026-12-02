# Part I — Foundations of Search and Machine Retrieval

Everything in SEO, AEO and GEO rests on the same substrate: documents are discovered, fetched, parsed, represented, stored, retrieved, scored and presented. The disciplines differ in which stage they influence and what they count as success. This part establishes the machinery precisely enough that later recommendations can be derived rather than memorised.

A warning about vocabulary. Practitioners say "the algorithm" as if there were one object. There is no single algorithm. There is a pipeline of many systems, each with its own failure modes, and a page can be excluded at any stage. Diagnosis almost always begins with the question: *at which stage is this page failing?*

---

## 1.1 The retrieval problem

### 1.1.1 Documents, queries, relevance

An information retrieval (IR) system stores representations of documents and, given a query, returns a ranked list of documents judged relevant. For a query $q$ and document collection $D$, the system estimates a relevance score $s(q, d)$ for each $d \in D$ and orders by that score.

Three distinctions matter in practice:

- **Topical relevance** — is the document about the query's subject?
- **Intent satisfaction** — does the document do what the user wants done (learn, compare, buy, navigate, verify)?
- **Quality and trust** — is the document a reliable, original, well-produced source for this subject?

Classical search engines score all three with different subsystems. Generative systems inherit the first two from retrieval and add a fourth: **usability as grounding** — can a passage from this document be lifted into a fluent, correct, attributable answer?

### 1.1.2 Lexical retrieval and BM25

Lexical retrieval matches terms. The canonical scoring function is BM25, which weights:

- **Term frequency (TF)** with saturation — the tenth occurrence of a term adds far less than the second.
- **Inverse document frequency (IDF)** — rare terms are more discriminative.
- **Document length normalisation** — long documents do not win merely by containing more words.
- **Field boosts** — a term in a title or heading may count more than in body text.

BM25 remains competitive and is still a component of production hybrid systems because it is cheap, interpretable and excellent at exact-match queries (product codes, names, error strings, statutory references).

**Practical implication:** exact terminology matters. If users search "INP" and the page only says "responsiveness metric", lexical retrieval may miss it. Synonym coverage is not decoration; it is recall insurance.

### 1.1.3 Semantic retrieval and embeddings

Dense retrieval encodes queries and documents as vectors and ranks by similarity (commonly cosine). It generalises across vocabulary — "how do I stop my site being slow on phones" can match a document about mobile performance — but can lose precision on identifiers, negations and rare entities.

Modern systems are typically **hybrid**: lexical candidate generation, dense candidate generation, then fusion (e.g. reciprocal rank fusion) and reranking.

### 1.1.4 Passage-level retrieval

Documents are not retrieved whole in modern pipelines. They are chunked into passages, sections or windows, and relevance is estimated at that granularity. Google has documented passage ranking as a system that understands individual passages to better determine a page's relevance; generative systems routinely retrieve at chunk level.

**Practical implication (shared by AEO and GEO):** a page's relevance is the relevance of its best passage, but its *eligibility to be cited* often depends on the page's overall quality and the passage's self-sufficiency. A strong answer buried in a weak page underperforms a strong answer in a strong page.

### 1.1.5 Reranking

First-stage retrieval optimises recall; reranking optimises precision. Cross-encoders or LLM-based rerankers read query and passage jointly and produce finer relevance judgements. Rerankers combine topical relevance, answer-likeness and often source quality.

**Practical implication:** rerankers see text, not your brand. A passage that states its answer explicitly and early survives reranking better than one that builds to the point across 900 words.

### 1.1.6 Evaluation metrics practitioners should know

| Metric | Measures | Why it matters to a publisher |
|---|---|---|
| Precision@k | Share of top-k results that are relevant | Noise in the top results |
| Recall@k | Share of all relevant documents retrieved in top k | Whether you are in the candidate set at all |
| MRR | Mean reciprocal rank of the first relevant result | How early the first good answer appears |
| NDCG@k | Graded relevance discounted by position | Overall ranking quality with partial relevance |
| MAP | Precision averaged across recall levels | Stability across query sets |

For generative systems, additional metrics exist:

| Metric | Definition | Caution |
|---|---|---|
| Citation rate | Share of answers citing the domain | Varies by query class, locale, personalisation |
| Citation share | Share of citations in one answer belonging to a domain | Bing reports this in Webmaster Tools; definitions differ across tools |
| Position-adjusted visibility | Weighted credit for citation position and length | The GEO paper's PAWC-style metric; sensitive to weighting |
| Grounding faithfulness | Whether the answer's claims are supported by cited sources | Requires human or model-assisted judgement |
| Answer accuracy | Whether the answer is factually correct | Distinct from faithfulness: an answer can faithfully reproduce a wrong source |

Do not treat any single metric as the objective. Citation without accuracy harms the brand; accuracy without citation produces no traffic.

---

## 1.2 Crawling

### 1.2.1 Discovery

A crawler learns about URLs from:

1. **Links** in already-crawled documents (the primary mechanism).
2. **XML sitemaps** submitted or discovered via `robots.txt`.
3. **Redirects** and HTTP headers (`Link:`).
4. **Feeds** (RSS/Atom) for time-sensitive content.
5. **Direct submission** APIs (IndexNow, Bing URL Submission; Google retired its sitemap ping endpoint in 2023 and relies on sitemaps plus organic discovery).
6. **Historical crawl state** — previously known URLs are re-fetched.

**Practical implication:** orphan pages (no internal links) are discovered slowly or not at all, even when in a sitemap. Sitemaps are a hint, not a guarantee.

### 1.2.2 Fetching and politeness

Crawlers respect:

- `robots.txt` (RFC 9309), fetched per host, with longest-match and wildcard semantics.
- HTTP status codes and `Retry-After`.
- Rate limits inferred from response latency and error rates.
- `Crawl-delay` (honoured by some crawlers, ignored by Google).

`robots.txt` is voluntary but honoured by major crawlers; blocking the crawler removes content from the index. It is not an access-control mechanism; it is a crawling preference. Content that must not be public belongs behind authentication.

### 1.2.3 Crawl budget

"Crawl budget" is the colloquial name for the rate and volume at which a site is crawled. It is a function of:

- **Host load capacity** — how much traffic the site can absorb without degradation.
- **Perceived value** — historical quality, freshness, link equity and popularity.
- **URL inventory size and quality** — how many URLs exist, how many are duplicates, how many are low-value.
- **Response health** — 5xx errors, timeouts and slow responses throttle crawling.

Crawl budget only matters when a site has more URLs than the crawler is willing to fetch. For a 40-page brochure site it is irrelevant; for a marketplace with four million faceted URLs it is the central technical problem.

### 1.2.4 Crawl efficiency diagnostics

Use server logs, not intuition. Core measurements:

1. **Crawl requests per day by user agent** — absolute volume and trend.
2. **Status code distribution** — what share of crawler requests hit 200, 301, 404, 5xx.
3. **Response time distribution** — p50, p95, p99 for crawler requests.
4. **Unique URLs crawled versus unique URLs in inventory** — coverage over time.
5. **Crawl waste ratio** — requests to URLs that cannot rank (parameters, internal search, paginated duplicates, session IDs).
6. **Discovery latency** — time from publication to first crawl, measured on a sample of new URLs.
7. **Rendering cost** — share of crawl that requires rendering.

A worked example of the reasoning: if 62% of crawler requests hit URLs with `?filter=` parameters that canonicalise elsewhere, the site is spending most of its crawl budget on duplicates. The remedy is not "increase crawl budget" but "reduce the URL space": robots rules for low-value parameters, `noindex` on thin facet combinations, and internal links that point to canonical URLs.

### 1.2.5 Sitemaps

Rules that hold across engines:

- Only include canonical, indexable, 200-status URLs.
- Keep `lastmod` truthful; fabricated values teach crawlers to ignore the field.
- Split large sitemaps at 50,000 URLs / 50 MB uncompressed.
- Use a sitemap index for sites with many sitemaps.
- Exclude redirects, 404s and `noindex` URLs.
- For news, use Google News sitemaps with accurate publication dates.

---

## 1.3 Rendering

### 1.3.1 The rendering pipeline

When a crawler encounters JavaScript-dependent content, it may queue the URL for rendering in a headless browser. Google documents a rendering phase in its indexing pipeline; practical consequences are latency and fragility.

Core facts:

- **Raw HTML is parsed first.** Content in the initial HTML is discovered earlier and more reliably.
- **Rendering is deferred and can fail.** Errors, blocked resources or heavy client-side logic can leave the renderer with an empty shell.
- **Resources must be crawlable.** If `robots.txt` blocks JS or CSS, the renderer cannot execute the page correctly. Google explicitly recommends allowing Googlebot to fetch render-blocking resources.
- **Rendered links are followed, but with delay.** Client-side routes may be discovered later than server-rendered links.
- **Two-wave indexing** (a practitioner term, not an official guarantee) describes the observable pattern: initial HTML is indexed, then rendered HTML replaces it. The window can be hours to weeks.

### 1.3.2 Rendering decision framework

| Content type | Recommended rendering | Reason |
|---|---|---|
| Article, product, documentation body text | Server-side or static | Must be in raw HTML for reliable indexing and AI retrieval |
| Navigation and internal links | Server-rendered `<a href>` | Link discovery should not depend on JS |
| Metadata (title, canonical, hreflang, structured data) | Server-rendered | Must be present in the initial response |
| Personalised recommendations | Client-side, isolated | Not indexable content; keep out of the main content flow |
| Interactive tools | Hybrid: static shell plus progressive enhancement | Preserve crawlable explanatory text |

### 1.3.3 Diagnosing rendering failures

1. Fetch the URL with JavaScript disabled (`curl`, or a crawler that does not execute JS). Compare to the rendered DOM.
2. In Search Console, use URL Inspection → tested page → HTML versus screenshot versus rendered HTML.
3. Check the Crawl stats and Page indexing reports for rendering-related exclusions.
4. Inspect the browser console for errors under a mobile user agent with a throttled CPU.
5. Verify that JS and CSS are not blocked by `robots.txt` or a WAF rule that treats headless browsers as bots.
6. Confirm that content does not depend on user interaction (tabs, accordions that only mount on click). Content behind interaction is often not rendered.

---

## 1.4 Indexing

### 1.4.1 Selection, not ingestion

Being crawled is not being indexed. Engines select which documents to store and serve based on:

- **Uniqueness** — near-duplicates are clustered; one representative is retained.
- **Quality** — thin, spammy or low-value pages may be crawled but not indexed.
- **Utility** — pages that duplicate a better page on the same site may be dropped.
- **Technical eligibility** — status code, meta robots, canonical, content type.

Google's documentation states plainly that indexing is not guaranteed even when all requirements are met. That is not evasion; it is an accurate description of a selection system.

### 1.4.2 Canonicalisation

Canonicalisation is choosing one URL to represent a set of duplicate or near-duplicate URLs. When expressed via `rel=canonical`, it is *signal aggregation*, not a directive.

Signals used:

- `rel=canonical` (HTML `link`, HTTP `Link` header)
- Redirects (301/308)
- Sitemap inclusion
- Internal linking patterns
- Content similarity
- URL structure and parameters
- `hreflang` clustering (for locale variants)
- Historical crawl and click data

Rules for robust canonicalisation:

1. Self-reference every indexable page's canonical.
2. Use absolute URLs.
3. Never canonicalise to a redirect, a 404, a `noindex` page or a blocked URL.
4. Keep canonical and `hreflang` consistent: each language version self-canonicalises and cross-references the others.
5. Avoid conflicting signals (canonical says A, sitemap says B, internal links say C).
6. For paginated series, self-canonicalise each page rather than pointing all pages at page 1 (a long-standing `[DISPUTED]` area; Google has said rel=next/prev is not used, and pointing page 2+ at page 1 can hide deep items).

### 1.4.3 Index bloat and index starvation

Two opposite failures:

- **Index bloat:** many low-value URLs indexed (faceted navigation, tag archives, internal search results, thin location pages). Dilutes site-level quality signals and wastes crawl.
- **Index starvation:** valuable URLs not indexed because crawl is consumed by junk, or internal linking is too shallow.

Diagnostic: compare the count of indexable URLs in your inventory with the count reported in the engine's index-status report, then sample 200 URLs across templates and check coverage. The pattern of exclusions by template tells you which failure you have.

### 1.4.4 Freshness and re-crawl

Freshness systems determine when to re-fetch and how to weight recency. Signals include:

- `lastmod` in sitemaps (if trustworthy)
- Actual change detection (content hashing)
- Link velocity and mentions
- Query demand (news, trending topics)
- Historical change frequency per URL

**Practical implication:** updating a page meaningfully (new facts, new sections, corrected data) triggers re-evaluation; changing a date stamp alone does not, and is a recognised anti-pattern.

### 1.4.5 Structured representations

Beyond text, engines store:

- **Entities and knowledge-graph links** (people, organisations, places, products)
- **Structured data** (Schema.org JSON-LD) for rich results and entity disambiguation
- **Media metadata** (image alt text, video transcripts, duration, thumbnails)
- **Language and locale signals** (`lang`, `hreflang`)

Structured data is not a ranking factor in the naive sense, but it improves understanding and eligibility for enhanced presentations, which affect click-through and, indirectly, engagement signals.

---

## 1.5 Ranking

### 1.5.1 The ranking pipeline

A simplified but accurate model:

1. **Query understanding** — spelling correction, tokenisation, entity recognition, intent classification, query rewriting and expansion.
2. **Candidate retrieval** — lexical and dense retrieval over the index, plus specialised indices (local, images, video, news, shopping, knowledge graph).
3. **Scoring** — hundreds of signals: relevance, quality, links, freshness, locality, language, page experience, safety.
4. **Reranking** — finer models reorder top candidates.
5. **SERP assembly** — results combined with features (snippets, PAA, images, maps, shopping, AI overviews), deduplicated, diversified and personalised.
6. **Presentation** — titles, snippets, breadcrumbs and rich-result rendering are generated.

Each stage can suppress a page. A topically perfect page served with a 500 error never reaches stage 2.

### 1.5.2 What Google documents about its systems

Google publishes a guide to ranking systems. As of late 2026 it describes systems including (names as documented):

| System | Documented function |
|---|---|
| BERT | Understands how word combinations express meaning and intent |
| RankBrain | Relates words to concepts; helps with unfamiliar queries |
| Neural matching | Matches concepts in queries and pages |
| Passage ranking | Understands individual passages to judge page relevance |
| MUM | Multilingual multimodal understanding; documented as used for specific applications rather than general ranking |
| Link analysis / PageRank | Uses links to estimate importance and relationships |
| Reviews system | Evaluates review quality on review-oriented content |
| Original content systems | Prioritises original reporting and identifies primary sources |
| Freshness systems | Prefer recent content where recency matters |
| Deduplication | Collapses near-duplicate results |
| Site diversity | Limits dominance of a single site in a result set |
| Exact-match domain system | Prevents over-rewarding keyword-matching domains |
| Spam detection / removal-based demotion | Detects and demotes spam |
| Crisis information systems | Surfaces authoritative content in crisis queries |
| Local news systems | Surfaces local news |
| Reliable information systems | Surfaces authoritative content on sensitive topics |

Google also states that the **Helpful Content System** was folded into core ranking systems in March 2024 and now appears in the archived section. Materially, the intent behind it — rewarding people-first content — persists inside core ranking.

**Do not invent ranking factors.** Google has repeatedly denied that many commonly cited factors exist as standalone signals (for example direct use of Google Analytics data or Chrome data for ranking). Absence of a documented factor is not proof of absence, but claims of factors should be labelled `[HYPOTHESIS]` unless documented or experimentally demonstrated.

### 1.5.3 Query intent classes

| Class | User goal | Typical SERP composition | Content that wins |
|---|---|---|---|
| Informational | Learn or understand | AI overview, PAA, articles, videos | Explanations, definitions, tutorials |
| Navigational | Reach a specific site | Brand result, sitelinks | The brand's own pages |
| Commercial investigation | Compare before buying | Reviews, comparisons, listicles, shopping units | Comparative analysis, hands-on evidence |
| Transactional | Buy or act | Product pages, shopping ads, local pack | Product/service pages with clear conversion paths |
| Local | Find nearby | Map pack, local profiles | Local landing pages with consistent NAP |
| Transactional-local | Act nearby | Map pack plus booking | Location pages with hours and availability |

Intent classification errors are the most common strategic failure in SEO. A page optimised for "what is X" cannot satisfy "best X for Y" no matter how well it ranks, because the SERP is composed differently and the user's task is different.

### 1.5.4 SERP features as ranking outcomes

Features are rarely separate competitions; they are presentations of ranked results. A featured snippet is usually drawn from a page ranking in the top 10. People Also Ask draws from ranked pages and query expansions. AI Overviews draw from ranked results plus fan-out queries.

**Practical implication:** you rarely optimise for a feature directly. You earn eligibility by ranking, then improve extractability.

---

## 1.6 Answer engines

An answer engine is any system whose primary output is a direct answer rather than a list of links. The category includes:

- **SERP answer features** (featured snippets, PAA, knowledge panels, local packs, calculators, sports scores).
- **Voice assistants** (which consume SERP answer features and knowledge graphs).
- **Dedicated answer products** (Perplexity, ChatGPT Search, Copilot, Gemini, AI Mode).
- **Vertical answer systems** (weather, finance, health panels).

Two mechanisms dominate:

1. **Extraction** — a passage is selected from an indexed document and displayed, usually with attribution.
2. **Synthesis** — multiple passages are combined and rewritten, with citations.

Extraction favours explicit, well-structured, self-contained answers. Synthesis favours retrievability, corroboration and clean chunk boundaries. Both favour trust.

---

## 1.7 Generative search systems

### 1.7.1 What a language model does and does not do

A large language model predicts the next token given a context. It does not hold a database of facts; it holds statistical regularities that encode a compressed, lossy representation of training data. Consequences:

- It can produce fluent, confident, wrong output (hallucination).
- It has a knowledge cutoff unless given retrieval or tools.
- It is sensitive to prompt phrasing and context order.
- It cannot verify its own claims without external evidence.

### 1.7.2 Retrieval-augmented generation (RAG)

RAG (also called grounding) supplies the model with retrieved documents at inference time. A typical pipeline:

1. **Query processing** — rewrite, expand, classify.
2. **Retrieval** — hybrid search over an index (web index, vector store or both).
3. **Reranking** — select the most relevant passages.
4. **Context assembly** — pack passages within a token budget.
5. **Generation** — produce an answer conditioned on the passages.
6. **Attribution** — attach citations to claims or passages.
7. **Post-processing** — safety filters, formatting, follow-up suggestions.

Google documents that AI Overviews and AI Mode use retrieval-augmented generation over the Search index, with **query fan-out**: the model issues multiple related queries to gather subtopics. Google's own example: for "how to fix a lawn that's full of weeds", fan-out queries might include "best herbicides for lawns", "remove weeds without chemicals" and "how to prevent weeds in lawn".

### 1.7.3 Query fan-out and its consequences

Fan-out means one user query becomes many retrieval queries. Consequences for publishers:

- **Sub-topic coverage matters more than exact-match targeting.** To be retrieved for fan-out queries, cover the sub-questions.
- **Long-tail pages can be retrieved even when the head term is competitive.** A page about "removing weeds without chemicals" can be pulled into an answer about weed removal generally.
- **Comparison and list formats are heavily retrieved** because fan-out queries are often comparative.
- **Entity clarity helps**: fan-out queries frequently name entities, products, places and attributes.

`[CONFIRMED]` for Google's own description of fan-out; `[HYPOTHESIS]` for precise fan-out behaviour per query class on other platforms.

### 1.7.4 Citation selection

Publicly documented citation logic is limited. What is documented or strongly supported:

- Citations link to pages used as grounding `[CONFIRMED for Google, OpenAI, Perplexity at the level of "sources used"]`.
- Pages must be crawlable and indexable to be eligible `[CONFIRMED]`.
- Blocking a search crawler removes eligibility for that platform's answers `[CONFIRMED by vendor documentation]`.
- Citation counts vary by query class, and answer engines cite a small number of sources per answer `[STRONG]`.

What is not documented: the exact ranking of candidate sources inside the generative pipeline, the weight of freshness, the treatment of paywalled content, and the degree of personalisation. Treat vendor claims about "how to get cited" with suspicion unless reproducible.

### 1.7.5 Faithfulness versus accuracy

- **Faithfulness**: the answer is supported by the cited passages.
- **Accuracy**: the answer is true.

A system can be faithful to a wrong source. Publishers therefore have a dual obligation: be retrievable, and be correct. Correcting errors on your own pages is a GEO intervention, because a model may ground on your text and propagate the error.

---

## 1.8 The shared substrate and the points of divergence

| Stage | SEO lever | AEO lever | GEO lever |
|---|---|---|---|
| Discovery | Links, sitemaps | Same | Same plus AI crawler allowances |
| Crawling | robots.txt, speed, status codes | Same | Same plus per-bot policy and WAF allowances |
| Rendering | SSR/SSG, crawlable resources | Same | Same plus clean text extraction |
| Indexing | Canonicals, quality, uniqueness | Same | Same plus chunk-level clarity |
| Retrieval | Keywords, entities, links | Question phrasing, passage relevance | Fan-out coverage, entity clarity, corroboration |
| Ranking | Quality, links, experience | Answer-likeness, structure | Source quality, recency, corroboration |
| Presentation | Title, snippet, rich results | Direct answer formatting | Quotable, self-contained claims |
| Measurement | Rankings, clicks, conversions | Feature ownership, zero-click share | Citations, share of voice, referrals |

The substrate is shared; the objective function is not. A recommendation that improves one and degrades another must be evaluated against the business goal, not against a generic best practice.

---

## 1.9 Foundational reasoning checklist

Before analysing any site, establish:

1. **What is the site's unit of value?** A page, a product, a booking, a lead, a subscription, an ad impression?
2. **Which surfaces matter commercially?** Ranked results, AI answers, local pack, shopping, video, app store?
3. **Which stage is failing?** Crawl, render, index, rank, extract, cite?
4. **What is the evidence?** Logs, index status, rank data, citation data, analytics, or anecdote?
5. **What would change your mind?** If no observation could falsify the hypothesis, it is not a diagnosis.

These five questions recur throughout the document. They are the difference between a recommendation and a guess.
