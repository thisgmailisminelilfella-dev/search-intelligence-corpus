# 52. Answer-first writing craft

**Scope.** Answer engines extract passages that answer a question directly. This chapter is the writing method: get the answer into the first two sentences, keep the passage self-contained, and support claims with evidence.

## 52.1 The passage is the unit

Engines extract passages, not pages. A passage that answers the question must survive being read out of context.

Test: copy the paragraph into a blank document. Does it still answer the question without the rest of the page? If not, rewrite it. [STRONG as a working test]

A second test catches the same failure earlier: read the paragraph aloud to someone who did not see the query. If they cannot say what question was answered, the passage is context-dependent.

Passages typically live between 40 and 80 words around a heading. That is the window an extraction step can lift without losing meaning. [EXPERIMENTAL: derived from observed extraction behaviour, not a documented rule]

## 52.2 The answer-first structure

| Position | Content | Purpose |
|---|---|---|
| Sentence 1 | Direct answer to the question | Extraction target |
| Sentence 2 | Qualifier or condition | Accuracy |
| Paragraph 2 | Mechanism or explanation | Reasoning support |
| Paragraph 3 | Evidence, numbers, source | Trust |
| Later sections | Detail, edge cases, alternatives | Completeness |

Do not open with history, context-setting or a definition of the obvious. The reader arrived with a question; answer it.

The second sentence does more work than it looks. Answers that are true only under conditions get quoted without the conditions, and the resulting error costs more trust than the missing quote would have. State the condition immediately: version, jurisdiction, price band, date.

## 52.3 Question shape and answer shape

| Query | Wrong format | Right format |
|---|---|---|
| What is X | Meandering essay | Definition, one sentence, then mechanism |
| X vs Y | Two separate pages | Comparison table, then verdict |
| How to do X | Theory first | Numbered steps, prerequisites first |
| Why does X happen | Description of X | Cause, mechanism, conditions |
| Best X for Y | List without criteria | Criteria, then ranked options with reasons |

Match the page format to the expected answer format. A page that mismatches intent loses even when it ranks.

A practical tell for mismatch: the page ranks in the top ten but the snippet is taken from an unrelated passage, or the visitor returns to the results within seconds. Both point at a format mismatch rather than a ranking problem.

## 52.4 Language that survives extraction

- Name the subject in the passage, not as a pronoun. A passage that begins with It does not survive extraction.
- Avoid references such as as mentioned above or in this section; extraction removes the context.
- Prefer concrete nouns and numbers over hedges; a hedge adds no information.
- Keep sentences under roughly 25 words in answer passages; long sentences fragment badly.
- Use a table or list when the answer is enumerable. Tables survive extraction and comparison well.

| Weak opening | Why it fails | Rewrite |
|---|---|---|
| It depends on several factors | No subject, no answer | Hreflang is required when the same page exists in more than one language |
| As noted earlier, the limit is 2.5 seconds | Context reference | Largest Contentful Paint should be 2.5 seconds or less at the 75th percentile |
| Many experts agree this is important | Unattributed consensus | Google documents Core Web Vitals thresholds in web.dev |

## 52.5 Claim discipline

Every factual claim should be one of:

1. A measurement you performed, with the method stated.
2. A primary source, quoted and dated.
3. A reasoned inference, labelled as inference.
4. An attributed opinion, named.

Unsupported claims are the main reason pages are ignored by careful readers and by retrieval systems that prefer sourced passages. [HYPOTHESIS: retrieval systems weight provenance; the mechanism is documented only at the level of citation behaviour]

A quick audit: count the claims in a passage, then count the ones a reader could verify. If fewer than half are verifiable, the passage is opinion wearing the clothes of fact.

## 52.6 Length

- Answer the question in the first 40 to 60 words, then continue.
- A passage of 40 to 80 words is the unit most often quoted. [EXPERIMENTAL: derived from observed extraction behaviour]
- Total page length matters less than passage quality. A 600-word page with four clear answers outperforms a 3,000-word page without them.
- Long pages are not penalised for length; they are penalised for burying the answer under preamble.

## 52.7 A worked rewrite

Before: Choosing the right canonical is a complex topic that many teams struggle with, and there are several considerations to keep in mind when deciding how to handle duplicate URLs.

After: A page should declare a canonical when the same content is reachable at more than one URL. Keep the canonical self-referential on the preferred URL, and point duplicates at it with a 301 where possible.

The rewrite does three things: names the subject, states the condition, and gives the action. No new information was added; the existing information was reordered.

## 52.8 Editing pass

Run five checks on every drafted page:

1. Does the first sentence answer the question without context?
2. Is every heading a question or a clear noun phrase?
3. Is every claim sourced, measured or labelled?
4. Are there pronouns in the opening passage?
5. Can a reader stop after paragraph two and still have the answer?

## 52.9 What answer-first writing does not fix

- It does not make an unindexed page retrievable.
- It does not create demand that does not exist.
- It does not earn a citation on a topic where you have no evidence to offer.
- It does not repair a page that answers a different question than the one being asked.

Answer-first writing raises the yield of pages that already deserve to be found. It is not a substitute for being the best source.

## 52.10 Diagnostic table

| Symptom | Likely cause | Fix |
|---|---|---|
| Ranks but is not quoted | Answer buried in paragraph four | Move the answer to sentence one |
| Quoted incorrectly | Ambiguous or context-dependent wording | Rewrite as a self-contained passage |
| Snippet picks an unrelated passage | Competing answers on one page | One answer per question, one question per section |
| Visitors bounce after clicking | Format mismatches intent | Restructure to the expected format |
| Quotes stop after a rewrite | Rewrite removed the extractable sentence | Keep one plain answer sentence above the detail |
