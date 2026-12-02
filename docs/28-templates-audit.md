# Part X — Templates (1 of 3)

## Audit and research instruments

---

## 19.1 Technical audit checklist

**Access and indexing**

- [ ] `robots.txt` reviewed, no accidental blocks, sitemap declared
- [ ] No sitewide `noindex`
- [ ] Canonical tags self-referencing and consistent
- [ ] `hreflang` reciprocal and canonical-consistent
- [ ] XML sitemaps contain canonical, indexable URLs only
- [ ] Index coverage reviewed by template
- [ ] Staging and parameter URLs excluded

**Rendering and performance**

- [ ] Primary content in raw HTML
- [ ] No content behind interaction
- [ ] JS/CSS crawlable
- [ ] Core Web Vitals field data by template
- [ ] Third-party scripts inventoried
- [ ] TTFB at p75 measured

**Structure**

- [ ] Click depth for commercial pages
- [ ] Orphan pages identified
- [ ] Internal anchor diversity
- [ ] Breadcrumbs and navigation crawlable
- [ ] Pagination handled

**Content and markup**

- [ ] Titles unique and descriptive
- [ ] H1 present and single
- [ ] Structured data valid and matched to visible content
- [ ] Image alt text present and meaningful
- [ ] Author and date information on substantive pages

**AI and answer readiness**

- [ ] Search crawlers allowed per platform
- [ ] AI training policy decided and documented
- [ ] Answer-first paragraphs on priority pages
- [ ] Question-shaped headings
- [ ] Comparison tables and procedures where relevant
- [ ] Canonical facts consistent sitewide

---

## 19.2 Content audit template

| Field | Description |
|---|---|
| URL | Canonical URL |
| Template | Page type |
| Primary intent | Informational, commercial, transactional, local, navigational |
| Target query cluster | Primary and secondary queries |
| Impressions (90d) | Search Console |
| Clicks (90d) | Search Console |
| Avg. position | Search Console |
| Conversions | Analytics |
| Internal inlinks | Crawl data |
| External links | Backlink tool |
| Word count | Measured |
| Last substantive update | Editorial record |
| Evidence present | Stats, sources, original data |
| Answer-first | Yes/no |
| Structured data | Types present |
| Action | Keep, improve, consolidate, redirect, delete |
| Priority | Impact × confidence ÷ effort |

**Decision rules**

- Zero clicks in 12 months, no links, no strategic role → delete or redirect.
- Impressions but low CTR → rewrite title and opening.
- Rankings 5–20 with thin content → expand and add evidence.
- Overlapping intent across URLs → consolidate.
- Strong links but poor content → rewrite before deleting.

---

## 19.3 Keyword research framework

**Step 1 — Seed.** Business model, products, problems, competitors, customer language.

**Step 2 — Expand.** Keyword tools, autocomplete, PAA, forums, sales calls, support tickets, site search.

**Step 3 — Classify.** Intent, funnel stage, entity, answer type.

**Step 4 — Quantify.** Volume range, difficulty, current position, business value.

**Step 5 — Map.** One primary intent per URL; record target and owner.

**Step 6 — Prioritise.** Value × winnability × strategic fit ÷ effort.

**Step 7 — Validate.** Check SERP composition; confirm the page type can satisfy intent.

---

## 19.4 Search intent analysis template

| Question | Answer |
|---|---|
| Query | |
| SERP features present | AI overview, PAA, snippet, pack, shopping, video |
| Dominant content type | Guide, listicle, product, category, tool, forum |
| Expected answer type | Definition, number, procedure, comparison, recommendation |
| User's likely next action | Read, compare, buy, call, book, download |
| Content contract | What the page must contain to satisfy |
| Our asset | URL or gap |
| Mismatch risk | Where our page type differs from the SERP |

---

## 19.5 Competitor analysis framework

**Selection.** Choose competitors by SERP overlap, not by brand familiarity. Include indirect competitors and aggregators.

**Dimensions**

| Dimension | What to record |
|---|---|
| Content coverage | Topics and clusters they own |
| Content depth | Evidence, originality, word count |
| Technical | Rendering, speed, structure |
| Authority | Referring domains, mentions, entity presence |
| SERP features | Which features they hold |
| AI citations | Which prompts cite them |
| Conversion | Offers, pricing, paths |

**Output.** A gap matrix: topics where demand exists, competitors rank, and you do not. Prioritise gaps where you have a credible right to compete.

---

## 19.6 Site investigation procedure (unfamiliar site)

1. Identify the business model and primary conversion.
2. Map the template set (home, category, product, article, location, support).
3. Crawl 500–2,000 URLs and inspect status, canonical, indexability, depth.
4. Check robots.txt, sitemaps, `hreflang`, structured data.
5. Review Search Console or equivalent access if available.
6. Sample SERPs for 20 priority queries; record who ranks and why.
7. Measure Core Web Vitals on the top five templates.
8. Review content quality on ten representative pages.
9. Check AI visibility on a 20-prompt panel.
10. Produce a findings list ordered by impact, with evidence for each.
