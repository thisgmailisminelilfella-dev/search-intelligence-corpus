# 109. What changes and what does not

**Scope.** The closing chapter. Platforms change, interfaces change, and the names of features change. This chapter separates what is likely to persist from what is likely to be replaced, and states what that means for the work.

## 109.1 The durable layer

The mechanisms in `docs/01` are durable because they follow from the problem, not from a product.

| Mechanism | Why it persists |
|---|---|
| Fetching a URL | A machine must retrieve bytes to read a page |
| Rendering | Content that requires script must still be produced |
| Storing and selecting | An index is the only way to answer at scale |
| Retrieving passages | Synthesis needs sources to synthesise |
| Extracting self-contained blocks | A block without context survives movement |
| Sampling error | Any measurement from a sample has an interval |
| Control groups | Attribution requires a comparison |

These seven are the part of the corpus that will still be true when today's interfaces are gone.

## 109.2 The replaceable layer

The names, tokens and rules change. Treat all of these as configuration, not as principle.

| Replaceable | Still needed |
|---|---|
| Crawler tokens and user agents | Verification of identity |
| Feature names and interfaces | The surface they serve |
| Structured data vocabularies | A generation pipeline from data |
| Panel tooling | A frozen, versioned panel |
| Rich-result formats | The content underneath |
| Scoring methods | Definitions and intervals |

A programme built on the replaceable layer needs rewriting every year. A programme built on the durable layer changes its configuration and keeps its instruments.

## 109.3 What the corpus cannot do

- It cannot tell you which passages an engine will select.
- It cannot promise a ranking, a citation or a rich result.
- It cannot give you a recovery date after an incident.
- It cannot turn a thin page into a useful one without new information.
- It cannot replace a subject expert in a regulated sector.
- It cannot measure incrementality without a control.

Stating these limits is not modesty; it is what makes the rest usable. A method that claims everything cannot be tested, and an untestable method is a belief.

## 109.4 The three questions that remain

Every task in this field reduces to three questions:

1. **Can it be found?** Access, rendering, indexing, discovery.
2. **Does it answer?** Passage structure, evidence, format, accuracy.
3. **Can we tell?** Panels, controls, intervals, decisions.

A recommendation that does not name which question it answers is a preference. A diagnosis that names the question and the failing stage is professional work.

## 109.5 What to keep doing when the tools change

1. Capture a baseline before changing anything.
2. Change few things, and record each one with a date.
3. Prefer template-level fixes to page-level effort.
4. Measure with a control, and report the interval.
5. Record negative results.
6. Review claims on a schedule, not when challenged.

None of these depend on a platform, a vendor or an interface.

## 109.6 What to stop doing

- Chasing every surface update with a content rewrite.
- Reporting sessions as visibility.
- Measuring once and calling it evidence.
- Buying tools before the baseline exists.
- Treating a vendor score as a measurement.
- Promising outcomes that no mechanism can deliver.

## 109.7 A worked closing example

Illustrative, invented: a team spent a year rewriting content and saw no change. A single afternoon's access audit found that the primary content of two templates was rendered only in the browser, and that one section had no internal links. Fixing those two issues moved more qualified sessions than the previous twelve months of publishing.

The example is constructed. The pattern is common: the failing stage was earlier in the chain than the work assumed.

## 109.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Programme rewritten every year | Built on the replaceable layer | Find the durable mechanism |
| Recommendations are preferences | No question named | Ask which of the three questions |
| Method cannot be tested | No control and no interval | Add both |
| Content work has no effect | Failing stage is earlier | Access and index checks |
| Team cannot explain a change | No change log | Dated entries with results |
