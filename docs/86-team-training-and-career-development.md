# 86. Team, training and career development

**Scope.** Most search programmes are limited by the team, not the tools. This chapter is the people system: the roles, the competence ladder, a curriculum with exercises, an assessment that tests judgement, and a hiring process that does not reward trivia.

## 86.1 The roles

| Role | Owns | Does not own |
|---|---|---|
| Technical search engineer | Access, rendering, indexation, performance | Content strategy |
| Search strategist | Demand, architecture, priorities | Server configuration |
| Content lead | Briefs, standards, editorial quality | Technical eligibility |
| Answer and citation lead | Passage craft, panels, per-engine diagnosis | Crawl and index |
| Analyst | Measurement, panels, attribution | Recommendations |
| Owner | Decisions and budget | Weekly execution |

Small teams combine roles. Combining is fine; not naming the combination is not. A team of three can cover all six functions only if each person knows which two they are not doing.

## 86.2 The competence ladder

Four levels, each defined by observable behaviour rather than years.

| Level | Observable behaviour |
|---|---|
| Foundation | Can run the instrument pack and describe what each number means |
| Practitioner | Can diagnose a failing stage and propose one change with a measurable test |
| Senior | Can design a programme, foresee the failure modes, and defend a budget |
| Lead | Can set strategy under uncertainty and develop other people to senior |

Progression is evidenced by artefacts: an audit that another person could reproduce, a change log with a negative result recorded, a brief that passed review without a rewrite, a panel that changed a decision.

## 86.3 The curriculum

| Module | Content | Exercise |
|---|---|---|
| 1. Mechanisms | Retrieval, crawling, rendering, ranking, synthesis | Explain each stage in a page of plain text |
| 2. Evidence | Labels, sources, claim discipline | Label ten claims from a real page |
| 3. Access audit | Robots, sitemaps, render parity, canonicals | Audit one template end to end |
| 4. Diagnosis | Failing-stage method | Diagnose two cases from `docs/62` |
| 5. Content craft | Briefs, answer-first, structure | Rewrite one page and defend the change |
| 6. Answer systems | Panels, extraction, citation states | Run a 20-prompt panel three times |
| 7. Measurement | Panels, noise, attribution, holdouts | Design a test with a control |
| 8. Communication | Reporting, decisions, uncertainty | Write a one-page report for an executive |

Each module ends with a review by someone at senior level. The review question is not did you finish, but would I trust this artefact in front of a client.

## 86.4 Assessment

Test judgement, not recall. Three formats that work:

1. **The diagnosis.** Give the evidence from a constructed case and ask for the failing stage, the first check and what would change the diagnosis.
2. **The brief.** Give a demand source and ask for a one-page brief, then have a reviewer attempt to write against it.
3. **The challenge.** Present a vendor claim and ask for the test that would establish whether it is true.

Formats that do not work: definitions quizzes, tool-name trivia, and questions with one documented answer that can be looked up in a minute.

## 86.5 The first 30 days for a new hire

1. Days 1 to 3: read `docs/00`, `docs/01` and `docs/21`, then explain the three-discipline split aloud.
2. Days 4 to 7: run the instrument pack on the live site; record the baseline.
3. Week 2: shadow one audit and reproduce a section of it independently.
4. Week 3: diagnose two cases from `docs/62` without help.
5. Week 4: present one finding to the team with a proposed test.

## 86.6 Knowledge management

Three artefacts keep knowledge from leaving with a person:

- **Decision records.** One page per decision: date, decision, alternatives, evidence, owner, review date.
- **Instrument documentation.** For each instrument: input, output, acceptance, owner, refresh.
- **Change log.** Every change with a date and expected effect, and a later entry with the measured result.

A team with these three can absorb a departure. A team without them starts again.

## 86.7 Hiring

A 45-minute exercise beats an interview. Give the candidate a real crawl export and a real query set, and ask for one page: what is failing, what you would change, how you would measure it, and what would make you stop.

Judge: does the diagnosis name a stage, is the change template-level, is the test pre-registered, and does the candidate admit what the evidence cannot show.

## 86.8 Career paths

| Path | Strength | Risk |
|---|---|---|
| Specialist | Deep diagnosis in one discipline | Blind to adjacent causes |
| Generalist | Cross-discipline diagnosis | Shallow in each |
| Lead | Strategy and people | Drifts from evidence |

The failure mode of the specialist is fixing the wrong stage confidently. The failure mode of the generalist is recommending everything at once. The failure mode of the lead is reporting instead of diagnosing. Rotate people through artefacts to counter each.

## 86.9 Common failures

| Failure | Symptom | Fix |
|---|---|---|
| Training is tool demos | Team cannot diagnose | Curriculum of mechanisms |
| No artefacts | Knowledge leaves with people | Decision records |
| One person owns everything | Bus factor of one | Pair on instruments |
| Assessment tests recall | Confident wrong answers | Diagnosis exercises |
| No review culture | Errors ship silently | Senior review gates |

## 86.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Team recommends everything | No diagnosis training | Module 4 exercises |
| Audits not reproducible | No instrument spec | Documentation |
| Same mistake repeats quarterly | No post-incident review | Decision records |
| Hiring fails after 3 months | Exercise did not test judgement | Rewrite the task |
| Strategy changes every month | No decision owner | Roles table |
