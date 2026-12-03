# 111. Appendix P: before you accept a recommendation

**Scope.** A short list of questions for any recommendation, audit, tool claim or internal proposal. Each question has a wrong answer that should stop the conversation.

## 111.1 The eight questions

1. Which stage does this address: access, indexing, ranking, surface, or answer?
2. What evidence shows that stage is failing?
3. What will be measured, with what instrument, and against what comparison?
4. What would make this recommendation wrong?
5. What is the smallest version of this change that could produce the effect?
6. Who is accountable if it fails, and when will we decide?
7. What is the cost, including the people and the delay?
8. What happens to the current state while this is in progress?

## 111.2 Answers that should stop the conversation

| Answer | Why it stops |
|---|---|
| It will improve rankings | No stage named, no mechanism |
| Best practice says so | No evidence about this site |
| It worked for another company | Their context is unknown |
| We will see after we ship it | No expected effect, no measurement |
| All the competitors do it | Not evidence of effect |
| The tool recommends it | A tool cannot diagnose your stage |
| It cannot hurt | Every change has a cost and a risk |

## 111.3 The five recommendations that usually fail

| Recommendation | Why it usually fails |
|---|---|
| Rewrite all content | The failing stage is often earlier |
| Migrate the platform | Changes everything, attributes nothing |
| Add structured data everywhere | Not a ranking factor; errors multiply |
| Build more pages | Publishing does not create discovery |
| Buy a visibility tool | Measurement before baseline is guesswork |

Each of these can be right. None of them is right by default, and none of them should be accepted without the first three questions.

## 111.4 The recommendation you should accept

A good recommendation has five properties:

1. It names one stage and one mechanism.
2. It cites evidence with a date, from this site.
3. It states the expected effect as a range.
4. It names a comparison, even a weak one.
5. It states what result would make the team stop.

## 111.5 A worked challenge

Illustrative, invented: a proposal asked for a 60-page content programme to recover a 30 percent traffic loss. The questions established that impressions had fallen 40 percent in the same period, that the affected section was a template whose content was client-rendered, and that no page in the section had been crawled for eleven weeks. The programme was replaced by one template fix, measured over ten weeks, which recovered the section before any content was written.

## 111.6 How to use this appendix

1. Read the questions aloud in the meeting, not afterwards in a document.
2. Require the stage and the evidence before discussing the plan.
3. Write the stop condition into the decision record.
4. If the answers are weak, ask for a diagnosis instead of a plan.
