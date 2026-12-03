# 90. Maturity model and self-assessment

**Scope.** A maturity model is a heuristic for describing where a programme is, not a benchmark. This chapter defines five levels across six dimensions, gives an assessment that another person could reproduce, and states what the model cannot tell you.

## 90.1 What the model is and is not

It is a shared vocabulary for describing capability, and a way to choose the next improvement. It is not evidence that a higher level produces better results, and it is not a comparison against other companies whose context you do not know.

[HYPOTHESIS: the ordering of levels reflects dependency, since measurement without access is meaningless; the claim that higher levels earn more visibility is an assumption, not a measured finding]

## 90.2 The six dimensions

| Dimension | Question it answers |
|---|---|
| Access | Can engines crawl, render and index the site reliably? |
| Architecture | Are templates and URL rules deliberate and documented? |
| Content | Do pages answer the demand they target? |
| Answer systems | Are passages extractable and represented accurately? |
| Measurement | Are panels, instruments and controls in place? |
| Governance | Are ownership, review and decisions written down? |

## 90.3 The five levels

| Level | Name | Behaviour |
|---|---|---|
| 1 | Reactive | Work starts after a decline; no baseline; no instruments |
| 2 | Instrumented | Baseline exists; instruments run; diagnosis possible |
| 3 | Systematic | Template rules; briefs; dated change log; controls |
| 4 | Measured | Pre-registered tests; holdouts; attribution stated |
| 5 | Compounding | Decisions improve the system; knowledge retained; team develops |

Descriptions per dimension, in one line each:

- Access: 1 no checks, 2 crawl and fetch checks, 3 render parity in CI, 4 alerting on regressions, 5 access is a release gate.
- Architecture: 1 ad hoc URLs, 2 inventory, 3 template register, 4 rules enforced in code, 5 changes reviewed against demand.
- Content: 1 no briefs, 2 occasional briefs, 3 brief system with gates, 4 answer-first standard, 5 measurement per cluster.
- Answer systems: 1 none, 2 occasional manual checks, 3 panel with versioning, 4 diagnosis per state, 5 experiments with controls.
- Measurement: 1 sessions only, 2 layered metrics, 3 control sets, 4 holdouts, 5 decision rules recorded.
- Governance: 1 no owner, 2 named owner, 3 review gates, 4 decision records, 5 decisions reviewed on a cycle.

## 90.4 The assessment

1. Score each dimension from one to five, using the observable behaviour, not aspiration.
2. Require an artefact for each score above two. No artefact, no score.
3. Have a second person score independently, then compare. Differences above one level indicate an ambiguous definition.
4. Choose one dimension to improve and one level to move, not all six.

| Artefact | Proves |
|---|---|
| Instrument specification | Instrumented measurement |
| Template register | Systematic architecture |
| Brief with gates | Systematic content |
| Panel file with versions | Systematic answer measurement |
| Pre-registration document | Measured experimentation |
| Decision record | Governance |

## 90.5 What to do at each level

| At level | Next move |
|---|---|
| 1 Reactive | Capture a baseline; do not change anything else |
| 2 Instrumented | Write one template rule and test it |
| 3 Systematic | Add a control set to one test |
| 4 Measured | Retain knowledge: decision records and reviews |
| 5 Compounding | Develop people; defend the budget |

## 90.6 Anti-gaming

The model is easy to game by writing documents. Three safeguards:

- Artefacts must be in use: the register is applied in code, the panel is run, the decision record is reviewed.
- A second person must be able to reproduce the artefact.
- Negative results count double. A programme with no recorded negatives is either lucky or not measuring.

## 90.7 A worked assessment

Illustrative, invented: a team scored access 4, architecture 3, content 2, answer systems 2, measurement 3 and governance 2. The weakest dimension was content, and the fastest improvement was to move content from occasional briefs to a brief system with two gates, which required four weeks and no engineering time.

Moving every dimension at once was rejected because it would have required a template rewrite, a new tool and a hiring decision in one quarter.

## 90.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Score high, no artefacts | Assessment is aspiration | Artefact requirement |
| Assessment differs by two levels | Ambiguous definitions | Rewrite the observable behaviour |
| Every dimension improves at once | Programme is gaming | Reproducibility check |
| Model used as a benchmark | Context not comparable | Remove the comparison |
| Level 5 but no negative results | Not measuring | Change log audit |
