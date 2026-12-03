# 53. Snippet, FAQ and answer surfaces

**Scope.** The visible answer surfaces of classical search and how to be eligible for them without violating policy or wasting effort.

## 53.1 The surfaces

| Surface | Owner | Basis |
|---|---|---|
| Featured snippet | Search engine | Selected passage from a ranked page |
| People Also Ask | Search engine | Question expansion and passage selection |
| Key moments | Search engine | Timestamped structured data and captions |
| FAQ rich results | Search engine | FAQPage markup on visible content |
| Direct answer panels | Search engine | Entity data and knowledge graph |

None of these is guaranteed. Eligibility is documented; selection is not. [CONFIRMED: Google documentation describes featured snippets and their sources without publishing selection criteria]

## 53.2 Featured snippets

Documented and observed characteristics of pages that win snippets:

- The page already ranks on the first page for the query.
- The passage answers the question in a short, self-contained block.
- Lists and tables win for list and comparison queries.
- Definition queries favour a short definition followed by the mechanism.

Observed, not documented: formatting matters, but no format is reliably chosen. [EXPERIMENTAL]

What to do: put the direct answer in a short paragraph immediately after a question-shaped heading. Do not write a separate snippet-optimised page; improve the page that already ranks.

## 53.3 People Also Ask

PAA is generated from real query expansion. Practical approach:

1. Collect the PAA questions for your head terms monthly.
2. Cluster them into topics, not one page per question.
3. Answer the cluster on the page that owns the topic, with a heading per question.
4. Check whether answering the cluster changes PAA inclusion; track it, do not assume it. [EXPERIMENTAL]

PAA is unstable. A question can appear, disappear and reappear within weeks. Report it as a frequency observation, not a fixed target.

## 53.4 FAQ markup and its limits

- FAQPage rich results are restricted to pages whose primary purpose is questions and answers; most commercial pages are not eligible. [CONFIRMED: Google documentation on FAQ rich results]
- Markup must match visible content; hidden answers violate policy.
- FAQ markup does not improve ranking. Its value is eligibility for a surface, and that eligibility is limited.
- For many sites, visible Q and A sections are still worth writing for users and for passage extraction, even without rich-result eligibility.

## 53.5 Direct answer panels

Panels for entities (people, places, products, organisations) draw on entity data and trusted sources.

- Verify that the entity exists in the knowledge graph with correct facts.
- Keep the official page authoritative: same facts, same names, same identifiers.
- Use structured data for the entity, and sameAs links to authoritative profiles. [STRONG]
- Do not attempt to manipulate panels with markup you cannot substantiate.

## 53.6 Measuring answer surfaces

Use Search Console reports and search appearance data where available; otherwise sample manually and record the observation date.

Metrics worth tracking: share of target queries with a snippet owned, share where a competitor owns it, share with no snippet, and change after each release. Sample monthly, same queries, same region.

## 53.7 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Lost snippet | Page structure changed | Answer position on page |
| Snippet text is wrong passage | Competing answers | One answer per question |
| FAQ markup not showing | Ineligible page type or invisible content | Policy and page purpose |
| Panel shows wrong fact | Entity data mismatch | Official page and sameAs |
