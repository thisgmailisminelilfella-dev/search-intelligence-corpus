# 89. The operating calendar

**Scope.** `docs/61` covers the shape of 90-day and 12-month plans. This chapter is the calendar itself: what happens in each month, why, and what must not happen in the months where change is dangerous.

## 89.1 The year has three kinds of month

| Kind | Months | Rule |
|---|---|---|
| Structural | January, February, July, August | Migrations and template changes |
| Content | March, April, September, October | Publishing and refresh |
| Freeze | May, June, November, December | No structural change; measure only |

The freeze months are not idle months. They are the months when commercial risk is highest in most businesses, so the site should be stable and the team should be measuring what the structural months produced.

## 89.2 The monthly calendar

| Month | Primary work | Rituals | Do not |
|---|---|---|---|
| January | Access and index audit; baseline capture | Panel run, coverage snapshot | Rewrite content |
| February | Template fixes; render parity; canonical rules | Weekly coverage review | Migrate platforms |
| March | Briefs and rewrites for revenue clusters | Fortnightly content review | Change templates |
| April | Answer surfaces; passage restructure | Panel run, SERP capture | Launch new sections |
| May | Measure; consolidate; retire thin pages | Monthly report | Structural changes |
| June | Mid-year review; budget case for the second half | Executive report | Large content launches |
| July | Migration or architecture change, if approved | Pre-release crawl, post-release crawl | Content rewrites at the same time |
| August | Finish structural work; validate | Coverage and log review | Start a second structural change |
| September | Content refresh at scale | Refresh queue review | Migrations |
| October | Link work, digital PR, entity hygiene | Authority and entity audit | Template changes |
| November | Peak readiness; stop changes | Daily error monitoring | Any structural release |
| December | Review the year; write decisions | Annual review, next-year plan | New initiatives |

## 89.3 Why the freeze months exist

A change shipped in a peak month cannot be measured. Any movement in traffic is confounded by seasonality, and a decline cannot be attributed. The freeze is a measurement decision as much as a commercial one.

If the business has no peak, choose two months anyway and treat them as a control period. A year with no control period has no baseline.

## 89.4 Capacity planning

| Work type | Effort | Constraint |
|---|---|---|
| Template fix | Small, high yield | Engineering queue |
| Content rewrite | Medium per page | Editorial capacity |
| Migration | Large | Engineering plus search |
| Panel and measurement | Low per cycle | Discipline |
| Link and PR | Continuous | Budget |

A year with four template fixes and forty content rewrites is usually better than one with forty template fixes. The constraint is the engineering queue, so choose the four carefully.

## 89.5 The rituals that must not slip

- Weekly: access diff and coverage review.
- Monthly: panel run, report, change log review.
- Quarterly: entity audit, instrument maintenance, maturity check.
- Annually: source registry review, decision record audit, plan rewrite.

A ritual that slips once is a scheduling problem. A ritual that slips twice should be removed or reassigned, because an unrun ritual is worse than no ritual: it creates false confidence.

## 89.6 Seasonality in measurement

| Comparison | Use when | Caveat |
|---|---|---|
| Month on month | No seasonality | Rare outside B2B |
| Year on year | Strong seasonality | Cannot see a recent change |
| Matched weeks | Short windows | Noisy |
| Rolling 28 days | Operational monitoring | Hides step changes |

Report the comparison method with the number. A year-on-year comparison after a change in July will not show the change until the following July, which is why the change log exists.

## 89.7 A worked year

Illustrative, invented: a retailer spent January and February fixing rendering on category templates, March and April rewriting the twenty highest-revenue category pages, May and June measuring and retiring 400 thin pages, July and August migrating to a new URL structure with redirects, September and October refreshing buying guides, and November and December frozen.

Organic revenue finished 19 percent higher year on year. The migration was the riskiest work and the only month where the change log recorded a decline, which recovered within six weeks.

## 89.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Every quarter has a false alarm | Changes shipped in peak | Calendar and release dates |
| No measurable effect all year | Work not template-level | Change log |
| Migration every year | No architecture decision | Decision record |
| Team always firefighting | No freeze period | Calendar adoption |
| Plan rewritten every quarter | No annual review | December review |
