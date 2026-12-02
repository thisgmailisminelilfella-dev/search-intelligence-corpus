# Part III — AEO (5 of 6)

## Measurement, audits and implementation

---

## 3.18 What AEO measurement can and cannot show

| Surface | Available data | Limitation |
|---|---|---|
| Featured snippets | Ownership observed manually or in rank tools | No first-party report |
| People Also Ask | Question presence observed manually | Highly volatile, personalised for some users |
| Knowledge panel | Observed manually | Driven by the knowledge graph, not markup |
| Local pack | Business Profile insights | Not attributable to AEO alone |
| Voice | Almost none | Answers are not reported |
| AI Overviews | Aggregate impressions in Search Console; generative AI report | Cannot separate AI from classical impressions in the standard report |

A defensible AEO measurement stack has four layers: query demand (impressions for question queries), feature ownership (manual or tooled samples), clicks and sessions (analytics), and downstream outcomes (conversions, support deflection, branded search).

### 3.18.1 The question-query filter

A practical method in Search Console: filter queries containing interrogatives (how, what, why, when, which, who, can, does, is) and compare their impressions and CTR over time. This is not a complete proxy for answer visibility, but it tracks demand and is available to every site.

---

## 3.19 AEO audit procedure

**Phase 1 — Demand**

1. Export queries containing interrogatives over 16 months.
2. Cluster by answer type and journey stage.
3. Identify clusters with impressions and no owned page.

**Phase 2 — Ownership**

4. For the top 30 question queries, record who owns the snippet or PAA answer.
5. Record the format and the source page.
6. Compare with your closest page.

**Phase 3 — Content**

7. Score your pages on answer-first structure, self-containment, evidence and author visibility.
8. Identify pages where the answer is buried after more than 150 words.
9. Identify passages that depend on pronouns.

**Phase 4 — Technical**

10. Confirm snippet eligibility: indexable, no `data-nosnippet`, no `max-snippet:0`.
11. Confirm content is present in raw HTML.

**Phase 5 — Action**

12. Rank actions by query demand × winnability.
13. Rewrite openings; add sub-question sections; add tables.
14. Measure snippet ownership at 4 and 12 weeks.

---

## 3.20 Implementation patterns that survive review

### 3.20.1 The template pattern

Changing a template affects thousands of pages. For AEO, the highest-leverage template changes are:

- Answer-first paragraph in the article header component.
- Automatic table of contents that mirrors question headings.
- Related-questions module fed from real question data.
- Author and review-date block rendered server-side.

### 3.20.2 The governance pattern

- One canonical fact source (pricing, specs, policies) with a change process.
- One content standard with an answer-first requirement.
- One review cadence by topic volatility.
- One measurement definition per metric.

### 3.20.3 The anti-pattern list

- Adding FAQ blocks with no real answers.
- Splitting one answer across five thin pages.
- Rewriting for "AI" by stripping context.
- Publishing question pages that duplicate existing content.
- Promising snippet ownership in a contract.

---

## 3.21 AEO by business model

| Model | Highest-value AEO surfaces | First actions |
|---|---|---|
| SaaS | Comparisons, alternatives, documentation, pricing | Answer-first docs; comparison tables; pricing page clarity |
| Ecommerce | Product questions, compatibility, shipping, returns | Product Q&A; spec tables; policy answers |
| Local services | Hours, area, pricing model, booking | Profile completeness; location pages; service FAQs |
| Publishing | Definitions, explainers, current events | Answer-first explainers; author expertise; dates |
| Education | Eligibility, cost, duration, outcomes | Programme pages with tables; accreditation evidence |
| Healthcare | Symptoms, treatments, coverage | Credentialed authors; review dates; scope statements |
| Finance | Rates, fees, eligibility, risk | Current tables; regulated disclosures |
| Nonprofit | Eligibility, application, impact | Clear eligibility answers; impact data |

---

## 3.22 The AEO quality gate

A page passes if all of the following are true:

1. The primary question is answered in the first 60 words.
2. The section headings are the questions users ask.
3. At least one comparison or procedure is presented in the appropriate format.
4. Every claim that could change carries a date.
5. Every factual claim that matters has a source.
6. The author is identifiable where expertise matters.
7. There is a clear canonical page for the topic.
8. The page is indexable and snippet-eligible.

This gate is deliberately unglamorous. It is also the difference between content that is occasionally extracted and content that is reliably extracted.
