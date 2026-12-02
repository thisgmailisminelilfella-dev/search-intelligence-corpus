# Part III — AEO (3 of 6)

## Direct-answer architecture, voice and conversational search

---

## 3.10 The direct-answer page pattern

A page designed for answer engines has a predictable shape. It is not a template to apply blindly; it is a structure that makes extraction likely.

### 3.10.1 Anatomy

1. **Title** that names the entity and the question type.
2. **One-sentence definition or verdict** immediately below the H1.
3. **Section per sub-question**, each headed by the question.
4. **Answer-first paragraphs**: the answer, then the mechanism, then the caveat.
5. **Tables** for comparisons and specifications.
6. **Numbered steps** for procedures.
7. **A short FAQ** for adjacent questions, with real answers rather than links.
8. **Sources and dates** for factual claims.
9. **Author and review information** where expertise matters.

### 3.10.2 The 40-word rule, properly understood

A common heuristic says answers should be 40–60 words. The useful version: the *first sentence* should answer, and the first paragraph should be intelligible alone. Beyond that, length should match the complexity of the question. A pricing question may need a table; a definition needs a sentence.

### 3.10.3 Answer types and their structures

| Question type | Example | Structure |
|---|---|---|
| Definition | What is X | One-sentence definition, then mechanism, then example |
| Quantity | How much does X cost | Range with conditions, then cost drivers |
| Duration | How long does X take | Typical range, then variables |
| Procedure | How to do X | Numbered steps, prerequisites, verification |
| Comparison | X vs Y | Table, then when to choose each |
| Cause | Why does X happen | Mechanism, evidence, exceptions |
| Recommendation | Best X for Y | Criteria, shortlist, trade-offs |
| Yes/no | Can you X | Direct answer, conditions, exceptions |

---

## 3.11 Voice search

### 3.11.1 What is actually different

Voice interfaces change the *interaction*, not the underlying index. A voice assistant typically:

1. Transcribes speech.
2. Interprets intent conversationally.
3. Retrieves an answer from search results, a knowledge graph or a partner data source.
4. Reads a single answer aloud.

Consequences:

- Only one answer is spoken; being second is invisible.
- Spoken answers must be short, unambiguous and pronounceable.
- Conversational phrasing matters more than keyword phrasing.
- Local intent is over-represented (near me, open now, directions).

### 3.11.2 Optimising for voice without a separate strategy

The work overlaps heavily with AEO:

- Question-shaped headings.
- Concise, self-contained answers.
- Accurate business information (hours, address, phone).
- Fast pages, because assistants time out.
- Structured data for entities and local details.
- Pronounceable brand and product names in titles.

There is no separate "voice index" to submit to. Claims that a site can be "voice-search optimised" through a special technique are marketing.

### 3.11.3 Measurement

Voice traffic is largely invisible: it arrives as direct, as assistant referrals, or not at all. Practical proxies:

- Impressions for question queries.
- Feature ownership for question queries.
- Branded search volume after campaigns.
- Assistant referral traffic where referrers are passed.

Do not promise voice-traffic attribution you cannot measure.

---

## 3.12 Conversational and multi-turn search

Generative interfaces allow follow-ups. This changes content requirements:

- **Context carry-over**: a follow-up may reference "it" or "that one". Pages that name entities explicitly survive this better.
- **Comparison follow-ups**: users ask "which is cheaper" after an initial answer. Pages with explicit comparison tables get retrieved.
- **Constraint refinement**: "what about for small teams" requires content segmented by audience or scale.
- **Correction handling**: if an answer is wrong, users ask again differently; correct facts on your pages reduce propagation.

A practical implication: structure content so each constraint has its own headed subsection with an explicit answer, rather than burying exceptions in prose.

---

## 3.13 Common AEO failure modes

| Failure | Symptom | Cause | Fix |
|---|---|---|---|
| Answer buried | Page ranks but never extracted | Answer appears after long preamble | Move the answer to the first sentence |
| Pronoun dependence | Passages make no sense alone | Heavy use of it, this, they | Name the entity |
| Format mismatch | List query, paragraph answer | Structure does not match expected type | Convert to a list or table |
| Thin FAQ spam | FAQ section with no substance | Questions added for keywords | Answer properly or remove |
| Conflicting facts | Different pages state different numbers | No content governance | Single source of truth, update all pages |
| Missing entity context | System confuses your product with another | Ambiguous naming | Disambiguate with full names and descriptions |
| Stale answers | Outdated facts extracted | No review cycle | Date-stamp and review high-traffic answers |
