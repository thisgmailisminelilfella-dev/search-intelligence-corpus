# 56. Citation engineering

**Scope.** Generative engines retrieve, rerank and synthesise. This chapter separates what is documented about those systems from what remains inference, then gives a practical method for being retrievable, quotable and correctly represented.

## 56.1 The pipeline, with confidence labels

| Stage | What happens | Evidence |
|---|---|---|
| Query interpretation | The engine rewrites and expands the question | [CONFIRMED: published query fan-out work] |
| Retrieval | Candidate passages are fetched from an index | [CONFIRMED: retrieval-augmented generation is documented] |
| Reranking | Candidates are scored for relevance to the rewritten question | [STRONG: reranking is standard in retrieval pipelines] |
| Synthesis | An answer is generated with attributions | [CONFIRMED for citation formatting; [HYPOTHESIS] for source selection rules] |

No public documentation describes the exact ranking, reranking or citation-selection weights of any major engine. Treat any specific tactic claiming a percentage lift as unverified unless it is reproducible.

## 56.2 The three properties that matter

1. **Retrievability.** The page must be crawlable, renderable and present in the index the engine uses.
2. **Extractability.** The passage must answer the question in a self-contained block.
3. **Attributability.** The source must be recognisable, dated and credible enough to cite.

Most programmes optimise two of the three and wonder why nothing changes. Diagnose which property is missing before changing content.

## 56.3 Retrievability rules

- Allow the documented crawler tokens for each engine you care about, or accept that you are excluding that engine. [CONFIRMED: each vendor documents its tokens]
- Do not block the crawler and then expect citation. Perplexity documents that it may still index domain, headline and summary even when its bot is blocked. [CONFIRMED: Perplexity documentation]
- Serve content server-side where possible; engines commonly fetch HTML without executing complex client-side code. [STRONG]
- Keep important content out of client-only renders, modal dialogs and tab widgets.
- Maintain a clean, stable URL for each topic; engines cite pages, not digests.

## 56.4 Extractability rules

- One question per heading, with the answer immediately after.
- Short paragraphs, concrete claims, named entities.
- Tables for comparisons; lists for enumerable answers.
- Dates and quantities in plain text, not only in images.
- An explicit summary block at the top of long pages.

## 56.5 Attributability rules

- Author identity, role and credentials, visible on the page.
- Publication and update dates, visible.
- Original evidence: measurements, datasets, screenshots, test results.
- Clear organisational ownership and contact information.
- Links to primary sources rather than to summaries of primary sources.

## 56.6 What does not work

- Adding an llms.txt file in the hope of improving Google Search visibility. Google states Search does not use llms.txt. [CONFIRMED: Google statement]
- Claiming to be an authority without evidence.
- Publishing the same passage across dozens of pages; engines select one and the rest compete.
- Writing for engines while writing badly for humans.

## 56.7 A practical weekly method

1. Pick ten real questions your buyers ask.
2. Ask each of them to the engines you care about.
3. Record whether you are cited, whether a competitor is, and what passage was used.
4. Diagnose: not retrieved, retrieved but not cited, cited but represented inaccurately.
5. Fix the diagnosed stage, not all stages at once.
6. Re-test after 14 days. Record the result honestly, including no change.

## 56.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Never cited, any engine | Crawler blocked or content not rendered | robots rules and server-rendered HTML |
| Cited for one engine, not another | Different crawler and index | Per-engine access and content |
| Cited but misrepresented | Ambiguous or unsupported claims | Passage clarity and sourcing |
| Cited as a weak source | No author, date or evidence | Provenance elements on page |
| Cited in one region only | Locale architecture | hreflang and locale coverage |
