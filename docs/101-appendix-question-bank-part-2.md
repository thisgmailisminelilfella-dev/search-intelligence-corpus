# 101. Appendix H: question bank, part 2

**Scope.** Questions on answer systems, measurement, strategy, operations and governance, with short answers and chapter references. Read part 1 first; several answers here assume the mechanisms in `docs/100`.

## 101.1 Answer systems

1. What makes a passage extractable? A named subject, a direct answer and no reliance on context. `52`
2. Why is a pronoun in the opening passage a problem? Extraction removes the referent. `52`
3. What is answer-first structure? Answer, qualifier, mechanism, evidence. `52`
4. Why does a format mismatch lose even when the page ranks? The answer does not match the expected shape. `52`
5. What wins a featured snippet? A ranked page with a short self-contained passage. `53`
6. Why is PAA unstable? It is generated from query expansion, which changes. `53`
7. When is FAQ markup worth adding? Only on question-first pages. `53`
8. What is the main voice constraint? One answer, spoken, with no second chance. `54`
9. Why does local consistency matter more for voice? The assistant answers with one source. `54`
10. What is the correct response to an assistant quoting a wrong fact? Correct the source and the fact sheet, not the assistant. `77`

## 101.2 Citation and generative visibility

11. What are the stages of citation? Retrieval, extraction, selection, attribution. `56`
12. Why does a page rank first but never get cited? It may not be retrieved into the answer context, or not be extractable. `56`
13. What is the difference between training and grounding crawlers? Separate policies and tokens per engine. `60`
14. Does llms.txt improve visibility? Google has stated Search does not use it; other engines have not committed. `60`
15. What is the four-bot model? Training, search index, answer retrieval, user-initiated fetch. `60`
16. Why is a vendor AI visibility score suspect? Proprietary models with unpublished methods. `98`
17. How many runs per prompt? Three, at minimum, and record the distribution. `59`
18. What is denominator drift? A panel change that invalidates every historical share. `70`
19. Why is average position meaningless in synthesis? There is no ordered result list to average. `59`
20. What should a per-engine report contain? Share, accuracy, competitor share, examples, diagnosis, actions. `59`

## 101.3 Measurement

21. Why can traffic fall while visibility rises? Zero-click substitution. `55`
22. What are the three measurement layers? Presence, demand, outcome. `55`
23. What is the strongest practical incrementality design? Matched holdout markets. `55`
24. What is the noise band for 100 prompts at 20 percent? About 8 points. `95`
25. How many prompts detect a 10-point move at 20 percent? About 62 per group. `95`
26. Why report a range instead of a point? Sampling error and clustering. `63`
27. What breaks a time series? A definition change, a panel change, or a platform change. `63`
28. Why is last-click attribution misleading? It overcredits the final query and hides discovery. `66`
29. What is share of voice? The share of a fixed query or prompt set where you appear. `66`
30. Can you compare your share to a competitor's from a different set? No. `66`
31. What should every attribution number state? The method. `66`
32. Why is a single month's movement rarely meaningful? Seasonality and noise. `89`

## 101.4 Strategy and diagnosis

33. What is the first diagnostic question? Can crawlers fetch and render the page? `22`
34. What is the order of diagnosis? Access, indexing, ranking, surface, answer. `24`
35. Why diagnose before recommending? A change on the wrong stage wastes a quarter. `23`
36. How do you distinguish a surface shift from a ranking loss? Impressions versus clicks. `87`
37. What is the first gate in a 90-day programme? Fix rendering if the primary content is client-side only. `68`
38. What should a brief contain? Question, answer, evidence, structure, links, acceptance. `71`
39. Why do three writers produce three competing pages? No non-goals in the brief. `71`
40. What is the correct refresh test? A before record and a control set. `47`
41. Why is a large migration the riskiest work? Everything changes at once, so nothing is attributable. `49`
42. What must a migration have? Inventory, redirect map, launch sequence, watch period. `49`

## 101.5 Operations and governance

43. Who should be accountable for a template rule? One named person. `93`
44. Why do RACI charts stall work? Consultation without a deadline. `93`
45. Who may revert a release in an emergency? Two named people and a backup. `93`
46. What belongs in a decision record? Context, options, decision, expected effect, review date. `93`
47. Why keep negative results? They stop repetition and expose folklore. `76`
48. What is the most valuable artefact of the first quarter? The change log with measured results. `68`
49. What should a monthly report contain? Headline, three metrics, diagnosis, decision, uncertainty. `88`
50. What should a vendor trial compare against? Your own manual sample. `98`

## 101.6 Common wrong answers

| Statement | Why it is wrong | Correct position |
|---|---|---|
| Structured data improves ranking | Not a ranking factor | It enables eligibility and description |
| hreflang boosts ranking | A targeting signal | It serves the right version |
| Disavowing links recovers a decline | Blunt and rarely the cause | Diagnose the stage first |
| A rewrite will recover lost crawl | Crawl is an access issue | Fix access, not prose |
| AI answers will replace search | Both persist with different demand | Measure separately |
| More content fixes indexation | Publishing does not create discovery | Fix links and templates |

## 101.7 How to use part 2

1. Answer without looking, then check the chapter reference.
2. For each wrong answer, write the mechanism in two sentences.
3. Group wrong answers by discipline. Three wrong in one discipline is the module to study next.
4. Do not treat the short answers as complete explanations; they are pointers.
