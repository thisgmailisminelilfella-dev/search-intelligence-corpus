# Part VI — Diagnostics (2 of 3)

## Ranking, answer and citation failures

---

## 14.1 Rankings fell without a technical change

**Symptoms.** Positions decline gradually or sharply; impressions fall; no index loss.

**Possible causes.** Competitor improvement; algorithm update; intent shift in the SERP; content staleness; lost links; site-level quality reassessment; SERP feature expansion absorbing clicks.

**Evidence.** Ranking history by page group; SERP screenshots over time; competitor content diffs; update timeline; link loss data; CTR by position.

**Procedure.**

1. Confirm no technical regression (see 13.5).
2. Segment declines by template, topic and query type.
3. Check whether the SERP composition changed (new AI overview, new feature, new entrant).
4. Compare the ranking page with the current top three on depth, evidence, freshness and experience.
5. Check for lost high-value links.
6. Correlate dates with confirmed updates.

**Interpretation.** If declines cluster by topic, suspect quality or competition. If they cluster by template, suspect technical or experience issues. If they coincide with a documented update, treat as reassessment and improve substantively.

**Remedies.** Improve usefulness and evidence; refresh stale facts; strengthen internal linking; earn authority; fix experience issues. Do not mass-rewrite without a hypothesis.

**Verification.** Track the affected cohort against a control cohort over 4–12 weeks.

---

## 14.2 Page ranks but is never the featured snippet

**Symptoms.** Consistent top-five ranking; snippet held by a competitor.

**Possible causes.** Answer not explicit; wrong format; passage not self-contained; snippet disabled; competitor has clearer structure.

**Evidence.** Snippet format and source; your page's passage structure; `data-nosnippet` presence.

**Remedies.** Add an answer-first paragraph or list matching the format; keep depth below; remove `data-nosnippet`; use a question-shaped heading.

**Verification.** Re-check after re-crawl; snippets can take days to switch and may alternate.

---

## 14.3 Not cited in AI answers

**Symptoms.** Competitors appear in AI Overviews or assistant answers; your pages do not.

**Possible causes.**

1. Not in the platform's index.
2. Not ranking for the query or its fan-out set.
3. Content not retrievable as text.
4. Passages not self-contained.
5. Source quality insufficient.
6. Crawler blocked.
7. Query class where AI features do not appear.

**Evidence.** Index check per platform; ranking check for head and sub-queries; rendered text; crawler logs; prompt panel results.

**Procedure.**

1. Verify index presence on the specific platform (Google, Bing, OpenAI, Perplexity as relevant).
2. Check crawling and WAF rules.
3. Reproduce the query and record cited sources.
4. Compare your page to cited pages on structure, specificity and evidence.
5. Check whether your page answers the sub-questions the answer covers.

**Remedies.** Fix access; improve rankings; restructure passages; add evidence; expand sub-topic coverage; strengthen entity clarity.

**Verification.** Fixed prompt panel over 4+ cycles; citation share trend.

---

## 14.4 AI answers contain wrong facts about us

**Symptoms.** Assistants state incorrect pricing, features, policies or history.

**Possible causes.** Outdated page content; conflicting facts across pages; third-party sources with wrong data; ambiguous entity naming; cached answers.

**Evidence.** The answer text; the cited sources; your canonical fact register; search results for the same facts.

**Procedure.**

1. Identify every source the answer could be grounding on.
2. Correct your own pages first, with visible dates.
3. Update third-party profiles and directories where possible.
4. Disambiguate entity naming if confusion is plausible.
5. Re-test over weeks; caches and model updates lag.

**Remedies.** Canonical fact register; correction policy; consistent structured data; outreach to correct third-party errors.

**Verification.** Repeated prompt tests; monitor whether the wrong claim recurs.

---

## 14.5 AEO/GEO effort produces no measurable change

**Symptoms.** Work completed; no movement in citations, snippets or traffic.

**Possible causes.** Wrong platform index; wrong query set; insufficient sample size; changes too recent; measurement instrument insensitive; the pages were never eligible.

**Evidence.** Eligibility audit; prompt panel size; measurement dates; control group.

**Remedies.** Fix eligibility first; expand the prompt set; extend the observation window; add a control; change the outcome metric to one the intervention could plausibly move.

**Verification.** A pre-registered test with a control, or an explicit decision to stop.

---

## 14.6 Decision tree: "our content is invisible in AI"

```
Is the page indexed by the platform's search engine?
├─ No → Fix crawl/index (13.1, 13.2)
└─ Yes → Is the page's text available without JavaScript?
   ├─ No → Server-render (13.3)
   └─ Yes → Does the page rank for the query or a fan-out sub-query?
      ├─ No → Improve relevance and coverage (SEO)
      └─ Yes → Is the answering passage self-contained and explicit?
         ├─ No → Rewrite answer-first (AEO/GEO)
         └─ Yes → Is the source credible and corroborated?
            ├─ No → Build evidence and authority
            └─ Yes → Query class may not surface AI answers; test other prompts
```
