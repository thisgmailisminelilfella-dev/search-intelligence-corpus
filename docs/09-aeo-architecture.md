# Part III — AEO (1 of 6)

## Answer engines, question behaviour and extraction

Answer Engine Optimization is the discipline of being selected as the answer. It is older than generative AI: featured snippets, knowledge panels, People Also Ask, local packs and voice responses have been answer surfaces for years. Generative systems added a new selection mechanism — synthesis — but did not replace extraction. Most AEO work still improves a page's chance of being the passage a system lifts.

---

## 3.1 What counts as an answer engine

| Surface | Output | Selection mechanism |
|---|---|---|
| Featured snippet | Extracted passage plus link | Passage relevance and structure |
| People Also Ask | Question and short answer | Question-answer pairing, page relevance |
| Knowledge panel | Entity facts | Knowledge graph |
| Local pack | Business listing | Local relevance, prominence, proximity |
| Voice assistant | Spoken answer | Snippet or knowledge graph |
| AI Overview | Synthesised summary plus links | Retrieval, fan-out, grounding |
| AI Mode | Conversational synthesis with links | Retrieval plus multi-turn reasoning |
| ChatGPT Search | Synthesised answer with citations | Search index plus model |
| Perplexity | Synthesised answer with numbered citations | Retrieval plus reranking |
| Copilot | Synthesised answer with citations | Bing index plus model |

These surfaces differ in mechanics, and optimisation for one does not automatically transfer. A page optimised for a featured snippet may be ignored by a generative system that prefers corroborated, multi-source evidence; a page cited by Perplexity may never appear in a Google snippet.

---

## 3.2 How extraction works

Extraction selects a span of text from a document and presents it, usually with attribution. The practical model:

1. The page must rank for the query, or be retrieved by the answer system.
2. A candidate passage must be identifiable: a heading, a list, a table row, a definition, a paragraph.
3. The passage must answer the query without requiring surrounding context.
4. The passage must be verifiable and consistent with the page's other claims.
5. Formatting must allow clean presentation.

Google has documented passage ranking as a system that understands individual passages to judge page relevance. It has also documented featured snippets as extracted content, with `data-nosnippet` and `max-snippet` controls available to publishers.

### 3.2.1 Passage self-containment

The single most useful AEO heuristic: **a passage should make sense if lifted out of the page**. That means:

- Name the subject instead of using "it" or "this".
- State the answer in the first sentence of the passage.
- Include units, conditions and dates where they change the meaning.
- Avoid anaphora that depends on the previous paragraph.

Compare:

> Weak: "It depends on the load. Usually you want to keep it under two seconds."
>
> Strong: "For most content sites, target a largest contentful paint under 2.5 seconds at the 75th percentile. Above 4 seconds, Google classifies the page as poor."

The strong version survives extraction. The weak version does not.

### 3.2.2 Answer placement

The answer should appear early in the section, ideally within the first 40–60 words after the heading, then be elaborated. This is not because engines count words, but because extraction favours spans that answer immediately and because readers leave when the answer is buried.

A reliable structure:

1. Heading phrased as the question.
2. One-sentence direct answer.
3. Two to four sentences of qualification and mechanism.
4. A list, table or example for depth.
5. A link to related questions.

---

## 3.3 Question behaviour

### 3.3.1 How questions differ from keywords

A keyword is a compressed demand signal. A question is a task with a missing piece. The differences matter:

- Questions contain **interrogatives** (what, how, why, when, which, who, can, does, is) that signal expected answer type.
- Questions often contain **constraints** (for beginners, in 2026, for small sites, without a plugin).
- Questions imply **answer shape**: a definition, a number, a procedure, a comparison, a yes/no with justification.
- Questions cluster into **decision journeys**: awareness, evaluation, purchase, troubleshooting.

### 3.3.2 Question discovery sources

| Source | What it reveals |
|---|---|
| People Also Ask | Adjacent questions the engine considers related |
| Autocomplete | Phrasing and modifiers |
| Related searches | Sibling intents |
| Reddit and forums | Real language, unmet needs |
| Support tickets and chat logs | Actual confusion |
| Sales calls | Objections and decision criteria |
| Internal site search | Gaps in current content |
| Search Console queries | Questions you already surface for |
| AI assistants | Hypotheses to validate |
| Reviews and Q&A sections | Product-level questions |

### 3.3.3 Question clustering method

1. Collect 200–1,000 candidate questions from the sources above.
2. Normalise phrasing (remove politeness, standardise entities).
3. Group by **answer type**: definition, number, procedure, comparison, cause, recommendation, yes/no.
4. Group by **journey stage**: problem awareness, solution awareness, product awareness, decision, post-purchase.
5. Group by **entity**: product, place, person, concept.
6. Identify the 20–40 clusters that map to your commercial surface.
7. For each cluster, decide the canonical answering page.

A cluster is not a page. One page can answer a cluster of closely related questions; separate pages should exist only where intent differs enough that a single page cannot satisfy both.

---

## 3.4 Query understanding in answer systems

Answer engines interpret queries more aggressively than classical search. They:

- Correct spelling and expand abbreviations.
- Detect entities and disambiguate them.
- Infer intent and expected answer type.
- Rewrite the query into retrieval-friendly forms.
- In generative systems, fan out into sub-queries.

Consequences for content:

- **Entity clarity beats keyword density.** Naming the entity precisely, with disambiguating context, helps the system resolve what you are talking about.
- **Answer-type signalling helps.** A heading that says "How long does X take" invites a duration answer; a heading that says "X vs Y" invites a comparison.
- **Explicit constraints help.** If your answer applies only to a subset (UK law, enterprise plans, adults), say so, or the system may over-generalise your claim.

---

## 3.5 Why AEO is not just "short paragraphs"

A common simplification says answer engines reward short paragraphs. The evidence is weaker than the advice implies. What matters:

- **Directness**: the answer appears early and explicitly.
- **Structure**: headings and lists make passages identifiable.
- **Completeness**: the passage covers the question's implicit sub-parts.
- **Consistency**: facts match the rest of the page and the wider web.
- **Credibility**: the source is trustworthy for the subject.

A 900-word section that answers immediately and completely can beat a 60-word fragment that answers partially. Length is not the variable; answerability is.
