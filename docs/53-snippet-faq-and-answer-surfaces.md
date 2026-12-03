# 53. Snippet, FAQ and answer surfaces

**Scope.** The visible answer surfaces of classical search, and how to be eligible for them without violating policy or wasting effort.

## 53.1 The surfaces

| Surface | Owner | Basis |
|---|---|---|
| Featured snippet | Search engine | Selected passage from a ranked page |
| People Also Ask | Search engine | Question expansion and passage selection |
| Key moments | Search engine | Timestamped structured data and captions |
| FAQ rich results | Search engine | FAQPage markup on visible content |
| Direct answer panels | Search engine | Entity data and knowledge graph |

None of these is guaranteed. Eligibility is documented; selection is not. [CONFIRMED: Google documentation describes featured snippets and their sources without publishing selection criteria]

These surfaces belong to classical search. Generative answers are a different mechanism with different controls, covered in `docs/56` and `docs/59`.

## 53.2 Featured snippets

Documented and observed characteristics of pages that win snippets:

- The page already ranks on the first page for the query.
- The passage answers the question in a short, self-contained block.
- Lists and tables win for list and comparison queries.
- Definition queries favour a short definition followed by the mechanism.

Observed, not documented: formatting matters, but no format is reliably chosen. [EXPERIMENTAL]

What to do: put the direct answer in a short paragraph immediately after a question-shaped heading. Do not build a separate snippet-optimised page; improve the page that already ranks.

What not to do: write a second page targeting the same question in a different format. Competing pages on one query split signals and rarely both win.

## 53.3 People Also Ask

PAA is generated from real query expansion. Practical approach:

1. Collect the PAA questions for your head terms monthly.
2. Cluster them into topics, not one page per question.
3. Answer the cluster on the page that owns the topic, with a heading per question.
4. Check whether answering the cluster changes PAA inclusion; track it, do not assume it. [EXPERIMENTAL]

PAA is unstable. A question can appear, disappear and reappear within weeks. Report it as a frequency observation, not a fixed target.

Record the observation date with every capture. A PAA set without a date cannot be compared to anything.

## 53.4 FAQ markup and its limits

- FAQPage rich results are restricted to pages whose primary purpose is questions and answers; most commercial pages are not eligible. [CONFIRMED: Google documentation on FAQ rich results]
- Markup must match visible content; hidden answers violate policy.
- FAQ markup does not improve ranking. Its value is eligibility for a surface, and that eligibility is limited.
- For many sites, visible question-and-answer sections are still worth writing for users and for passage extraction, even without rich-result eligibility.

Decide with a simple test: does the page exist to answer questions? If not, keep the questions visible and skip the markup.

## 53.5 Direct answer panels

Panels for entities (people, places, products, organisations) draw on entity data and trusted sources.

- Verify that the entity exists in the knowledge graph with correct facts.
- Keep the official page authoritative: same facts, same names, same identifiers.
- Use structured data for the entity, and sameAs links to authoritative profiles. [STRONG]
- Do not attempt to manipulate panels with markup you cannot substantiate.

## 53.6 Measuring answer surfaces

Use Search Console search-appearance data where available; otherwise sample manually and record the observation date.

Sampling protocol:

1. Freeze a list of 50 to 200 queries, drawn from real demand.
2. Fix region, language and device.
3. Capture on the same weekday each month, using a fresh session.
4. Record who owns the surface: you, a competitor, or nobody.
5. Store the screenshot and the query list with the capture date.

Metrics worth tracking: share of target queries with a snippet owned, share where a competitor owns it, share with no snippet, and change after each release.

## 53.7 When an answer surface is not the goal

Some queries should not be chased. If the surface answers the question completely and no action follows, winning it adds exposure and no business outcome. Decide deliberately:

- Chase surfaces on queries where the next step is a visit or a call.
- Let go of surfaces on queries that end in the answer.
- Measure the trade-off with the zero-click framework in `docs/55`.

## 53.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Lost snippet | Page structure changed | Answer position on the page |
| Snippet text is the wrong passage | Competing answers | One answer per question |
| FAQ markup not shown | Ineligible page type or invisible content | Policy and page purpose |
| Panel shows a wrong fact | Entity data mismatch | Official page and sameAs |
| Snippet ownership fluctuates weekly | Normal instability plus sampling noise | Monthly cadence, dated captures |
| Snippet won, no traffic or revenue change | Query ends at the answer | Zero-click value test |
