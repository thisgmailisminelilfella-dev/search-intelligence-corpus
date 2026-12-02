# Part II — SEO (4 of 8)

## URLs, status codes, on-page work, keyword research

---

## 2.7 URLs, status codes and redirects

### 2.7.1 URL design

- Short, readable, stable.
- Lowercase, hyphen-separated.
- No unnecessary parameters when a slug is meaningful.
- Reflect hierarchy where it aids users, not for keyword stuffing.
- Avoid changes without cause; each costs equity and requires redirects.

### 2.7.2 Status codes and their SEO meaning

| Code | Meaning | SEO effect |
|---|---|---|
| 200 | OK | Indexable |
| 301/308 | Permanent redirect | Consolidates signals to target |
| 302/307 | Temporary redirect | Signals may stay with original |
| 304 | Not modified | Efficient re-crawl |
| 404 | Not found | Page removed over time |
| 410 | Gone | Faster removal signal than 404 |
| 429 | Too many requests | Crawl throttling; fix rate limits |
| 5xx | Server error | Crawl reduction; pages may drop if persistent |
| Soft 404 | 200 with not-found content | Treated as 404; avoid |

### 2.7.3 Redirect engineering

- Use 301 for permanent moves, including domain and protocol changes.
- Redirect to the most relevant target, not always the homepage.
- Avoid chains and loops; collapse to a single hop.
- Keep redirects indefinitely for high-value legacy URLs.
- Update internal links to point directly at the final target.
- Preserve query strings only when they change the content.
- For mass moves, map old to new at URL level and validate with a crawl diff.

---

## 2.8 On-page SEO

### 2.8.1 The elements and what they do

| Element | Purpose | Common error |
|---|---|---|
| Title | Primary relevance and click driver | Keyword stuffing, truncation, duplication |
| Meta description | Snippet copy, not a ranking factor | Ignoring it; engines often rewrite |
| H1 | Topic signal and user orientation | Multiple H1s or none |
| Subheadings | Structure and passage semantics | Decorative headings with no information |
| Body content | Relevance, depth, answerability | Thin, generic, off-intent |
| Internal links | Discovery and context | Orphan pages, vague anchors |
| Images and alt | Accessibility and image search | Missing alt, decorative alt spam |
| Structured data | Understanding and eligibility | Invalid markup, mismatch with visible content |
| Canonical | Duplication control | Wrong target, conflicting signals |

### 2.8.2 Titles: a working method

1. Lead with the primary concept, not the brand.
2. Include the distinguishing qualifier (year, location, model, audience).
3. Keep under roughly 60 characters where possible; truncation is by pixel width.
4. Write for the click, not the crawler, while staying accurate.
5. Use the brand suffix only when it adds trust.
6. Test at scale with CTR-by-position analysis; beware confounds.

### 2.8.3 Content quality checklist

- Does it demonstrate first-hand experience or original evidence?
- Does it answer the query completely, including follow-ups?
- Is there a reason for it to exist beyond ranking?
- Would a reader get value without clicking anything else?
- Is expertise identifiable and visible?
- Are claims sourced and dates accurate?
- Is it free of manipulative tactics?

### 2.8.4 Anti-patterns that are policy violations

- Keyword stuffing in titles, alt text and footers.
- Doorway pages with no unique value per location or query.
- Scaled content abuse: mass-generated pages without added value, regardless of production method.
- Hidden text or links; cloaking; fake freshness.
- Snippet manipulation that misrepresents the page.

Google's spam policies list these explicitly, and enforcement can be site-wide.

---

## 2.9 Keyword research

### 2.9.1 Purpose

Keyword research is demand discovery: what people search, in what words, with what intent, at what volume, and what they expect to receive.

### 2.9.2 Data sources and their biases

| Source | Gives | Bias |
|---|---|---|
| Keyword Planner | Volume ranges, CPC | Ranges; advertiser-centric |
| Search Console | Actual impressions, clicks, position | Only queries you already appear for |
| Third-party tools | Estimated volume, difficulty, SERP data | Modelled volume; panel-based |
| Autocomplete and related | Real phrasing | Popularity-biased |
| People Also Ask | Question demand | Expansion-biased |
| Reddit and forums | Language, unmet needs | Non-representative |
| Sales and support tickets | Commercial language | Small samples, high value |
| Internal site search | On-site demand | Reflects content gaps |
| AI assistants | Ideation | Hallucination risk; validate |

Never plan solely on estimated volume. A 200-volume query with buying intent can outperform a 20,000-volume informational query.

### 2.9.3 Intent classification

1. Search in an incognito, geo-appropriate session.
2. Record SERP features, dominant content types and domains.
3. Infer the task the user is completing.
4. Classify: informational, commercial, transactional, navigational, local.
5. Check whether your site can satisfy that task.
6. Record the content contract the SERP implies.

SERP composition is the strongest available signal of intent. If the top ten are comparison articles, a product page will not rank regardless of optimisation.

### 2.9.4 Keyword-to-page mapping

- One primary intent per page.
- Group variants the same page can satisfy.
- Never create two pages for the same intent; they cannibalise.
- Map each keyword to a page type.
- Record owner, status and target URL in a living document.

Cannibalisation diagnosis: filter Search Console by query and look for multiple URLs alternating impressions. Fix by consolidating, differentiating intent, or canonicalising.
