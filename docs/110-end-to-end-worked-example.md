# 110. An end-to-end worked example

**Scope.** One continuous programme, from first audit to reported result, with decisions and numbers. Everything here is illustrative and invented; the sequence and the reasoning are the content.

## 110.1 The starting position

The example site is a B2B service business with 4,200 URLs, three templates, and one person responsible for search. Analytics showed organic sessions down 22 percent year on year, with impressions flat. Nobody could say which stage had failed.

That combination, sessions down and impressions flat, pointed at the surface rather than at access: pages were still being shown, and fewer people were clicking. It did not rule out a content problem, so the first work was a baseline rather than a change.

## 110.2 Week one: baseline and access

The baseline was captured in two days: a crawl inventory, indexed counts per section, a 100-query ranking sample, a 50-prompt panel run three times, field vitals by template, and 28 days of logs.

The access audit found three defects:

1. The primary content of the case-study template was rendered only in the browser, so the crawler saw a heading and a form.
2. Ninety of the 4,200 URLs were orphans, all in a resources section added eight months earlier.
3. The canonical on the pricing template pointed at a legacy URL that redirected back, creating a loop of two hops.

**Decision.** Fix access first. No content work until the case-study template rendered on the server.

## 110.3 Weeks two to four: template fixes

The three defects were fixed in one release, with a pre-release fetch of every template and a robots diff.

| Change | Effect measured |
|---|---|
| Server rendering for case studies | Crawl requests to the template up from 40 to 900 per week |
| Internal links from the hub | Orphans down from 90 to 11 |
| Canonical loop removed | Correct consolidation of 30 pricing URLs |

Impressions from case studies rose within three weeks. Sessions did not move yet, which was expected: the pages now existed in the index, but their passages still buried the answer under a customer logo and three paragraphs of introduction.

## 110.4 Weeks five to eight: content

A brief was written for each of the twelve case studies, with one target question each, an answer in the first two sentences, the outcome numbers with a method, and a non-goal that excluded pricing.

Before and after, one case study:

- Before: We are proud to have partnered with a leading logistics provider on their digital transformation journey.
- After: A logistics client cut warehouse picking errors by 38 percent in six months by replacing paper lists with handheld scanning, measured across 14 sites.

**Decision.** Rewrite twelve pages, not all forty. The twelve were the ones attached to the queries with commercial intent.

## 110.5 Weeks nine to twelve: answers

The panel was frozen at version 2 and run three times per prompt. Presence in engine A was 14 percent at baseline and 16 percent after the access fixes, which is inside the noise band and was not reported as a gain.

After the content rewrites, presence in engine A was 29 percent. The control set of ten prompts attached to pages that were not rewritten moved from 18 to 20 percent, which is inside the noise band.

The diagnosis for the seven prompts that still failed: in five, the page was retrieved but the citation went to a competitor with a dated benchmark; in two, the answer was cited but quoted the wrong figure from an undated chart.

## 110.6 The result reported

| Metric | Baseline | Quarter end | Method |
|---|---|---|---|
| Qualified sessions from organic | 1,900 per month | 2,400 per month | Analytics, defined event |
| Sessions from case studies | 210 per month | 380 per month | Analytics, template segment |
| Presence in engine A | 14 percent | 29 percent | Panel v2, three runs, 50 prompts |
| Indexed coverage of resources | 0 percent | 92 percent | Counted, dated |

Sessions overall were still down 8 percent year on year, because the surface shift continued and the definitional pages lost clicks. The report said so in the headline, rather than presenting the improvement as a recovery.

## 110.7 What the example shows

1. The first three defects were access defects, found by fetching a template, not by reading a dashboard.
2. The content work only mattered after the pages could be indexed.
3. The panel gain was reported with a control set and a noise band.
4. The overall decline was reported alongside the improvement.
5. Each change had one expected effect and one measurement.

## 110.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Sessions down, impressions flat | Surface change | Result capture |
| Impressions down, rankings stable | Index loss | Coverage per section |
| Template fixed, no traffic change | Passage structure | First two sentences |
| Panel gain without control | Platform change | Control set |
| Rewrites at scale, no result | Access not fixed first | Fetch a template |
