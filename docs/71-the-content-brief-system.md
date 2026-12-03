# 71. The content brief system

**Scope.** A brief is the transfer of intent from a person who knows the demand to a person who writes the page. This chapter specifies the fields, the gates and the failure modes, so that two writers given the same brief produce pages that answer the same question.

## 71.1 Why briefs exist

Briefs exist because intent is lost between research and writing. Without a written brief, the researcher knows the question, the writer guesses it, and the editor cannot tell whether the guess was right.

Three outcomes justify the overhead:

1. **Consistency.** Every page in a cluster answers a distinct question, with no overlap and no gaps.
2. **Transfer.** A writer who has never spoken to a customer can still write the right answer.
3. **Review.** An editor can reject a draft against written criteria rather than taste.

A brief that does not do one of these three is bureaucracy. Keep the form short enough that it is actually filled in.

## 71.2 The fields

| Field | Content | Required |
|---|---|---|
| Target question | The question in the user's own words | Yes |
| Intent class | Definitional, comparative, procedural, problem, commercial | Yes |
| Answer | One or two sentences that answer the question | Yes |
| Evidence | What supports the answer, with source | Yes |
| Audience | Who asks this and what they know already | Yes |
| Structure | Headings and order | Yes |
| Internal links | Three to five specific targets | Yes |
| Acceptance | What makes the draft acceptable | Yes |
| Owner and reviewer | Names, not roles | Yes |
| Non-goals | What this page does not cover | Recommended |

The non-goals field prevents the most common failure: three writers each covering the whole topic, producing three interchangeable pages that compete with each other.

## 71.3 The target question

Rules for the question field:

- Use the phrasing from real data: site search, support tickets, sales notes. Not a keyword tool's stem.
- One question per brief. If the brief has two questions, it is two briefs.
- Do not use marketing language. Software that grows revenue is a slogan; how much does accounting software cost for a freelancer is a question.
- Include the qualifier users actually add: region, year, audience, platform, version.

A test: would a person type this into a search box or say it to an assistant? If not, rewrite.

## 71.4 Evidence requirements

Every brief must name what supports the answer, and where it comes from. Acceptable evidence:

1. A measurement the team performed, with method and date.
2. A primary source: vendor documentation, standard, regulation, paper.
3. A named expert or practitioner, with their qualification.
4. A calculation from stated inputs.

Unacceptable evidence: a competitor's claim, an undated screenshot, a summary of a summary, and a number with no method. These produce pages that cannot survive scrutiny and cannot be cited confidently.

[STRONG: unsourced specifics are the most common reason a page is not quoted by careful answer systems]

If no evidence exists, the brief should say so and the page should be framed as opinion or hypothesis. A page that admits uncertainty is stronger than one that asserts without support.

## 71.5 Structure template by intent

| Intent | Opening | Middle | Ending |
|---|---|---|---|
| Definitional | One-sentence definition | Mechanism, conditions | Related concepts, sources |
| Comparative | Verdict with condition | Criteria table, then per-option detail | When the verdict changes |
| Procedural | What you will end with | Numbered steps with prerequisites | Verification and common failures |
| Problem | The symptom and likely cause | Diagnostic tree | Fix and how to confirm it worked |
| Commercial | What it costs and what you get | Options with criteria | Next step |

## 71.6 New-page brief versus refresh brief

A refresh brief differs in three ways and should use a different form:

| Field | New page | Refresh |
|---|---|---|
| Target question | Demand may not exist yet | Must already be shown in query data |
| Evidence | Collect before writing | Audit what the existing page claims |
| Structure | Choose from intent | Preserve headings that already earn snippets |
| Success test | Indexed and eligible within a quarter | Presence or ranking improves versus a control set |

Do not refresh a page without recording what it ranked for before the change. Without that record, a decline after the refresh cannot be diagnosed.

## 71.7 Review gates

| Gate | Reviewer | Passes when |
|---|---|---|
| Intent | Researcher | Question matches real phrasing and is distinct from siblings |
| Evidence | Editor or subject expert | Every specific claim is sourced or labelled |
| Structure | Editor | Answer in the first two sentences; headings are questions |
| Technical | Engineering | Renders in the server response; canonical correct |
| Publishing | Owner | Internal links live; metadata correct; dated |

Gates that are skipped in a hurry are the ones that catch the expensive errors. The evidence gate is skipped most often and costs the most.

## 71.8 How the discipline differs across SEO, AEO and GEO

- **SEO brief.** Query cluster, title pattern, internal links, snippet target. Emphasis on the query and the page's place in the architecture.
- **AEO brief.** The question, the one-paragraph answer, and the heading structure that makes extraction possible. Emphasis on the passage.
- **GEO brief.** The claim, the evidence, the entity facts and the citation-worthy data. Emphasis on being the source that a synthesis must use.

Most briefs need all three, in that order: architecture, passage, evidence. A brief that starts with evidence and forgets architecture produces a quotable page nobody finds.

## 71.9 A worked brief

Illustrative example with invented specifics:

- Target question: how much does accounting software cost for a freelancer in the UK
- Intent class: commercial comparative
- Answer: most freelancers pay between the entry tier and the mid tier, and the difference is usually bank feeds and multi-currency support
- Evidence: current published price lists, captured on a stated date, per vendor
- Audience: a freelancer choosing their first paid tool, aware of invoicing but not of reporting
- Structure: cost table first, then what changes the price, then when to upgrade
- Internal links: the pricing explainer, the freelancer setup guide, the comparison page
- Acceptance: a reader can name their likely price band after reading the first screen
- Non-goals: tax treatment, which is a separate brief with a different expert reviewer

## 71.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Three pages compete for one query | No non-goals field | Cluster map and brief list |
| Draft needs a rewrite every time | Brief had no answer sentence | Answer field |
| Specifics removed in review | No evidence named in the brief | Evidence field and source date |
| Page ranks but is not quoted | Structure not extraction-friendly | Headings and opening passage |
| Refresh caused a decline | No before-record | Refresh brief baseline field |
