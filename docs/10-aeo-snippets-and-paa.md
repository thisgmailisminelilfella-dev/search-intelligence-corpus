# Part III — AEO (2 of 6)

## Featured snippets, People Also Ask and answer features

---

## 3.6 Featured snippets

### 3.6.1 What they are

A featured snippet is an extracted passage shown above the organic results, with a link to the source. Google documents it as a summary extracted from a page, and provides controls: `data-nosnippet` on specific elements and `max-snippet` to limit length.

Snippet formats:

| Format | Typical trigger | Structure that wins |
|---|---|---|
| Paragraph | Definitions, explanations | One or two sentences that answer completely |
| List (ordered) | Procedures, rankings | Numbered steps, each one action |
| List (unordered) | Collections, options | Parallel items with consistent grammar |
| Table | Comparisons, specifications | Clean rows with a header row |
| Video | Tutorials | Chapters, transcript, clear title |

### 3.6.2 How selection actually works

Documented mechanics are limited. What is well supported by observation:

- The source usually ranks in the top ten for the query.
- The passage answers the query in a self-contained way.
- Structure matching the expected answer type helps.
- Recent changes to the page can trigger re-selection.
- A snippet can be lost when the page's ranking drops.

`[HYPOTHESIS]` that specific word counts or heading patterns cause snippets. The robust variables are relevance, directness and structure.

### 3.6.3 Earning a snippet without harming the page

1. Identify queries where a snippet appears and your page ranks on page one.
2. Inspect the winning format.
3. Add or restructure a passage to answer in that format, near the top of the relevant section.
4. Keep the surrounding depth; do not replace an article with a fragment.
5. Avoid `data-nosnippet` on the passage you want extracted.
6. Re-check after re-crawl; snippets can take days to switch.

A common mistake is deleting useful context to make the answer "snackable". The snippet may improve while the page's usefulness, and its rankings, decline.

---

## 3.7 People Also Ask

### 3.7.1 Mechanics

PAA presents a set of questions related to the query. Expanding a question shows a short answer and a link, and generates further questions. Google has described PAA as dynamically generated from queries and page content.

Practical observations `[STRONG]`:

- Questions expand and change as users interact.
- Answers are extracted passages, often from pages ranking for the question.
- PAA sets vary by locale, device and query.
- Coverage can be gained by answering the question explicitly on a page that already ranks nearby.

### 3.7.2 The PAA harvesting method

1. Search the head term and record the initial four questions.
2. Expand each question and record the new questions that appear.
3. Repeat breadth-first to 30–60 questions, stopping when new questions stop appearing.
4. Cluster by answer type and journey stage.
5. Map clusters to existing pages; mark gaps.
6. For each gap, decide whether to extend an existing page or create one.

This produces a question map grounded in what the engine already considers related, rather than in keyword-tool guesses.

### 3.7.3 Answering for PAA

- Use the question as the heading, phrased naturally.
- Answer in the first sentence, in 40–60 words.
- Add a short elaboration with a condition or exception.
- Link to the deeper page if the question deserves one.

Do not create a separate thin page for every PAA question. That is the doorway pattern in a new costume, and it produces pages that cannot satisfy intent on their own.

---

## 3.8 Other answer features

| Feature | What it rewards | Notes |
|---|---|---|
| Knowledge panel | Entity clarity and corroboration | Driven by the knowledge graph, not page markup alone |
| Local pack | Proximity, prominence, relevance | Requires a verified business profile |
| Shopping units | Feed accuracy and merchant signals | Product data quality dominates |
| Top stories | News eligibility and freshness | Publisher-level requirements |
| Image pack | Image relevance, alt text, page context | Visual quality matters |
| Video results | Video metadata, transcript, engagement | Host page context matters |
| Recipe, course, event rich results | Structured data accuracy | Eligibility is not guaranteed |

---

## 3.9 Why answer features change strategy

### 3.9.1 Zero-click is a design outcome, not a failure

When an answer feature satisfies the query, the user may not click. That is the feature working as intended. The strategic question is whether the impression still produces value:

- Brand exposure and recall.
- Trust transfer from being the cited source.
- Assisted conversion later.
- Defence against competitors owning the answer.

### 3.9.2 Choosing where to compete

Not every query deserves an answer-feature strategy. A useful decision rule:

- If the query is **transactional**, the click is the goal; answer features matter less.
- If the query is **informational and shallow**, the answer feature may absorb the click; compete for brand presence, not traffic.
- If the query is **informational and deep**, the answer feature drives qualified clicks to the detailed source.

Measure accordingly: impressions and citation share for shallow queries, sessions and conversions for deep ones.
