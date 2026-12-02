# Part VI — Diagnostics (3 of 3)

## Technical, content and business diagnostics

---

## 15.1 Core Web Vitals failing in the field but passing in the lab

**Cause.** Field data reflects real devices, networks and third parties; lab data reflects a synthetic run.

**Procedure.** Segment field data by device and connection. Identify the worst template. Use real-user monitoring to find the slowest interactions. Check third-party scripts that load only for some users (consent tools, A/B testing, ads).

**Remedy.** Fix the field bottleneck, not the lab score.

---

## 15.2 Duplicate content across locales

**Symptoms.** One locale outranks another; wrong language shown to users.

**Causes.** Machine translation without localisation; missing or conflicting `hreflang`; canonical pointing to a single language; identical boilerplate dominating.

**Procedure.** Audit `hreflang` reciprocity and canonical consistency. Compare content similarity between locales. Check `lang` attributes.

**Remedy.** Self-canonical each locale; implement reciprocal `hreflang` with `x-default`; localise substantively (currency, examples, regulations); avoid translating navigation only.

---

## 15.3 Ecommerce: category pages not ranking

**Causes.** Thin category copy; faceted URLs cannibalising; internal search pages indexed; product pages competing with category; missing internal links from related content.

**Procedure.** Map query→landing page. Check which URL ranks for the head term. Audit facet indexation. Compare category pages to competitors on unique value.

**Remedy.** Consolidate facets; write genuinely useful category content; link from editorial content; differentiate product versus category intent.

---

## 15.4 Local: not appearing in the map pack

**Causes.** Incomplete or unverified profile; inconsistent NAP; weak proximity; few reviews; low prominence; category mismatch.

**Procedure.** Audit profile completeness, categories, service areas, hours, photos and reviews. Check NAP consistency across major directories. Compare with competitors in the pack.

**Remedy.** Complete and verify the profile; fix citations; build reviews; publish location pages with unique content; earn local links and mentions.

---

## 15.5 Migration lost traffic

**Causes.** Missing or incorrect redirects; redirect chains; canonical errors; lost internal links; lost structured data; changed URL patterns without mapping; temporary noindex left in place; analytics gap.

**Procedure.** Crawl the old site (from archive or staging) and the new site; build a URL-level diff. Test every old URL for status and final destination. Compare templates for metadata, schema and internal links. Check `robots.txt` and `hreflang`.

**Remedy.** Restore redirects at URL level; fix chains; re-implement metadata and schema; update sitemaps; request re-crawl of priority URLs.

**Verification.** Indexed count recovers; rankings return over 4–12 weeks; log redirect hits decline.

---

## 15.6 Rankings improved but revenue did not

**Causes.** Wrong keywords (informational instead of commercial); SERP features absorbing clicks; poor landing-page conversion; mismatched intent; traffic quality; attribution error.

**Procedure.** Segment organic sessions by landing-page intent. Compare conversion rate by query class. Check whether the ranking queries are pre-purchase. Review the page's conversion path.

**Remedy.** Shift targeting to commercial intent; improve page experience and offers; add mid-funnel content that routes to conversion; fix attribution definitions.

---

## 15.7 Content team producing volume with no growth

**Causes.** Cannibalisation; topics outside the site's authority; no internal linking; no differentiation; scaled content with no added value; wrong intent match.

**Procedure.** Cluster pages by query overlap. Identify pages with zero clicks after six months. Compare each page to the ranking set. Check internal links per new page.

**Remedy.** Consolidate; prune; link; differentiate with original evidence; slow down and improve quality.

---

## 15.8 Stakeholder pressure for quick wins

**Symptoms.** Requests for guaranteed rankings, rapid fixes, or "just add keywords".

**Response framework.**

1. Restate the business goal.
2. Show the mechanism and the realistic timeline.
3. Offer a portfolio: fast eligibility fixes, medium-term content improvements, long-term authority work.
4. Define leading indicators so progress is visible before revenue arrives.
5. Decline to promise outcomes you do not control.

This is a diagnostic problem in disguise: the request usually reflects a measurement gap, not a knowledge gap.

---

## 15.9 Universal diagnostic template

| Field | Content |
|---|---|
| Symptom | Observable, dated, quantified |
| Scope | Templates, markets, devices affected |
| Hypotheses | Ranked, each falsifiable |
| Evidence required | Specific reports or tests |
| Procedure | Steps, tools, sample sizes |
| Interpretation rules | What result supports which hypothesis |
| Remedy | Ordered by impact and reversibility |
| Risk | What could break |
| Verification | Metric, window, control |
| Owner and date | Accountability |
