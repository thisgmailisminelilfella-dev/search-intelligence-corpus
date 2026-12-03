# 94. Appendix A: audit checklists

**Scope.** Printable checklists for an audit, one per area. Each item is a check with an observable result, not a task with an opinion. Use the checklists in the order given: an audit that starts with content and ends with access will recommend the wrong work.

## 94.1 Access

- [ ] `robots.txt` returns 200 on every host and is syntactically valid.
- [ ] Each user agent group is read; blocked paths are listed and owned.
- [ ] The sitemap index is referenced from robots and returns 200.
- [ ] No important directory is blocked for CSS, JavaScript or images.
- [ ] `noindex` appears only on pages intended to be excluded.
- [ ] Redirect chains are at most one hop; loops are zero.
- [ ] Soft 404 patterns are identified and fixed or intended.
- [ ] Staging and preview hosts require authentication and are not indexable.
- [ ] Certificates are valid and monitored for expiry.
- [ ] The crawler's user agent receives the same content as a normal visitor.

## 94.2 Rendering

- [ ] Fetch five key templates with a plain HTTP client and with a rendering client.
- [ ] Title, meta robots, canonical, H1 and primary body are present in the raw response.
- [ ] Internal links are anchors in the raw response, not script-generated only.
- [ ] Structured data is present in the raw response.
- [ ] The render diff is recorded per template with a date.
- [ ] No primary content depends on interaction, consent or a click.
- [ ] No critical content is served only after a third-party script succeeds.

## 94.3 Indexation

- [ ] Indexed count captured per section with the method and date.
- [ ] Sections with coverage below expectation are listed.
- [ ] Pages that are indexed but should not be are listed.
- [ ] Duplicate families are identified: facets, parameters, pagination, variants.
- [ ] Canonical rules per family are written and applied in a template.
- [ ] Orphans are listed from a crawl, with the count and age.
- [ ] New sections from the last quarter are checked for discovery latency.

## 94.4 Architecture and internal links

- [ ] Every commercial section is reachable from the home page in three clicks.
- [ ] Each hub reaches every child without search or filters.
- [ ] Median crawl depth is recorded, and the deepest important pages named.
- [ ] Inlink distribution is recorded for the top twenty revenue pages.
- [ ] Anchor text describes the target, with no generic phrases on important links.
- [ ] Pagination exposes crawlable paths to deeper pages.
- [ ] No internal links use `nofollow` without a reason recorded.

## 94.5 On-page

- [ ] One H1 per page, with a logical heading order.
- [ ] The answer to the target question is in the first two sentences.
- [ ] Titles describe the page, with no keyword stuffing or truncation of meaning.
- [ ] Canonical is self-referential on canonical pages.
- [ ] No page carries two conflicting canonicals, robots directives or titles.
- [ ] Images have alt text that describes function.
- [ ] Each page has one clear next action.

## 94.6 Structured data

- [ ] The type matches the page purpose, and only types that describe visible content are emitted.
- [ ] Required properties are present for each type in use.
- [ ] Values match the visible page: price, availability, dates, author, rating.
- [ ] Identifiers are stable and consistent across pages.
- [ ] Validation passes with zero errors on a sample of each template.
- [ ] A generation path exists from a source of truth, not hand editing.
- [ ] A weekly sample checks for drift.

## 94.7 Performance

- [ ] Field data captured at p75 for the three Core Web Vitals, mobile and desktop.
- [ ] Segment by template; the worst template is named.
- [ ] Sample sizes are stated, and small segments are labelled unstable.
- [ ] The Largest Contentful Paint element is identified per template.
- [ ] Third-party scripts are listed with load order and necessity.
- [ ] Response time for crawlers is measured at the edge and at the origin.

## 94.8 Content

- [ ] A brief exists for each page in the target clusters.
- [ ] The target question is real demand, drawn from a named source.
- [ ] Specific claims carry a source and a date.
- [ ] Each cluster has a page per question, with no two pages answering the same question.
- [ ] Pages past their review date are listed.
- [ ] Non-goals are recorded for each page.

## 94.9 Answer surfaces and citation

- [ ] A prompt panel exists, with version, date, region and engines.
- [ ] Each prompt is recorded verbatim, and repeated at least three times.
- [ ] Per-engine results are reported separately, with citations stored.
- [ ] Failures are classified as not retrieved, retrieved not cited, or cited inaccurately.
- [ ] At least one diagnosed cause has an assigned owner and a test.
- [ ] Citation URLs are mapped to canonical pages.

## 94.10 Measurement and governance

- [ ] A baseline exists for each metric, with a date and method.
- [ ] Each reported metric has a comparison period and an attribution method.
- [ ] At least one control set or holdout exists for any causal claim.
- [ ] The change log records every change with a date and an expected effect.
- [ ] Decision records exist for the seven recurring decisions.
- [ ] The emergency authority is named, and has been used or tested once.

## 94.11 How to use the checklists

1. Complete 94.1 to 94.3 before reading anything else. They determine whether the rest matters.
2. Record the result of each item as pass, fail, or not checked, with a date.
3. Convert every fail into one sentence with an owner, and nothing else.
4. Re-run the same checklist after the fix, and store both versions.

A checklist that is completed once is an audit. A checklist that is completed every quarter is a control.
