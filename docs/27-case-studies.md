# Part IX — Case Studies

## Documented patterns and clearly labelled hypotheticals

No case study here invents a company result. Where an example is illustrative, it is labelled **HYPOTHETICAL**. Where a documented public case exists, it is described at the level the public evidence supports, without invented numbers.

---

## 18.1 Documented public patterns

### 18.1.1 HouseFresh versus AI-generated affiliate sites

A small independent publisher of air-quality reviews documented a sustained decline in organic traffic and publicly attributed it to competition from AI-generated content and to changes in Google's result presentation. Google's public position is that its systems reward helpful, original content and that it does not target small sites.

**What the case illustrates.** Independent publishers face structural pressure from zero-click answers and scaled competitors; being original is necessary but not sufficient; visibility diversification matters.

**What cannot be concluded.** That a specific update targeted the site; that AI content caused the decline; that any particular remedy would reverse it.

**Lesson.** Build owned audience channels alongside search, and make originality legible through named authors, original testing and citable data.

### 18.1.2 Stack Overflow and AI answer absorption

The decline in traffic to large Q&A platforms as coding assistants answer questions directly is widely documented through public statements and third-party traffic analyses.

**Illustrates.** Answer engines can absorb the click for informational queries even when the source is cited.

**Lesson.** For Q&A and documentation sites, the strategic response is not to fight extraction but to own the underlying data, the community, and the machine-readable surface.

### 18.1.3 News publishers and AI Overviews

Multiple publishers have reported declines in referral traffic associated with AI summaries. Aggregated analyses have shown heterogeneous effects by query class and by publisher.

**Illustrates.** Effects are not uniform; measurement is difficult; licensing and control decisions are commercial, not only technical.

**Lesson.** Treat AI visibility as a portfolio decision: participate, license, or opt out, with the choice made per platform and per content type.

---

## 18.2 HYPOTHETICAL: SaaS documentation as an AEO engine

**Situation.** A B2B SaaS company has 400 documentation pages, a marketing blog with 900 posts, and declining organic traffic. Support tickets show users cannot find answers to configuration questions.

**Diagnosis.** Documentation ranks poorly because it is client-rendered and lacks headings phrased as questions. The blog targets head terms with generic content that duplicates competitors.

**Intervention.**

1. Server-render documentation.
2. Restructure each article with question-shaped headings and answer-first paragraphs.
3. Add a troubleshooting section per integration.
4. Consolidate 300 low-value blog posts into 40 substantive guides.
5. Implement `TechArticle` and `FAQPage` markup where accurate.
6. Link documentation from marketing pages with descriptive anchors.

**Expected mechanism.** Improved indexation and passage retrieval; better intent match; reduced cannibalisation.

**Measurement.** Indexed pages, impressions for question queries, snippet ownership, support-deflection rate, assisted conversions.

**Why labelled hypothetical.** No real company data is asserted. The mechanisms are documented; the outcome is a prediction.

---

## 18.3 HYPOTHETICAL: Local service business

**Situation.** A dental practice with three locations has one generic site and inconsistent directory listings.

**Diagnosis.** No location pages; NAP inconsistency; unverified profiles; reviews concentrated on one platform; no service-specific content.

**Intervention.** Verify and complete profiles; standardise NAP; build one page per location with staff, hours, parking, insurance and directions; add service pages with pricing ranges and FAQs; implement `Dentist` and `FAQPage` markup; request reviews systematically.

**Measurement.** Map-pack impressions, direction requests, calls, booked appointments by location.

---

## 18.4 HYPOTHETICAL: Ecommerce recovery after a migration

**Situation.** A retailer migrated platforms; organic revenue fell 40% within three weeks.

**Diagnosis.** Redirects mapped to category pages instead of products; canonical tags pointed to staging; faceted URLs became indexable; structured data lost.

**Intervention.** URL-level redirect mapping; canonical correction; facet rules; schema restoration; sitemap regeneration; re-crawl requests for top revenue URLs.

**Measurement.** Indexed count, ranking recovery by revenue cohort, revenue per organic session.

**Lesson.** Migration failures are usually mapping and configuration failures, not content failures.

---

## 18.5 How to read a case study

Ask:

1. What was the baseline, measured how?
2. What exactly changed, and when?
3. What else changed at the same time?
4. Was there a control?
5. Who is reporting, and what do they sell?
6. Would the result replicate on a different site?

A case study that cannot answer 1–4 is a story. Stories are useful for generating hypotheses and useless for allocating budget.
