# Part XII — Evaluation (1 of 3)

## Test bank: foundations and technical scenarios

Answer before reading the answer key. Questions are designed to discriminate between recall and reasoning.

---

## 22.1 Foundation (20 questions)

1. What are the three stages of Google Search, and which one is not guaranteed?
2. What does BM25 reward, and what does it fail at?
3. What is passage-level retrieval, and why does it matter for AEO?
4. What is precision@k versus recall@k, and which does reranking improve?
5. What are the minimum technical requirements for a page to be eligible for Search results?
6. What is the difference between crawling and indexing?
7. Why is `Disallow` plus `noindex` self-defeating?
8. What does the longest-match rule in robots.txt mean?
9. What is crawl budget a function of, and when is it irrelevant?
10. What are LCP, INP and CLS thresholds, and which metric replaced FID?
11. What is the difference between a 301 and `rel=canonical`?
12. What does Google say about llms.txt and Search?
13. Which crawler does OpenAI use for search versus training?
14. Which crawler does Perplexity use for search, and what does it still index when blocked?
15. What is query fan-out, and what does it imply for content coverage?
16. What is the difference between faithfulness and accuracy in a grounded answer?
17. What does the Search generative AI control govern, and what does it not govern?
18. What is the difference between Google-Extended and Googlebot?
19. What does the Helpful Content System's integration into core ranking mean in practice?
20. What are the four SEO failure classes?

### Answer key (summarised)

1. Crawling, indexing, serving; indexing is not guaranteed.
2. Term frequency, rarity and length normalisation; fails on semantics and synonyms.
3. Retrieval at section granularity; AEO and GEO operate at passage level.
4. Precision is relevance share in top-k; recall is coverage of relevant items; reranking improves precision.
5. Crawlable, 200 status, indexable content.
6. Crawling is fetching; indexing is selection and storage for serving.
7. The crawler cannot fetch the page, so it never sees the directive.
8. The most specific matching rule applies; on a tie, allow wins (Google).
9. Importance, freshness and inventory size; irrelevant when inventory is small.
10. LCP 2.5 s, INP 200 ms, CLS 0.1 at p75; INP replaced FID.
11. 301 removes and consolidates; canonical indicates a representative URL.
12. Google Search does not use it.
13. OAI-SearchBot versus GPTBot.
14. PerplexityBot; it may still index domain, headline and a brief summary.
15. One query expands into related sub-queries; cover sub-questions to be retrieved.
16. Faithfulness means supported by cited sources; accuracy means true.
17. Inclusion in AI Overviews, AI Mode and generative Discover features; not training or general ranking.
18. Google-Extended governs training/grounding for certain Gemini products; Googlebot crawls for Search.
19. The intent persists inside core ranking; no separate helpful-content classifier to "fix".
20. Eligibility, relevance, quality/trust, presentation.

---

## 22.2 Technical scenarios (10)

**T1.** A product template returns 200, has a canonical to itself, is not blocked, but shows no content in the URL Inspection screenshot. Diagnose and list three checks.

**T2.** A site's crawl log shows 70% of requests to `?sort=` and `?page=` URLs. What is happening and what are two remedies?

**T3.** A site moved from `http://www` to `https://` and lost rankings for two weeks. List the four most likely causes.

**T4.** Search Console shows 40,000 indexed URLs; the sitemap contains 90,000. What are three explanations?

**T5.** A blog's posts are indexed but never appear as featured snippets, while competitors do. Give three tests.

**T6.** A local business has a verified profile but does not appear in the map pack for its main service. Give four checks.

**T7.** An ecommerce site's category pages outrank its product pages for product queries. What is the likely cause and fix?

**T8.** After a release, all pages show the correct title in the browser but the wrong title in search results. What happened?

**T9.** An international site serves English content to German users. Which three configurations do you inspect?

**T10.** A site is cited in Perplexity but not in Google AI Overviews. Give four explanations and how to test each.

### Model answers (abbreviated)

**T1.** Client-side rendering failure; blocked JS/CSS; WAF blocking API; content behind interaction; hydration removing content. Check raw HTML, network waterfall, robots.txt, renderer IP allowlist.

**T2.** Faceted navigation exposed to crawlers, wasting crawl on duplicates. Remedies: robots rules or `noindex` on low-value facets, consolidate with canonical, remove internal links to non-canonical facets.

**T3.** Missing redirects; redirect chains; canonical still pointing to old host; internal links to old URLs; analytics/tag changes; HSTS or certificate issues.

**T4.** Canonicalised duplicates; `noindex` pages in sitemap; URLs not discovered; crawl budget limits; sitemap includes redirects.

**T5.** No explicit answer; wrong format; competitor ranks higher; snippet disabled; passage not self-contained. Test by adding an answer-first paragraph, matching format, and re-crawling.

**T6.** Category mismatch; NAP inconsistency; proximity; prominence/reviews; profile completeness; service-area settings.

**T7.** Category content matches commercial-investigation intent better; products may be thin. Fix by strengthening product pages and differentiating category intent.

**T8.** Hydration or client-side title rewriting; server HTML differs from rendered DOM. Check raw HTML and the metadata API.

**T9.** `hreflang`, canonical, `lang` attribute, CDN/geo redirection, and content negotiation.

**T10.** Index status in Google; ranking for the query; snippet eligibility; content accessibility; platform-specific controls; query class differences. Test in order, cheapest first.
