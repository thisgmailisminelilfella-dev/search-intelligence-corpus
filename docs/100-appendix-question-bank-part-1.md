# 100. Appendix G: question bank, part 1

**Scope.** Questions on mechanisms, access, indexation and architecture, with short answers and chapter references. Use them for self-assessment; each answer is deliberately short, so the chapter carries the reasoning.

## 100.1 Mechanisms

1. What is the difference between crawling and indexing? Crawling fetches; indexing stores and enables selection. `01`
2. What does rendering change? What a crawler sees when the page depends on script. `03`
3. Why is a ranking win not an answer win? Different selection and synthesis mechanisms. `21`
4. What is grounding? Retrieval of sources at answer time. `13`
5. What is a passage? A self-contained block that an engine can extract. `52`
6. What is query fan-out? Multiple generated queries for one prompt. `13`
7. Why can two runs of one prompt differ? Non-determinism in retrieval and generation. `59`
8. What is the difference between an impression and a citation? An impression is a result shown; a citation is a source named in an answer. `56`

## 100.2 Access and crawling

9. What does a robots.txt disallow do? Prevents crawling of matching URLs. `02`
10. Does a robots.txt disallow remove a page from the index? Not necessarily; it prevents fetching. `02`
11. What is required for hreflang to be honoured? Reciprocal annotations across all versions. `44`
12. Why is a redirect chain a problem? Each hop costs a request and dilutes signals. `05`
13. What does a soft 404 indicate? Content that looks missing while returning 200. `22`
14. Why does a blocked CSS file matter? The page may render incorrectly or be treated as incomplete. `03`
15. What is crawl budget? A rate limit, not a quota you can spend on demand. `74`
16. What does a sitemap do and not do? Assists discovery; does not create context or guarantee crawling. `02`
17. Why is `lastmod` often ignored? It is unreliable when it changes for every URL daily. `91`

## 100.3 Indexation and duplicates

18. What makes a page indexable? It is permitted, reachable and has content worth indexing. `03`
19. What does a canonical do? Declares the representative URL among duplicates. `03`
20. Is a canonical a directive? It is a hint; conflicting signals can be ignored. `03`
21. Why do facets cause bloat? Each combination creates a URL. `46`
22. What is the bloat ratio? Indexed URLs divided by URLs with demand. `95`
23. When should a variant be self-canonical? When it has its own demand. `46`
24. Why do paginated pages need crawlable links? To reach deeper results. `04`
25. What is an orphan? An indexable URL with no internal inlinks. `04`

## 100.4 Architecture and links

26. What depth is acceptable for commercial pages? Three clicks from the home page. `04`
27. Why is anchor text a context signal? It describes the target. `72`
28. Should internal links use nofollow? Only with a recorded reason. `72`
29. What is the problem with script-only navigation? Links may not be discoverable. `72`
30. Why compute links as a graph at scale? Editorial linking does not scale to millions of URLs. `91`
31. What is reachability and why does it matter most at scale? Every indexable URL needs a stable path. `91`
32. Why are hub pages valuable? They reach every child without search or filters. `04`

## 100.5 On-page and performance

33. Why put the answer in the first two sentences? Extraction takes the opening passage. `52`
34. What is the LCP threshold? 2.5 seconds or less at the 75th percentile. `50`
35. What is the INP threshold? 200 milliseconds or less at p75. `50`
36. What is the CLS threshold? 0.1 or less at p75. `50`
37. Why does field data differ from lab data? Lab is synthetic; field is real devices and networks. `50`
38. Why does a stale price in markup matter? A wrong quote is a trust and policy failure. `73`
39. What does structured data not do? It does not improve ranking by itself. `73`
40. Why validate markup at build time? To prevent thousands of pages carrying one error. `73`

## 100.6 Structured data and entities

41. What is the required discipline for markup? It must describe visible content. `73`
42. Why use a graph with identifiers? Stable identifiers reconcile entities across pages. `73`
43. What makes an author entity useful? A stable page, consistent name and credentials. `58`
44. What does sameAs assert? Identity with another authoritative profile. `58`
45. Why does a single fact mismatch matter? A competing entity can absorb your facts. `58`
46. What should a fact sheet contain? Identity, people, products, places, claims and exclusions. `77`
47. Why record role dates? To prevent stale claims about who holds a role. `77`
48. Why is `FAQPage` markup limited? It is restricted to question-first pages. `53`

## 100.7 Answering

49. What is the unit of measurement in answers? The prompt-run, not the session. `76`
50. What are the three citation states? Not retrieved, retrieved not cited, cited inaccurately. `59`
51. Why is a single observation worthless? Non-determinism; repeat three times. `59`
52. What is a source of wrong answers about a company? Stale profile data. `58`

## 100.8 How to use the bank

1. Answer in writing before checking the reference.
2. For every wrong answer, read the referenced chapter and re-derive the mechanism.
3. Convert three wrong answers into a single artefact from `docs/99`.
4. Do not memorise thresholds without the sample condition; a threshold without p75 and a segment is a number, not a measurement.
