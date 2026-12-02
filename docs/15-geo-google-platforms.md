# Part IV — GEO (3 of 6)

## Google: AI Overviews, AI Mode and Gemini

---

## 6.1 AI Overviews

### 6.1.1 What they are

AI Overviews are generated summaries shown for some queries, with links to supporting pages. Google describes them as using retrieval-augmented generation over the Search index, with query fan-out for complex questions.

### 6.1.2 Eligibility

Google states that to be shown as a supporting link, a page must be indexed and eligible to be shown with a snippet, meeting Search technical requirements. There are no additional technical requirements. It also states that meeting requirements does not guarantee crawling, indexing or serving.

Practical eligibility checklist:

1. Page returns 200 and is indexable (no `noindex`, not blocked).
2. Page is included in Search generative AI features in Search Console settings.
3. Content is available as text in the initial HTML or after reliable rendering.
4. Snippets are not disabled for the passage you want used.
5. The page ranks for the query or one of its fan-out queries.

### 6.1.3 What Google says about optimisation

Google's guidance is explicit that no special optimisation is required, and that existing SEO fundamentals apply: allow crawling, make content discoverable through internal links, provide a good page experience, and keep important content in textual form. Google has also published guidance on attribution and factuality, describing how the Search index and related searches feed the model.

This does not mean optimisation is pointless. It means the levers are the ordinary ones: be indexed, be relevant, be clear, be trustworthy.

### 6.1.4 Measurement

- AI Overviews impressions are included in the Search Console Performance report aggregate.
- Google provides a Generative AI performance report for separate visibility into AI features.
- Referral traffic from AI Overviews appears in analytics, though often with unfamiliar referrers or none.

---

## 6.2 AI Mode

AI Mode is a conversational search experience for complex, comparative or exploratory queries. It supports follow-ups and uses fan-out across subtopics.

Implications:

- **Multi-turn context** means entity clarity and explicit comparisons matter.
- **Exploratory queries** reward comprehensive coverage over single-answer pages.
- **Follow-up questions** amplify the value of well-structured sub-sections.
- **Citations** may be fewer relative to the length of the answer, so competition is tighter.

A page strategy for AI Mode is essentially a cluster strategy: cover the sub-questions, structure them independently, and make each answer self-contained.

---

## 6.3 Gemini and Google's assistant surfaces

Gemini apps can use Google Search grounding and can also operate without it. Controls differ from Search:

- **Google-Extended** governs use of content for training and grounding of certain Gemini products.
- Google has stated that Google-Extended status is not a ranking signal in Search and does not affect inclusion in Search.
- Assistant answers may draw on the knowledge graph, Search results, or both, depending on the task.

Consequence: optimising for AI Overviews and optimising for Gemini grounding are related but not identical. The former is governed by Search inclusion; the latter by crawling and Google-Extended policy.

---

## 6.4 What actually moves Google generative visibility

Ranked by evidence strength:

1. **Be indexed and snippet-eligible.** `[CONFIRMED]`
2. **Rank for the query and its fan-out set.** `[STRONG]`
3. **Keep key content in textual HTML.** `[CONFIRMED guidance]`
4. **Structure content so passages are self-contained.** `[STRONG]`
5. **Cover sub-questions comprehensively.** `[STRONG]`
6. **Maintain factual accuracy and consistency.** `[STRONG]`
7. **Strengthen source quality and corroboration.** `[STRONG]`
8. **Use structured data to state facts unambiguously.** `[EXPERIMENTAL]` for citation effect
9. **Publish llms.txt.** `[HYPOTHESIS]` no effect on Search

---

## 6.5 Common misconceptions

| Claim | Assessment |
|---|---|
| "There is a special AI SEO score" | No documented such metric |
| "AI Overviews only cite big brands" | False as a general rule; smaller sites are cited, though source quality matters |
| "Adding FAQ schema gets you into AI answers" | No documented mechanism; FAQ rich results are restricted |
| "You must rewrite content for AI" | Google says existing SEO fundamentals apply |
| "AI Overviews always reduce clicks" | Effects vary by query class and intent; measure rather than assume |
| "Blocking Google-Extended removes you from AI Overviews" | Incorrect: Search generative AI inclusion is controlled separately |
