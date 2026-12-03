# 105. Appendix L: the two-day workshop

**Scope.** A workshop that produces artefacts, not slides. Two days, four sessions, a team of three to eight people, and a rule that nothing is presented that someone else cannot reproduce.

## 105.1 Preconditions

- Access to a crawl, the server logs and the analytics for the last twelve months.
- A frozen query set of 100 queries and a frozen prompt set of 50 prompts.
- One person who can fetch pages at the HTTP level, and one who can interpret the analytics.
- Agreement that the output is four artefacts, not a strategy deck.

## 105.2 Day one, session one: access

**Duration.** Ninety minutes.

**Exercise.** Complete the access checklist from `docs/94` on the live site, in pairs, with one person reading and one person fetching.

**Output.** An access statement listing each host, each bot allowed or blocked, and each template's intended index state, with three defects named.

**Facilitation rule.** No discussion of content. If the primary content is not in the server response, the whole workshop changes.

## 105.3 Day one, session two: diagnosis

**Duration.** Two hours.

**Exercise.** Three teams each take one case from `docs/62`, write the diagnosis and the next check before reading the answer, then compare.

**Output.** Three diagnoses with the failing stage, the evidence and the check that would change the diagnosis.

**Debrief question.** Which stage did the team assume without evidence? The pattern across three diagnoses is the workshop's finding.

## 105.4 Day two, session three: measurement

**Duration.** Two hours.

**Exercise.** Run twenty prompts from the frozen set three times, capture citations and record the three states. Then compute the noise band for the observed share.

**Output.** A panel record with version, date, region and runs, plus one page of results per engine and a diagnosis per failing prompt.

**Facilitation rule.** One person must reproduce another person's capture and reach the same count. If they cannot, the capture record is incomplete.

## 105.5 Day two, session four: the quarter

**Duration.** Ninety minutes.

**Exercise.** Write a 90-day plan with three changes, three owners, three gates and one control set.

**Output.** A one-page plan with dates, owners and stop conditions, plus one decision record for the first change.

**Facilitation rule.** Each change must name the template or page set it affects. A change that affects everything is not a change.

## 105.6 What each person should be able to do afterwards

| Role | Capability |
|---|---|
| Engineer | Fetch a template and identify a rendering difference |
| Content | Write a passage that answers a question in two sentences |
| Analyst | State the noise band of a panel result |
| Lead | Name the failing stage and the next check |
| Executive | Ask for a control set and an attribution method |

## 105.7 The follow-up

Two weeks after the workshop, review the four artefacts. Anything not used is removed, and anything used is scheduled into the calendar from `docs/89`.

A workshop with no follow-up produces enthusiasm and no change. The follow-up is the point.

## 105.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Workshop produced a deck | No artefact requirement | Change the exercises |
| Nobody can reproduce the crawl | No shared access | Preconditions |
| Panel results disputed | No capture record | Session three rule |
| Plan has ten changes | No facilitation rule | Session four rule |
| Nothing changed afterwards | No follow-up | Two-week review |
