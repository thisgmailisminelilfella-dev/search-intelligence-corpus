# Part III — AEO (4 of 6)

## Trust, credibility and industry-specific AEO

---

## 3.14 Why trust decides answer selection

Answer engines are making a recommendation on the publisher's behalf. For consequential topics — health, finance, safety, law — the cost of a wrong answer is high, so selection skews toward sources with demonstrable credibility.

Credibility signals that are documented or strongly supported:

- **Identifiable authorship** with relevant credentials.
- **Editorial process** described on the site (review, correction policy).
- **Citations to primary sources** for factual claims.
- **Organisational transparency**: who runs the site, how it is funded, how to contact it.
- **Consistency** of facts across the site and across the web.
- **External corroboration**: mentions, citations and links from independent sources.

`[CONFIRMED]` that Google's guidance emphasises experience, expertise, authoritativeness and trust; `[DISPUTED]` that any single signal dominates; `[HYPOTHESIS]` that generative systems weight these differently from classical ranking.

---

## 3.15 Building an evidence layer

An evidence layer is the set of pages and markup that let a system verify your claims.

### 3.15.1 Components

1. **Methodology pages** for any original data.
2. **Author pages** with credentials, publications and affiliations.
3. **Editorial policy** covering review, corrections and funding.
4. **Sources cited inline**, with links to primary documents.
5. **Date published and date reviewed** on every substantive page.
6. **Structured data** for authors, organisations and articles.
7. **Contact and legal information** that is verifiable.

### 3.15.2 Correcting errors

When a page is wrong and a system has cited it:

1. Correct the page promptly.
2. Add a visible correction note with the date.
3. Update the `dateModified` value.
4. If the error propagated to other pages, fix all instances.
5. Monitor whether the wrong claim persists in AI answers; it may for weeks due to caching.

This is one of the few GEO interventions with a clear causal chain: models ground on text, so fixing the text changes what can be grounded.

---

## 3.16 Industry patterns

### 3.16.1 Healthcare and medical information

- Highest trust bar; author credentials and review dates are essential.
- Answer features favour authoritative institutions, but well-sourced specialist publishers can compete.
- Never overstate certainty; include red-flag symptoms and when to seek care.
- Avoid personalisation claims that could be read as medical advice.

### 3.16.2 Finance

- Regulatory constraints on claims; disclose risk and jurisdiction.
- Calculators and rate tables are heavily retrieved; keep them current.
- Definitions of terms are a durable traffic source.
- Historical data and methodology build credibility.

### 3.16.3 Legal

- Jurisdiction must be explicit in headings and answers.
- "It depends" answers need structured branches, not vagueness.
- Citation to statutes and cases is a credibility signal.
- Avoid definitive advice framing; describe options and consequences.

### 3.16.4 SaaS and B2B

- Comparison and alternatives queries are high-intent and heavily retrieved.
- Pricing transparency is a strong differentiator in answers.
- Documentation is often the best AEO asset: precise, structured, answer-shaped.
- Integration and compatibility questions deserve dedicated answers.

### 3.16.5 Ecommerce

- Product data accuracy drives shopping and answer inclusion.
- Compatibility and sizing questions are answer opportunities.
- Reviews and Q&A provide real question language.
- Returns, shipping and warranty policies are frequently asked and rarely answered well.

### 3.16.6 Local services

- Hours, service area, pricing model and booking are the core answers.
- Consistency across directories matters for entity confidence.
- Location pages must differ substantively, not just by place name.

### 3.16.7 Education

- Course, eligibility, cost and duration are the answer set.
- Accreditation and outcomes are trust signals.
- Comparison pages for programmes perform well in generative answers.

---

## 3.17 An AEO content standard

A practical standard an organisation can adopt:

1. Every commercial topic has one canonical page.
2. Every page answers its primary question in the first 60 words.
3. Headings are phrased as the questions users ask.
4. Claims that could change carry a date.
5. Facts carry sources.
6. Comparisons use tables.
7. Procedures use numbered steps with prerequisites.
8. FAQs contain real answers, not links.
9. Authors are identifiable with credentials where relevant.
10. Pages are reviewed on a schedule tied to volatility.

This standard is unglamorous and effective. Most AEO gains come from applying it consistently rather than from discovering a trick.
