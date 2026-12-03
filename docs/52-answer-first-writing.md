# 52. Answer-first writing craft

**Scope.** Answer engines extract passages that answer a question directly. This chapter is the writing method: get the answer into the first two sentences, keep the passage self-contained, and support claims with evidence.

## 52.1 The passage is the unit

Engines extract passages, not pages. A passage that answers the question must survive being read out of context.

Test: copy the paragraph into a blank document. Does it still answer the question without the rest of the page? If not, rewrite it. [STRONG as a working test]

## 52.2 The answer-first structure

| Position | Content | Purpose |
|---|---|---|
| Sentence 1 | Direct answer to the question | Extraction target |
| Sentence 2 | Qualifier or condition | Accuracy |
| Paragraph 2 | Mechanism or explanation | Reasoning support |
| Paragraph 3 | Evidence, numbers, source | Trust |
| Later sections | Detail, edge cases, alternatives | Completeness |

Do not open with history, context-setting or a definition of the obvious. The reader arrived with a question; answer it.

## 52.3 Question shape and answer shape

| Query | Wrong format | Right format |
|---|---|---|
| What is X | Meandering essay | Definition, one sentence, then mechanism |
| X vs Y | Two separate pages | Comparison table, then verdict |
| How to do X | Theory first | Numbered steps, prerequisites first |
| Why does X happen | Description of X | Cause, mechanism, conditions |
| Best X for Y | List without criteria | Criteria, then ranked options with reasons |

Match the page format to the expected answer format. A page that mismatches intent loses even when it ranks.

## 52.4 Language that survives extraction

- Name the subject in the passage, not as a pronoun. A passage that begins with It does not survive extraction.
- Avoid references such as as mentioned above or in this section; extraction removes the context.
- Prefer concrete nouns and numbers over hedges; a hedge adds no information.
- Keep sentences under roughly 25 words in answer passages; long sentences fragment badly.
- Use a table or list when the answer is enumerable. Tables survive extraction and comparison well.

## 52.5 Claim discipline

Every factual claim should be one of:

1. A measurement you performed, with the method stated.
2. A primary source, quoted and dated.
3. A reasoned inference, labelled as inference.
4. An attributed opinion, named.

Unsupported claims are the main reason pages are ignored by careful readers and retrieval systems that prefer sourced passages. [HYPOTHESIS: retrieval systems weight provenance; the mechanism is documented only at the level of citation behaviour]

## 52.6 Length

- Answer the question in the first 40 to 60 words, then continue.
- A passage of 40 to 80 words is the unit most often quoted. [EXPERIMENTAL: derived from observed extraction behaviour, not a documented rule]
- Total page length matters less than passage quality. A 600-word page with four clear answers outperforms a 3,000-word page without them.

## 52.7 Editing pass

Run five checks on every drafted page:

1. Does the first sentence answer the question without context?
2. Is every heading a question or a clear noun phrase?
3. Is every claim sourced, measured or labelled?
4. Are there pronouns in the opening passage?
5. Can a reader stop after paragraph two and still have the answer?

## 52.8 Diagnostic table

| Symptom | Likely cause | Fix |
|---|---|---|
| Ranks but not quoted | Answer buried in paragraph four | Move the answer to sentence one |
| Quoted incorrectly | Ambiguous or context-dependent wording | Rewrite as a self-contained passage |
| Snippet picks an unrelated passage | Multiple competing answers on the page | One answer per question, one question per page |
| Users bounce after clicking | Page format mismatches intent | Restructure to the expected format |
