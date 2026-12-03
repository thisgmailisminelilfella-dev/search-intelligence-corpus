# 113. Appendix R: the twenty rules

**Scope.** One sentence per rule, with a pointer to the chapter that explains it. If a reader remembers nothing else, these are the twenty that change decisions.

## 113.1 Diagnosis

1. **Name the failing stage before you recommend work.** Access, indexing, ranking, surface or answer. `docs/112`
2. **Fetch a template before reading a dashboard.** A fetch shows what a crawler sees; a dashboard shows what a person did. `docs/22`
3. **Change one thing at a time, and date it.** Two changes in one window cannot be attributed. `docs/68`
4. **Record what would change your mind.** A diagnosis without a next check cannot be falsified. `docs/112`

## 113.2 Access and content

5. **Content that is not in the server response is not content.** Server-render the primary content, then enhance. `docs/03`
6. **Fix discovery before publishing.** New pages that cannot be found are wasted work. `docs/72`
7. **One question per page or section, and the answer in the first two sentences.** `docs/52`
8. **A specific claim needs a source, a method and a date.** Otherwise it is an opinion. `docs/71`

## 113.3 Answers and citations

9. **Run every prompt three times before believing a number.** Generative answers are not deterministic. `docs/59`
10. **Report per engine, never as one averaged score.** Engines retrieve differently. `docs/59`
11. **Presence is not accuracy.** Being cited wrongly is worse than being absent. `docs/75`
12. **A citation to a tracking URL is not a missing citation.** Map canonical pages before counting. `docs/75`

## 113.4 Measurement

13. **State the denominator, the method and the comparison with every metric.** `docs/95`
14. **Compare against a control, even a weak one.** Without it, platform effects look like your work. `docs/76`
15. **A change inside the noise band is not a result.** With 100 prompts at 20 percent, that band is about 8 points. `docs/95`
16. **Traffic cannot see zero-click visibility.** Measure presence, demand and outcome separately. `docs/55`

## 113.5 Operations and governance

17. **One accountable person per decision, with a review date.** A shared owner is no owner. `docs/93`
18. **Encode rules in templates, not in documents.** A written rule drifts from the code within a quarter. `docs/91`
19. **Keep the change log with measured results, including failures.** It is the only institutional memory. `docs/68`
20. **Never promise a ranking, a citation or a recovery date.** No mechanism supports any of them. `docs/106`

## 113.6 The rules as a checklist

| Rule | Test you can run today |
|---|---|
| 1 | Write the stage in one sentence before the plan |
| 2 | Fetch one template with a plain client |
| 3 | List the changes in the next release |
| 4 | Write the next check and the alternative |
| 5 | View source and search for the main heading text |
| 6 | Crawl for orphans and check hub links |
| 7 | Read the first two sentences aloud |
| 8 | Count the claims and the ones with a source |
| 9 | Repeat one prompt three times |
| 10 | Split the panel by engine |
| 11 | Check three facts in one answer |
| 12 | Look for a parameter in a cited URL |
| 13 | Check each metric's file for a method line |
| 14 | Find the control set in the last test |
| 15 | Compute the band for the last panel |
| 16 | Look for a presence share in the report |
| 17 | Open a decision record and find the review date |
| 18 | Check whether the rule exists in code |
| 19 | Read the last five entries for results |
| 20 | Search the last plan for a guarantee |

## 113.7 What the rules do not cover

They do not cover sector-specific compliance, international legal requirements, vendor contracts or team hiring. Those are in the relevant chapters, and they need people with the authority to decide them.

The rules are not a method for producing visibility. They are a method for not wasting a quarter on the wrong stage.
