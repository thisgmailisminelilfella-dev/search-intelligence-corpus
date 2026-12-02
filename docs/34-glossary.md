# Part XIV — Glossary

Definitions are operational: they state what the term does, not only what it is called. Where a term is contested, the entry says so.

---

## A

**AEO (Answer Engine Optimization).** The practice of increasing the likelihood that a page's passage is selected, extracted and presented as an answer. Distinct from SEO (ranking) and GEO (generative citation).

**AI Overview.** A generated summary shown for some Google queries, with links to supporting pages. Uses retrieval-augmented generation over the Search index and query fan-out.

**AI Mode.** Google's conversational search experience for complex or comparative queries, supporting follow-ups.

**Anchor text.** The visible text of a link. Provides context about the target; manipulative patterns are a spam signal.

**Answer engine.** Any system whose primary output is a direct answer rather than a ranked list.

**Answer-first.** A writing pattern in which the answer appears in the first sentence after a heading, followed by mechanism and qualification.

## B

**BERT.** A transformer language model used by Google Search to understand how word combinations express meaning and intent.

**BM25.** A lexical ranking function combining term frequency saturation, inverse document frequency and document length normalisation.

**Bingbot.** Microsoft's crawler, which builds the Bing index used by Copilot and partner surfaces.

## C

**Canonicalisation.** The process of choosing one URL to represent duplicate or near-duplicate URLs. Implemented via `rel=canonical`, redirects and signal aggregation.

**ClaudeBot / Claude-SearchBot / Claude-User.** Anthropic's training, search-indexing and user-triggered crawlers respectively. Anthropic states they honour robots.txt.

**Citation share.** A domain's share of citations for a given grounding query. Reported by Bing Webmaster Tools among others.

**Cloaking.** Serving different content to crawlers and users to manipulate ranking. A spam policy violation.

**Core Web Vitals.** Google's page-experience metrics: LCP, INP, CLS, assessed at the 75th percentile.

**Crawl budget.** The rate and volume at which a host is crawled, driven by demand signals and host capacity.

**Crawl-delay.** A robots.txt directive requesting slower crawling; honoured by some crawlers, ignored by others.

## D

**Dense retrieval.** Retrieval using vector representations and similarity, generalising across vocabulary.

**Disavow.** A tool for indicating links you do not wish to be considered. Used for clear toxicity only.

**Doorway page.** A page created to rank for similar queries and route users to a destination. A spam policy violation.

## E

**E-E-A-T.** Experience, expertise, authoritativeness and trust. A quality framework referenced in Google's guidance, not a numeric score.

**Embedding.** A vector representation of text, used for semantic retrieval.

**Entity.** A distinct thing (person, place, product, organisation, concept) that can be described and related.

**Extraction.** Selecting a passage from an indexed document and presenting it, usually with attribution.

## F

**Fan-out (query fan-out).** Generating multiple related sub-queries to gather information for a generated answer.

**Featured snippet.** An extracted answer shown above organic results, with a link to the source.

**FID.** First Input Delay. Retired as a Core Web Vital in 2024 and replaced by INP.

**Freshness.** Systems and signals that prefer recent content where recency matters.

## G

**GEO (Generative Engine Optimization).** The practice of increasing the likelihood that content is retrieved, used as grounding and cited (or accurately represented) by generative systems.

**Google-Extended.** A robots.txt token controlling use of content for training and grounding of certain Gemini products. Not a Search ranking signal.

**Googlebot.** Google's crawler for Search.

**GoogleOther.** A crawler for non-Search uses such as research and development.

**GPTBot.** OpenAI's crawler for content that may train foundation models.

**Grounding.** Supplying retrieved documents to a model at inference time; also called retrieval-augmented generation.

## H

**Hallucination.** Fluent output that is not supported by evidence or is factually wrong.

**Headless rendering.** Fetching and executing a page in a browser without a visible interface, used by crawlers to see JavaScript content.

**Hreflang.** Markup declaring language and regional variants of a page, with reciprocal references.

**Hybrid retrieval.** Combining lexical and dense retrieval, often with rank fusion.

## I

**Index bloat.** Large numbers of low-value URLs indexed, diluting quality signals and wasting crawl.

**Index starvation.** Valuable URLs not indexed because crawl is consumed elsewhere or discovery is weak.

**IndexNow.** A protocol for instantly notifying participating search engines of URL changes.

**INP.** Interaction to Next Paint. A Core Web Vital measuring responsiveness across interactions.

**Intent.** The task a user is trying to complete with a query.

## J

**JSON-LD.** A structured-data format embedded as JSON, recommended for Schema.org markup.

## K

**Knowledge graph.** A structured collection of entities and relationships used to answer questions and disambiguate.

**Knowledge panel.** A SERP feature presenting entity facts from the knowledge graph.

## L

**LCP.** Largest Contentful Paint. A Core Web Vital measuring when the largest visible element renders.

**Lexical retrieval.** Retrieval based on term matching, typically scored with BM25.

**Link equity.** The ranking value transferred through links, modulated by source and context.

**llms.txt.** A proposed Markdown index of key pages for language models. Google states Search does not use it; it grants and blocks nothing.

## M

**Manual action.** A human-applied penalty for policy violations, reported in Search Console.

**MUM.** Google's multimodal multilingual model, documented as used for specific applications rather than general ranking.

## N

**Neural matching.** A system that matches concepts in queries and pages.

**noindex.** A directive preventing a page from being indexed, effective only if the crawler can fetch the page.

**nofollow.** A link attribute signalling that a link is not endorsed. Since 2019 a hint for Google rather than a directive.

## O

**OAI-SearchBot.** OpenAI's crawler for surfacing sites in ChatGPT search results.

**Original content system.** Google's system for prioritising original reporting and identifying primary sources.

## P

**Page experience.** A grouping of experience signals including Core Web Vitals, used by ranking systems.

**Passage ranking.** A system that understands individual passages to judge page relevance.

**PerplexityBot / Perplexity-User.** Perplexity's search crawler and user-triggered fetcher respectively.

**PAA (People Also Ask).** A SERP feature presenting related questions that expand into answers.

**Precision / recall.** Share of retrieved results that are relevant, and share of relevant results that are retrieved.

## Q

**Query understanding.** Interpreting spelling, entities, intent and constraints before retrieval.

**Query fan-out.** See fan-out.

## R

**RAG (retrieval-augmented generation).** Generating an answer conditioned on retrieved documents.

**RankBrain.** Google's machine-learning system relating words to concepts, documented as helping with unfamiliar queries.

**Reranking.** A second-stage scoring of retrieved candidates for precision.

**Robots.txt.** A per-host file expressing crawling preferences under RFC 9309; voluntary but honoured by major crawlers.

## S

**Scaled content abuse.** Generating many pages primarily to manipulate rankings without added value, regardless of production method.

**Schema.org.** A shared vocabulary for structured data on the web.

**Search Console.** Google's first-party tool for index status, query performance, crawl stats and manual actions.

**SERP feature.** A presentation in search results beyond the ten blue links, such as snippets, PAA, packs or AI overviews.

**Site diversity.** A ranking system that limits dominance of a single site in a result set.

**Soft 404.** A page returning 200 but presenting not-found content; treated as a 404.

**Structured data.** Machine-readable markup describing entities, attributes and relationships.

**Synthesis.** Generating an answer by combining multiple retrieved passages, with citations.

## T

**Topical authority.** A practitioner term for the observable advantage of comprehensive, interlinked coverage. Not a documented metric.

**TTFB.** Time to first byte; a server-response measure.

## U

**UGC.** User-generated content; also a link attribute value.

**Universal search.** The integration of vertical results (images, video, news, local, shopping) into a single results page.

## V

**Voice search.** Querying by speech, typically answered with a single spoken result.

## W

**Web Rendering Service.** Google's rendering component that executes JavaScript during indexing.

**White-hat / black-hat.** Descriptions of compliance with search policies. Useful as shorthand, misleading as a binary: most work is compliant optimisation, and the interesting question is evidence, not colour.

## X

**X-Robots-Tag.** An HTTP header equivalent of robots meta directives.

## Z

**Zero-click.** A search outcome in which the user's need is satisfied on the results page without a click. A design outcome of answer features, not a failure of SEO.
