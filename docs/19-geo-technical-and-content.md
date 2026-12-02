# Part IV — GEO (7 of 8)

## Technical GEO and content engineering

---

## 10.1 Technical prerequisites, in priority order

| Priority | Requirement | Why |
|---|---|---|
| 1 | Index inclusion in the platform's underlying index | Retrieval cannot happen otherwise |
| 2 | Crawler access for search bots | Blocking removes eligibility |
| 3 | Server-rendered text | Chunking and grounding need text |
| 4 | Clean HTML and semantic structure | Chunk boundaries follow structure |
| 5 | Fast, stable responses | Timeouts drop pages |
| 6 | Canonical clarity | Duplicates split evidence |
| 7 | Structured data | Unambiguous facts |
| 8 | Consistent entity naming | Disambiguation |

Most GEO failures are failures at levels 1–3. Content tactics cannot compensate for a page that is not in the index.

---

## 10.2 Content engineering for retrieval

### 10.2.1 The unit of design

Design for the **section**, not the page. A section should:

- Answer one question.
- Begin with the answer.
- Name its subject explicitly.
- Contain its own evidence.
- Be linkable (an anchor).

This produces pages that are both readable and retrievable.

### 10.2.2 Specificity beats generality

A synthesiser needs claims it can state and attribute. Vague prose gives it nothing to work with.

| Vague | Specific |
|---|---|
| "Performance is important for SEO" | "Core Web Vitals use a 75th-percentile threshold; LCP above 4.0 seconds is classified poor" |
| "Pricing varies" | "Plans start at $29 per month for up to 5 users; enterprise pricing is custom" |
| "Many factors affect ranking" | "Google documents link analysis, freshness, deduplication and site diversity among its ranking systems" |

Specificity is not the same as length. A single precise sentence outperforms three paragraphs of hedging.

### 10.2.3 Evidence density

Claims supported by data, quotations, named sources or dates are more useful to a synthesiser and more defensible to a reader. This is the durable finding behind the GEO paper's results on statistics and quotations: they are proxies for evidence.

The practical rule: every factual claim that matters should be traceable. If you cannot trace it, either find the source or soften the claim accurately.

---

## 10.3 Entity engineering

### 10.3.1 Naming discipline

- Use one canonical name per entity across the site.
- Include the legal or full name on the About page and in structured data.
- Use `sameAs` to link to authoritative profiles.
- Avoid renaming products frequently; if you must, maintain a mapping and update references.

### 10.3.2 Disambiguation

If your brand shares a name with a common word or another company, add context consistently: category, location, founder, or a distinguishing descriptor. A knowledge-graph entry is earned through corroborated facts, not through markup alone.

### 10.3.3 Corroboration

Models and retrieval systems see the whole web. Facts repeated consistently across independent sources are more likely to be treated as true. This is why digital PR, directory accuracy and third-party coverage matter for GEO: they create corroboration.

---

## 10.4 Digital PR for generative visibility

Generative answers often cite sources that are cited by others. The mechanism is not fully documented, but the practical strategy is defensible:

1. **Create citable assets**: original data, benchmarks, definitions, methodology pages.
2. **Make them easy to quote**: headline statistic, clear chart, stated method.
3. **Earn independent coverage** in sources that AI systems already retrieve.
4. **Maintain consistency** of facts across your own properties and third-party profiles.
5. **Correct errors** wherever they appear, including on third-party sites where possible.

This overlaps with link building but is not identical: the goal is being the source of a fact, not only the recipient of a link.

---

## 10.5 Multimodal and machine-readable assets

- **Images**: descriptive filenames, alt text, captions and structured data.
- **Video**: transcripts, chapters, `VideoObject` markup.
- **Product feeds**: accurate attributes, availability and pricing.
- **APIs**: documented endpoints that agents can query.
- **Datasets**: published with licences and schemas.

As agentic interfaces mature, machine-readable access becomes a visibility channel in its own right. A product catalogue exposed only through a JavaScript UI is invisible to an agent that cannot render it.

---

## 10.6 Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| Writing for "AI keywords" | No documented mechanism; degrades readability |
| Hiding text for models | Cloaking risk; no evidence it helps |
| Mass-generated pages per prompt variant | Scaled content abuse |
| Blocking all AI crawlers then expecting citations | Contradiction |
| Publishing llms.txt and calling it GEO | It does not affect Search inclusion |
| Fabricating statistics to look authoritative | Destroys trust and can propagate errors |
