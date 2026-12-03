# 75. AI visibility measurement pipeline

**Scope.** A panel run by hand produces anecdotes. A pipeline produces a series that survives a change of staff. This chapter specifies the stages, the stored fields, the judging method and the ways automation misleads.

## 75.1 The six stages

| Stage | Purpose | Failure if skipped |
|---|---|---|
| Prompt set | Fixed, versioned prompts | Shares not comparable over time |
| Runner | Executes prompts across engines | No reproducibility |
| Capture | Raw answer, citations, screenshots | Claims cannot be checked |
| Normalise | Parse citations and passages | Manual spreadsheet errors |
| Judge | Decide cited, represented, accurate | Numbers with no definition |
| Report | Per-engine diagnosis and actions | A scoreboard nobody uses |

Each stage has a defined output. A pipeline missing the capture stage produces numbers that cannot be audited, which is the same as no measurement.

## 75.2 The capture record

One record per prompt per run, containing:

- prompt identifier, verbatim prompt text, panel version;
- engine, model identifier if shown, region, language, date and time in UTC;
- signed-in state, device class, and any experimental setting disclosed by the interface;
- full answer text, verbatim, without editing;
- every cited URL with its position in the answer, and the anchor or phrase used to introduce it;
- screenshot reference, stored immutably;
- which of our URLs were cited, mapped through a canonical mapping, not a string match.

The mapping detail matters more than it appears: a citation to a tracking URL, a regional host, or an old path is the same page. Without a canonical map, the count understates your presence.

## 75.3 Judging: humans first, machines later

Start with a human judge and a written rubric. Three judgements per prompt:

1. **Presence.** Cited, represented without a citation, or absent.
2. **Accuracy.** Every fact in the answer about us is correct, some are wrong, or the answer is wrong throughout.
3. **Position.** How early and how prominently the citation appears, using a three-level scale rather than a decimal.

Then, if volume demands automation, use the model only for extraction and keep the human for accuracy. Automated presence classification is reliable enough for a large panel. [EXPERIMENTAL: reliability depends on the engine's citation formatting, which changes without notice]

## 75.4 Storage and reproducibility

Store raw captures, not only derived scores. Two rules:

- A number without a stored capture cannot be defended when challenged.
- A schema change invalidates history. Version the schema and never silently rewrite old records.

Use content-addressed files for screenshots and JSON for parsed text. Keep the derived tables rebuildable from raw captures; that is what makes a re-analysis possible.

## 75.5 Automation traps

| Trap | Why it misleads | Mitigation |
|---|---|---|
| Session or account reuse | Personalisation accumulates | Fresh session per run where the interface allows |
| Retry until cited | Selection bias toward favourable runs | Fixed number of runs, all recorded |
| Prompt paraphrase drift | Wording changes retrieval | Verbatim prompt list, versioned |
| Citation string match only | Misses regional and tracking URLs | Canonical mapping |
| Scraping against terms | Account or legal risk | Prefer documented interfaces and keep volumes low |
| Treating rank as a number | Synthesis has no position | Three-level prominence scale |

[STRONG: non-determinism and personalisation are documented properties of generative systems]

## 75.6 Frequency and cost

- Weekly for a change programme, monthly for a steady-state programme.
- Three runs per prompt per engine doubles the cost and halves the noise; that trade is usually worth it.
- One engine at a time beats all engines badly. A shallow panel everywhere produces no diagnosis.
- Record the cost per run and the number of prompts; a programme that cannot afford its own next cycle is not a programme.

## 75.7 When an engine changes

Detection: a sudden shift in citation formatting, answer length, or a new disclaimer in the interface. Response:

1. Record the date and the observed change.
2. Do not change the panel in the same week; separate instrument change from platform change.
3. Re-run the panel three times to see whether the change is stable.
4. Publish the change with the series, so a step in the chart is explained.

## 75.8 Connecting measurement to action

A pipeline that reports share and nothing else changes nothing. For each failing prompt, name the state and the owner:

| State | Owner | Typical action |
|---|---|---|
| Not retrieved | Engineering and search | Access, indexing, internal links |
| Retrieved, not cited | Content | Extractability, specificity, evidence |
| Cited inaccurately | Content and subject expert | Wording, dates, qualifiers |
| Cited, wrong page | Content strategy | Canonical choice and consolidation |

## 75.9 A sample monthly report

Illustrative structure, invented numbers: 120 prompts, three engines, three runs each, captured on the first Tuesday of the month. Share cited: engine A 34 percent, engine B 22 percent, engine C 11 percent. Share cited accurately: 29, 20, 9. Share where a named competitor was cited: 41, 33, 27.

Three prompts failed on all three engines and were traced to one page whose answer sits below a hero image. One action was assigned: move the answer above the hero.

The numbers are placeholders. The shape is the deliverable: per engine, three definitions, and one action per diagnosed state.

## 75.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Share jumps after a panel edit | Denominator drift | Panel version and changelog |
| One engine always cites you | Engine-specific index or partnership | Per-engine retrieval check |
| Citations point to old URLs | Canonical mapping missing | Redirect and canonical map |
| Human and automated judges disagree | Rubric ambiguity | Rewrite the rubric, re-label a sample |
| No stored captures | Capture stage skipped | Rebuild from the engine, not from memory |
