# Part IV — GEO (1 of 6)

## Generative retrieval, grounding and citation

Generative Engine Optimization is the discipline of being retrieved, used and cited by systems that synthesise answers. Its mechanics differ from ranking in three ways: retrieval happens per sub-query rather than per page, selection happens at passage level, and presentation is compressed into a few citations.

---

## 4.1 The generative pipeline

1. **Interpret** the query: intent, entities, constraints, expected answer type.
2. **Expand**: generate related sub-queries (query fan-out).
3. **Retrieve**: hybrid search across a web index and sometimes partner data.
4. **Rerank**: score passages for relevance, quality and answer-likeness.
5. **Assemble**: pack selected passages into a context window.
6. **Generate**: write an answer conditioned on those passages.
7. **Attribute**: attach citations to claims or sources.
8. **Present**: render the answer with links, follow-ups and sometimes images.

Every stage is a filter. A page can fail at any one of them, and the failure modes differ.

---

## 4.2 Query fan-out

Google documents fan-out for AI Overviews and AI Mode: the model issues multiple related searches to gather subtopics. Google's example for "how to fix a lawn that's full of weeds" includes "best herbicides for lawns", "remove weeds without chemicals" and "how to prevent weeds in lawn".

### 4.2.1 Why fan-out changes strategy

- **You are retrieved for sub-queries, not only the head query.** A page that answers one sub-question well can be cited even if it never ranks for the head term.
- **Coverage beats exact matching.** A cluster that covers the fan-out set is more retrievable than a single optimised page.
- **Comparison and list formats are frequently retrieved** because fan-out queries are often comparative or enumerative.
- **Entities and attributes matter**: fan-out often asks about specific products, places, prices or conditions.

`[CONFIRMED]` for Google's description; `[HYPOTHESIS]` for precise fan-out patterns on other platforms.

### 4.2.2 Designing for fan-out

1. Take a head query and enumerate 10–20 plausible sub-queries (use PAA, autocomplete, forums).
2. Check which of your pages answer each sub-query explicitly.
3. Fill gaps with sections, not necessarily new pages.
4. Make each section self-contained so it can be retrieved alone.
5. Link sections to their canonical deeper page.

---

## 4.3 Chunking and passage retrieval

Generative systems split documents into chunks for retrieval. Chunk boundaries are usually structural: headings, paragraphs, list items, table rows.

### 4.3.1 What makes a good chunk

- **Self-contained**: understandable without the preceding section.
- **Entity-explicit**: names the subject rather than using pronouns.
- **Complete**: answers the question it appears to answer.
- **Clean**: not interrupted by navigation, ads or boilerplate.
- **Attributable**: has a heading that identifies the topic.

### 4.3.2 Practical chunk design

- One idea per section, with a descriptive heading.
- Answer in the first sentence after the heading.
- Keep lists short and parallel.
- Put tables in HTML, not images.
- Avoid splitting a key fact across paragraphs.
- Repeat the entity name where a pronoun would otherwise appear.

This is also good writing. That overlap is not a coincidence: systems that retrieve passages reward prose that is clear when sampled.

---

## 4.4 Citation selection

### 4.4.1 What is documented

- Answers cite web pages used as grounding `[CONFIRMED at the level of "sources used"]`.
- Pages must be crawlable and indexable to be eligible `[CONFIRMED]`.
- Blocking the platform's search crawler removes eligibility `[CONFIRMED by vendor documentation]`.
- Vendors describe a small number of citations per answer `[STRONG]`.

### 4.4.2 What is not documented

- The exact scoring of candidate sources inside the pipeline.
- The relative weight of freshness, authority, corroboration and structure.
- How paywalled or login-gated content is treated.
- The degree of personalisation and localisation in citation choice.

Anyone claiming precise knowledge of these is inferring. Inference can be useful; it should be labelled.

### 4.4.3 What correlates with citation, in practice

From published studies and practitioner observation, the recurring correlates are:

| Factor | Evidence level | Note |
|---|---|---|
| Being in the underlying search index | Confirmed | Necessary condition |
| Ranking for the query or its fan-out | Strong | Retrieval is usually rank-based |
| Passage answers directly | Strong | Extraction favours explicit answers |
| Clear structure and headings | Strong | Chunk identification |
| Entity clarity | Strong | Disambiguation |
| Corroboration across sources | Experimental | Consistency across the web |
| Freshness | Disputed | Varies by query class |
| Domain authority | Strong | Source quality filtering |
| Structured data | Experimental | Aids accuracy, unclear effect on selection |

---

## 4.5 The GEO research base, honestly assessed

### 4.5.1 The original paper

Aggarwal et al., *GEO: Generative Engine Optimization* (KDD 2024), introduced a benchmark (GEO-bench) and tested nine content modifications for visibility in generative answers. Reported results included visibility improvements of up to roughly 40% on their metrics, with quotation addition, statistics addition, source citation and fluency optimisation performing well, and keyword stuffing performing worse than no optimisation.

### 4.5.2 Limitations that matter

- The engine was simulated, not the production systems of major vendors.
- Visibility was measured with bespoke metrics (position-adjusted word count, subjective impression).
- The corpus was the top Google results for each query, not the open web.
- Effects varied sharply by starting rank: lower-ranked sources gained most.

### 4.5.3 Replication

Subsequent benchmark work has reported much smaller or null effects for the same tactics on different engines and metrics. The honest position: `[DISPUTED]` whether specific on-page tactics reliably increase citation rates in production systems; `[STRONG]` that retrievability, clarity and source quality matter.

### 4.5.4 What to take from it

The paper's durable lessons are structural, not tactical: answers that contain specific, quotable, verifiable information are more useful to a synthesiser than vague prose. Statistics and quotations are proxies for specificity and evidence. Optimise for evidence, not for the tactic.
