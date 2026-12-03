# 87. Crisis and recovery playbook

**Scope.** A sudden loss of visibility is a crisis because the cause is usually invisible for weeks. This chapter is the operating procedure: classify the event, preserve evidence, stop making it worse, and run recovery without damaging the site.

## 87.1 Classify before acting

The first hour is spent classifying, not fixing. Four classes, each with a different response:

| Class | Signals | First action |
|---|---|---|
| Technical incident | Errors, redirects, robots change at a known time | Check the release and the status codes |
| Index event | Indexed count falls, crawl collapses | Check coverage, messages and access |
| Ranking shift | Positions move across the site | Check the SERP and the intent of the queries |
| Surface shift | Rankings stable, clicks fall | Check answer surfaces and result layout |

A ranking shift and a surface shift look identical in a traffic chart. They have opposite responses: one needs content work, the other needs measurement work. Do not start rewriting content until the class is known.

## 87.2 The first 24 hours

1. Write the timeline: when the change was first observed, what it looked like, who saw it first.
2. Preserve evidence: a crawl, a fetch of key templates, the robots file, the sitemaps, and a search-results capture for a fixed query set.
3. Freeze structural changes. No migrations, no template rewrites, no mass deletions.
4. Check the obvious causes: a release in the last 14 days, a robots change, a DNS or CDN change, a certificate expiry, a server error burst.
5. Tell the people who need to know, with the class and what is being checked.

[STRONG: an error burst at crawl time is a common cause of a lasting decline even after errors stop; recovery timing is not predictable]

## 87.3 Diagnosis in the first week

Run the failing-stage method from `docs/22` to `docs/24` in order, and record each result with a date:

- Can crawlers fetch? Check status codes at the host and for key templates.
- Are pages indexed? Check coverage per section and messages.
- Do pages rank? Compare a fixed query sample with the pre-incident capture.
- Are clicks falling without ranking loss? Check the surfaces.
- Are impressions falling too? That points earlier in the chain, to indexing or access.

## 87.4 Communication

| Audience | What they need | Cadence |
|---|---|---|
| Executives | Class, impact range, decision needed | Daily for a week |
| Engineering | Evidence and specific checks | Continuous |
| Content | Whether to publish or freeze | Once, then on change |
| Customers | Only if the site is affected | On impact, factual |

Two rules. Never give a recovery date you cannot support. Never describe a cause you have not established.

## 87.5 Recovery by class

| Class | Typical action | Expected time | What not to do |
|---|---|---|---|
| Technical | Fix the fault, confirm crawl, wait | Weeks to months | Rewrite content |
| Index | Fix access, request recrawl, link | Weeks | Mass submit sitemaps daily |
| Ranking | Restore the changed template or content | Weeks | Change everything at once |
| Surface | Measure and adapt structure | Continuous | Chase rankings |
| Manual action | Fix, then request review | Weeks after fix | Disavow blindly |

Recovery timelines after crawl or index events are not predictable from outside, and any date given is a guess. Say so. [STRONG]

## 87.6 What not to do

- Do not migrate during a crisis. You will not know which change caused what.
- Do not delete pages in bulk. Deleting a page with demand is hard to reverse.
- Do not rewrite content that still ranks. It is not the failing stage.
- Do not disavow links without a documented reason; a disavow file is a blunt instrument.
- Do not buy links or tools promising recovery. There is no mechanism for it.

## 87.7 Post-incident review

One page, within two weeks of stability: the timeline, the class, the evidence that established it, the action that worked, the action that wasted time, and one control that would have caught it earlier.

## 87.8 Prevention controls

| Control | Catches | Cost |
|---|---|---|
| Pre-release crawl and render check | Rendering and routing faults | Low |
| 5xx alarm on the host | Server error bursts | Low |
| Robots and sitemap diff in CI | Accidental blocks | Low |
| Certificate and DNS expiry alarms | Silent access loss | Low |
| Weekly index coverage snapshot | Slow index decline | Low |
| Fixed query sample capture | Ranking and surface shifts | Low |

## 87.9 A worked recovery

Illustrative, invented: a site lost 60 percent of clicks in a day. The release log showed a deploy 14 hours earlier. A fetch of the category template returned a 200 with an empty main region; the template had moved content into a client-side component that failed. The fix restored server rendering in two days. Crawl recovered within a week, indexing within three weeks, and clicks within seven weeks.

The numbers are placeholders. The lesson is real: the failing stage was rendering, and it was found by fetching a template, not by reading a dashboard.

## 87.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Everything down at once | Access or robots | Fetch and robots diff |
| One template down | Template release | Fetch the template |
| Slow decline over weeks | Index or quality drift | Coverage snapshots |
| Clicks down, impressions flat | Surface change | Result capture |
| Recovery stalls after a fix | Crawl backoff | Status codes and recrawl requests |
