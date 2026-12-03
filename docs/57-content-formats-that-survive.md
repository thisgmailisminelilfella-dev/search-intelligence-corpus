# 57. Content formats that survive retrieval

**Scope.** Not every content format is equally useful to a generative engine. This chapter ranks formats by their retrieval value and explains how to choose one.

## 57.1 Format ranking

| Format | Retrieval value | Why |
|---|---|---|
| Original data and benchmarks | Highest | Nothing else reproduces it |
| Structured comparison tables | High | Extracted cleanly and compared |
| Step-by-step procedures | High | Directly answers procedural questions |
| Definitions with mechanism | High | Short, self-contained, citable |
| Case studies with numbers | Medium to high | Evidence, but needs extraction |
| Opinion and analysis | Medium | Depends entirely on the author credibility |
| News and updates | Medium, fast decay | Time-sensitive |
| Generic explainer articles | Low | Saturated and interchangeable |
| Listicles without criteria | Low | No defensible ranking basis |

## 57.2 Data assets

Why they work: an engine cannot synthesise a number it does not have. Publishing original measurement creates a source that must be cited to be used.

Requirements for a data asset that earns citation:

1. A stated method (sample, period, definition).
2. A reproducible result (code, raw data or a table).
3. A clear licence and attribution requirement.
4. A stable URL with a version and a date.
5. A summary table near the top so extraction is trivial.

## 57.3 Comparison tables

- Use columns for the criteria and rows for the options.
- Name the criteria explicitly; unexplained scores are not extractable.
- State the winner and the condition under which the winner changes.
- Keep the table short enough to be read out of context.

## 57.4 Procedural pages

- Number the steps.
- Put prerequisites first.
- Name each tool and version.
- State the expected result for each step.
- Include a verification step at the end.

Procedures are the format most often quoted verbatim from AI answers, because they are unambiguous. [HYPOTHESIS: inferred from extraction behaviour, not documented]

## 57.5 Images and video

- Vision models can read text in images; assistants can quote captions and transcripts. [STRONG]
- Always provide a transcript for video and alt text for images.
- Do not put critical information only in an image.
- Structured data for VideoObject with timestamps enables key moments in classical search.

## 57.6 Format and intent

| Intent | Best format |
|---|---|
| Learn a definition | Definition plus mechanism |
| Choose a vendor | Comparison table with criteria |
| Solve a problem | Procedure with diagnostics |
| Validate a claim | Data with method |
| Understand a trend | Data series with interpretation |

## 57.7 Diagnostic table

| Symptom | Likely cause | Fix |
|---|---|---|
| Cited but the number is wrong | Undated or unsourced data | Republish with method and date |
| Comparison loses to a competitor | No stated criteria | Rebuild as a criteria table |
| Procedure quoted incompletely | Unnumbered steps | Number and order them |
| Article performs worse than a video | No transcript | Add transcript and summary |
