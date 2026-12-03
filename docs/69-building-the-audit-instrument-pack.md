# 69. Building the audit instrument pack

**Scope.** An audit is only as good as the instruments behind it. This chapter specifies the small set of instruments worth building, each with an input, an output and an acceptance criterion, so that two people running the same audit reach the same conclusion.

## 69.1 Why build instruments instead of buying reports

A vendor report answers a question someone else chose. An instrument answers the question you chose, repeatably, and can be run again after a change.

Three properties make an instrument useful:

1. **Repeatable.** Same input, same output, on any day.
2. **Auditable.** Every number can be traced to a source and a date.
3. **Small.** It fits in a spreadsheet or a short script, and one person can maintain it.

Buy tools for data you cannot collect yourself. Build instruments for judgements only you can make.

## 69.2 The eight instruments

| Instrument | Input | Output | Owner |
|---|---|---|---|
| URL inventory | Crawl export | Table of URL, status, canonical, indexability, template | Engineering |
| Render parity | Raw HTML and rendered DOM per template | Field-by-field diff | Engineering |
| Index coverage | Section list and index checks | Indexed count per section | Search lead |
| Log summary | 28 days of server logs | Requests per bot per section | Engineering |
| Template register | Site templates | One row per template with rules | Search lead |
| Structured data audit | Rendered pages | Type, validity, visible-match per template | Content |
| Vitals tracker | Field data by template | p75 per metric, mobile and desktop | Engineering |
| Prompt panel | Fixed prompt list | Per-engine citation and accuracy | Search lead |

Eight is deliberate. More instruments than this in a quarter means none is maintained.

## 69.3 URL inventory: specification

- **Input.** A crawl of the host, respecting robots, with a realistic user agent.
- **Columns.** URL, HTTP status, final URL after redirects, canonical declared, canonical target, meta robots, template identifier, internal inlink count, last-modified.
- **Derived fields.** Indexable yes or no, orphan yes or no, redirect hops, duplicate family.
- **Acceptance.** Every commercially important URL appears; statuses verified by fetching a random sample of 1 percent manually.
- **Refresh.** Monthly, or after any release that changes routing.

## 69.4 Render parity: specification

- **Input.** Fetch of five templates with a plain HTTP client, then the same URL with a rendering client.
- **Compare.** Title, meta robots, canonical, H1, primary body text, internal links, structured data blocks.
- **Output.** A table of fields with present, missing and different.
- **Acceptance.** No field in the primary content is present only in the rendered version; if it is, the template fails.

Render parity is the single most valuable check for sites built with client-side frameworks. A page that looks correct in a browser and empty to a crawler is invisible, and no amount of content work repairs it. [STRONG]

## 69.5 Log summary: specification

- **Input.** Raw access logs covering at least 28 days, including bots.
- **Steps.** Normalise user agents, verify bots by reverse DNS where policy allows, aggregate by section and by response code, exclude asset requests.
- **Output.** Requests per verified bot per section per day, plus response code mix and the share of requests to non-indexable URLs.
- **Acceptance.** Verified bot traffic is separated from spoofed traffic; the verification method is written down.
- **Pitfall.** A high request count from an unverified user agent is not crawl budget. It may be a scraper.

## 69.6 Template register: specification

One row per template, containing: template name, example URL pattern, count of URLs, intended index state, canonical rule, structured data types, owner, and last reviewed date.

This register is the real audit deliverable. It converts thousands of URLs into a dozen decisions, and it is the document you hand to engineering.

## 69.7 Structured data audit: specification

- **Input.** Rendered HTML for a sample of each template.
- **Checks.** Type present, required properties present, values match visible content, no marked-up content that is hidden, no invalid nesting.
- **Output.** Pass or fail per template, with the failing property named.
- **Acceptance.** Every markup block corresponds to visible content on the same URL.

Markup that does not match visible content is a policy violation, not a missed opportunity. [CONFIRMED: search engine documentation requires markup to describe visible page content]

## 69.8 Vitals tracker: specification

- **Input.** Field data (real users), not lab data, segmented by template where the analytics allows.
- **Output.** p75 for the three Core Web Vitals, mobile and desktop, with sample size.
- **Acceptance.** Sample size stated; segments under a few thousand samples labelled as unstable.

Thresholds for context: Largest Contentful Paint 2.5 seconds, Interaction to Next Paint 200 milliseconds, Cumulative Layout Shift 0.1 at the 75th percentile. [CONFIRMED: web.dev thresholds; First Input Delay was retired in favour of INP]

## 69.9 Prompt panel: specification

Covered in detail in `docs/59`. Minimum viable version: 50 prompts, three runs each, one engine at a time, fixed region, dated.

## 69.10 Build, buy or borrow

| Need | Build | Buy | Borrow |
|---|---|---|---|
| Crawl | Only for small sites | Standard crawler | Free tier for one-off |
| Logs | Always, from raw logs | Log-analytics service | Hosting provider download |
| Vitals | Never; use field data | Vendor dashboard | Public dataset where available |
| Panel | Always, manually first | Vendor prompt tracking | A shared sheet |
| Structured data | Validate with the engine's own tool | Bulk validator | Template review |

## 69.11 Maintenance

Every instrument decays. Assign one owner, one refresh interval and one acceptance check. An instrument that has not been run for a quarter should be deleted, not kept as decoration.

## 69.12 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Two auditors disagree | Instrument not specified | Write input, output and acceptance |
| Numbers change every run | Non-repeatable crawl or render | Fix user agent and date |
| Report unusable by engineering | No template-level summary | Build the template register |
| Logs show huge crawl, no index change | Spoofed bots or non-indexable URLs | Verify bots and URL mix |
| Vitals look good, field data disagrees | Lab data used as field data | Segment and state sample size |
