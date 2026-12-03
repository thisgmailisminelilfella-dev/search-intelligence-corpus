# 68. Programme setup: the first 90 days

**Scope.** This chapter is the opening sequence for a search-intelligence programme that has to produce defensible evidence within one quarter. It assumes a site that already serves traffic and a team of one to five people. It is deliberately conservative: nothing here requires a redesign, a replatform or a new tool licence.

## 68.1 Why the first 90 days decide the rest

Most programmes fail in one of two ways. They change many things at once and cannot attribute the result, or they audit for a quarter and change nothing. Both end with a report nobody trusts.

The sequence below avoids both by fixing three constraints up front:

1. **One measurement panel, frozen before any change.** Without a stable panel, every later comparison is invalid.
2. **A small number of changes, each dated and reversible.** Two or three per template, not twenty.
3. **A named owner per workstream.** Unowned work does not ship.

## 68.2 Before touching anything: the baseline capture

Everything in this section must be captured before the first change. Once a change ships, the baseline is gone.

| Artefact | Source | Why it must exist before change |
|---|---|---|
| URL inventory with status codes | Crawl | Cannot measure coverage change without it |
| Indexed URL count by section | Site query operator or engine reports | Index coverage baseline |
| Ranking sample for 100 queries | Fixed device, region, date | Ranking movement baseline |
| Prompt panel, 50 to 100 prompts | Manual, fixed sessions | Answer visibility baseline |
| Field Core Web Vitals at p75 | Field data, mobile and desktop | Performance baseline |
| Crawl request counts by bot | Server logs, 28 days | Crawl budget baseline |
| Analytics baseline, 12 months | Analytics | Seasonality and trend |
| Search demand estimate per cluster | Keyword tool, labelled as estimate | Demand baseline |

Store these in one place with a capture date. A baseline without a date is a memory, not a measurement.

## 68.3 Week 1: access and truth

The first week answers one question: can the engines see the site?

1. Fetch `robots.txt` for each host and read it line by line. Remove nothing yet; record what is blocked.
2. Verify the sitemap index returns 200, is referenced from robots, and lists only indexable URLs.
3. Check for accidental `noindex` on templates you believe are indexed.
4. Compare the crawl inventory against the sitemap and against navigation. List orphans.
5. Confirm the canonical rule per template: self-referential where intended, cross-canonical only for true duplicates.
6. Check server responses for soft 404 patterns, redirect chains longer than one hop, and 5xx under load.

Deliverable: a one-page access statement listing each host, each bot allowed or blocked, and each template's intended index state.

[CONFIRMED: robots.txt handling follows RFC 9309; a blocked resource prevents crawling, not indexing of already-known URLs]

## 68.4 Weeks 2 to 4: eligibility

Eligibility work is unglamorous and it is where most recovery happens. Four checks in order:

1. **Render parity.** Compare the server response with the rendered DOM for the five most important templates. If the primary content is client-side only, engines may see an empty page. [STRONG: rendering is documented as part of crawling; the exact rendering pipeline is not fully published]
2. **Duplicate families.** Facets, pagination, parameters and variants. Decide the canonical rule per family and apply it once, in the template.
3. **Internal links.** Confirm that every commercially important URL is reachable within three clicks of the home page by an actual link, not a script-only menu.
4. **Structured data.** Only the types that match visible content. Validate and record the error count per template.

Each of these is a template-level change. If a template holds 10,000 URLs, one fix moves all of them, which is why template work beats page-by-page work.

## 68.5 Month 2: content and demand

By now you know what is indexed and what is eligible. The second month decides where content effort goes.

1. Build a topical map for the three clusters that carry revenue, not the whole site.
2. For each cluster, list the questions the demand actually contains, from real query data and real support questions.
3. Mark which questions have no adequate page. Those are the gaps worth writing.
4. For pages that exist, check that the answer is in the first two sentences. Rewrite the opening passage where it is not (`docs/52`).
5. Do not publish new pages while the gaps on existing pages are open. New pages inherit the same weakness.

## 68.6 Month 3: answers and evidence

1. Freeze the prompt panel and run it three times per prompt (`docs/59`).
2. For each failing prompt, diagnose the state: not retrieved, retrieved not cited, cited inaccurately.
3. Fix the diagnosed cause on one page, then re-run the same panel. One change, one measurement.
4. Record the result whether it worked or not. Negative results are evidence too.

## 68.7 Cadence and roles

| Ritual | Frequency | Owner | Output |
|---|---|---|---|
| Access check | Weekly | Engineering | Access statement diff |
| Index coverage review | Weekly | Search lead | Section-level coverage table |
| Panel run | Monthly | Search lead | Per-engine citation report |
| Content review | Fortnightly | Editor | Published, revised, retired list |
| Business review | Monthly | Owner | Qualified sessions and revenue |
| Change log entry | Per change | Whoever ships | Date, change, expected effect |

The change log is the single most valuable artefact of the first quarter. It is what lets you explain a movement six months later.

## 68.8 Gates and stop conditions

A gate is a decision point with a written criterion. Three are enough for the first quarter:

- **Gate 1, end of week 1.** If the primary content is not in the server response, stop content work and fix rendering first. Content written for an invisible page is wasted.
- **Gate 2, end of month 2.** If index coverage of the target sections has not moved after template fixes, stop publishing and escalate access. More content will not fix a discovery failure.
- **Gate 3, end of month 3.** If the panel shows no movement after diagnosed fixes, stop the answer programme and re-examine demand fit. The topic may not be one engines answer from the open web.

## 68.9 What not to do in the first 90 days

- Do not migrate the platform and change content in the same quarter.
- Do not buy a tool before the baseline exists; you will not know what the tool is measuring.
- Do not run an A/B test on ranking, which you cannot control.
- Do not chase every prompt in the panel; fix the ones tied to revenue first.
- Do not promise a recovery date. Recovery timing after a crawl or index event is not predictable from outside. [STRONG]

## 68.10 Diagnostic table

| Symptom at day 90 | Likely cause | First check |
|---|---|---|
| No index change at all | Access or rendering failure | Access statement and render parity |
| Index up, rankings flat | Content answers the wrong intent | Query-to-page mapping |
| Rankings up, sessions flat | Zero-click substitution | Presence share and branded demand |
| Panel flat after fixes | Topic not answered from open web | Prompt set fit |
| Everything moved, nothing attributable | Too many changes at once | Change log review |
