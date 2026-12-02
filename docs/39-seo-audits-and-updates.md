# Part II — SEO (9 of 9)

## Audits, updates, recovery, automation and enterprise

---

## 28.1 The SEO audit that finds real problems

Most audits fail because they produce a list of issues without impact, evidence or sequence. A professional audit produces four things: measured baselines, prioritised findings with evidence, owners, and a verification plan.

### 28.1.1 Audit sequence

1. **Business context.** Model, conversion, markets, seasonality.
2. **Measurement integrity.** Analytics, consent, Search Console access, definitions.
3. **Eligibility.** Crawl, render, index, canonical, status codes.
4. **Architecture.** Click depth, orphans, internal links, facets.
5. **Content.** Intent match, depth, evidence, freshness, duplication.
6. **Authority.** Links, mentions, entity presence.
7. **Experience.** Core Web Vitals, mobile, accessibility.
8. **Answer and AI visibility.** Snippets, PAA, AI citations, accuracy.

### 28.1.2 Findings format

| Field | Content |
|---|---|
| Finding | Specific and measurable |
| Evidence | Report, URL, screenshot, log line |
| Impact | Revenue or traffic at risk, estimated |
| Confidence | Evidence class |
| Effort | Engineering or content hours |
| Remedy | Specific change |
| Owner | Team or person |
| Verification | Metric and window |

---

## 28.2 Algorithm updates

### 28.2.1 Types

| Type | Description | Detection |
|---|---|---|
| Core updates | Broad changes to core ranking systems | Official announcement; wide volatility |
| Spam updates | Enforcement against policy violations | Spam policy announcements |
| Feature/system updates | Specific systems (reviews, page experience) | Documentation |
| Unannounced changes | Continuous experimentation | Volatility tools and anomalies |

Not every traffic change is an update. Seasonality, demand, competitors, technical regressions, SERP layout and measurement errors are more common causes.

### 28.2.2 Triage procedure for a traffic drop

1. Confirm the drop is real: tags, consent, filters, reporting.
2. Segment by page group, query type, device and country.
3. Check index status and canonicalisation changes.
4. Check technical changes: deployments, redirects, robots, CDN.
5. Check SERP changes: new AI overview, feature expansion, new competitor.
6. Check seasonality and demand.
7. Check manual actions and security issues.
8. Correlate with official updates and volatility trackers.
9. Rank hypotheses by evidence.
10. Fix causes; re-measure in a defined window.

### 28.2.3 Recovery after a core update

Google's guidance is consistent: there is no fix for a core update, because it reflects reassessment relative to the whole web. Recovery requires substantive improvement: usefulness, originality, depth, expertise signals, user experience and genuine authority. Recovery timelines range from weeks to multiple update cycles, and some losses are permanent because the competitive set changed.

---

## 28.3 What not to do after a drop

- Do not mass-delete content without analysis.
- Do not change URLs speculatively.
- Do not disavow links reflexively.
- Do not stuff keywords into titles in panic.
- Do not change dates without new substance.
- Do not assume a penalty; most drops are not manual actions.

---

## 28.4 Automation and AI-assisted workflows

### 28.4.1 Where automation genuinely helps

| Task | Approach | Caution |
|---|---|---|
| Crawl monitoring | Scheduled crawls with diffing | Server load, robots compliance |
| Index monitoring | API checks on priority URL sets | Rate limits |
| Rank tracking | Permitted APIs or tools | Personalisation, terms of service |
| Log analysis | ETL plus dashboards | Bot verification |
| Content inventory | CMS API extraction | Taxonomy drift |
| Internal link suggestions | Graph analysis and embeddings | Human review |
| Schema generation | Templated from structured data | Validation |
| Brief generation | LLM-assisted outlines | Originality and fact-checking |
| Anomaly detection | Statistical process control | False positives |

### 28.4.2 Where AI assistance fails

- Factual claims: models confabulate; require sources.
- Original insight: models reproduce the modal view.
- SERP interpretation without live tooling.
- Compliance-sensitive verticals without expert review.
- Scaled content without added value, which is a spam policy violation.

### 28.4.3 A responsible AI content workflow

1. Human defines intent, audience and evidence requirements.
2. Research from primary sources and original data.
3. AI drafts from a detailed brief with citations.
4. Expert reviews facts and adds experience.
5. Editor checks clarity, tone and originality.
6. Technical checks: schema, links, metadata, accessibility.
7. Publish with visible author, date and update policy.
8. Monitor and update on evidence.

The dividing line between acceptable and abusive AI use is added value, not the tool.

---

## 28.5 Enterprise SEO

### 28.5.1 What changes at scale

- Change velocity is constrained by release cycles and compliance review.
- Ownership is distributed across engineering, product, content and regional teams.
- Templates dominate; one fix affects millions of URLs.
- Data volume requires sampling and automation.
- Stakeholder communication determines whether work ships.

### 28.5.2 Operating model

| Function | Responsibility | Artefact |
|---|---|---|
| Technical governance | Crawl/index health, performance, releases | SEO requirements in the SDLC |
| Content operations | Briefs, quality gates, refresh cycles | Editorial standards and inventory |
| Analytics | KPI definitions, dashboards, experiments | Measurement plan |
| Platform | Templates, CMS, structured data | Component library with SEO contracts |
| Regional | Localisation and market nuance | Locale playbooks |
| Executive | Prioritisation and funding | Business case tied to revenue |

### 28.5.3 Getting work shipped

- Translate issues into business impact.
- Attach every request to a ticket with acceptance criteria and a test plan.
- Provide engineering-ready specifications, not advice.
- Instrument the fix so the effect is measurable.
- Build SEO into CI: canonical, robots, status codes, CWV budgets, schema validity.
- Maintain a quarterly roadmap with explicit trade-offs.

---

## 28.6 Prioritisation model

Score: impact, confidence, effort (inverted), risk (inverted), time to effect, coverage. Priority = (impact × confidence × coverage) / (effort × risk).

Sequence: eligibility, measurement, intent alignment, depth and quality, architecture, authority, expansion, experimentation.

Doing authority before eligibility is the most common expensive mistake: earning links to pages that cannot be indexed.
