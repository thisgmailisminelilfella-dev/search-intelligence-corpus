# 102. Appendix I: failure catalogue

**Scope.** Thirty named failure modes, each with the symptom that reveals it, the mechanism that causes it and the smallest fix. Use it as a checklist when a programme is not producing results.

## 102.1 Access failures

**F1. The consent wall.** Symptom: no indexation, empty renders. Cause: content is hidden until a consent interaction. Fix: serve content first, interaction second.

**F2. The script-only menu.** Symptom: a section never indexed. Cause: navigation exists only as an event handler. Fix: real anchors in the HTML.

**F3. The robots accident.** Symptom: whole sections disappear after a release. Cause: a staging robots file deployed to production. Fix: robots diff in the release pipeline.

**F4. The redirect chain.** Symptom: slow crawling, diluted signals. Cause: layered redirects after migrations. Fix: single-hop redirects, tested.

**F5. The soft 404.** Symptom: pages indexed but never rank. Cause: empty templates return 200. Fix: correct status codes and content checks.

## 102.2 Rendering failures

**F6. The empty shell.** Symptom: crawler sees a blank page. Cause: client-side rendering for primary content. Fix: server-render the primary content.

**F7. The blocked bundle.** Symptom: partially rendered pages. Cause: robots blocks the JavaScript bundle. Fix: allow the bundles the page needs.

**F8. The hydration race.** Symptom: intermittent diffs between raw and rendered. Cause: content appears after a slow request. Fix: server-render, then enhance.

## 102.3 Indexation failures

**F9. The facet flood.** Symptom: crawl dominated by filters. Cause: every combination is indexable. Fix: rule set, canonical, robots.

**F10. The variant split.** Symptom: product pages compete. Cause: each variant is canonical to itself with no demand. Fix: canonical rule per variant.

**F11. The paginated dead end.** Symptom: deep results never crawled. Cause: pagination is script-only. Fix: crawlable page links.

**F12. The orphan section.** Symptom: new URLs unindexed for months. Cause: no internal links, sitemap excluded. Fix: hub links and sitemap entry.

**F13. The tracking parameter.** Symptom: duplicates and split signals. Cause: campaign URLs are linked and indexed. Fix: canonical and never link them.

**F14. The stale canonical.** Symptom: consolidation to a weaker page. Cause: template rule outlived the content. Fix: recompute the canonical key.

## 102.4 Content failures

**F15. The buried answer.** Symptom: ranks but is never quoted. Cause: the answer sits in paragraph four. Fix: move it to the first two sentences.

**F16. The context-dependent passage.** Symptom: quoted incorrectly. Cause: pronouns and references in the opening. Fix: name the subject.

**F17. The two-question page.** Symptom: no snippet, confusing extraction. Cause: one page answers several questions. Fix: one question per section.

**F18. The unsourced number.** Symptom: page not cited, claims challenged. Cause: specifics without method or date. Fix: source, date, method.

**F19. The competing pages.** Symptom: two URLs alternate for one query. Cause: no non-goals in the brief. Fix: merge or differentiate deliberately.

**F20. The undated price.** Symptom: wrong price quoted. Cause: hand-maintained pricing. Fix: read from the source of truth.

## 102.5 Answer-surface failures

**F21. The generic panel.** Symptom: share moves with no content change. Cause: panel edited or too small. Fix: version the panel, increase size.

**F22. The flattering panel.** Symptom: every prompt succeeds. Cause: prompts chosen where you already appear. Fix: real demand as the sampling frame.

**F23. The averaged engine.** Symptom: a single score hides opposite movements. Cause: engines reported together. Fix: report per engine.

**F24. The citation to a tracking URL.** Symptom: presence undercounted. Cause: no canonical mapping. Fix: map citations to canonical pages.

## 102.6 Measurement failures

**F25. The dashboard without controls.** Symptom: every change looks successful. Cause: no control set. Fix: unchanged pages or prompts alongside.

**F26. The seasonal panic.** Symptom: a decline every year at the same time. Cause: month-on-month comparison. Fix: year-on-year or matched periods.

**F27. The undefined metric.** Symptom: meetings dispute the number, not the work. Cause: no denominator or method. Fix: definitions in `docs/95`.

**F28. The one-run observation.** Symptom: conclusions from one prompt. Cause: non-determinism ignored. Fix: three runs, distribution recorded.

## 102.7 Governance failures

**F29. The unowned rule.** Symptom: the canonical rule drifts from the code. Cause: no accountable owner. Fix: decision table in `docs/93`.

**F30. The silent change.** Symptom: a decline nobody can explain six months later. Cause: no change log. Fix: dated entries with expected and measured effects.

## 102.8 How to use the catalogue

1. Match the symptom first, not the suspected cause. The symptom is the evidence you have.
2. Apply one fix, then re-measure with the same instrument.
3. Record the outcome in the change log, including failures.
4. If three failures share one mechanism, the problem is a missing rule, not three mistakes.
