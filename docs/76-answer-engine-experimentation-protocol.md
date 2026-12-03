# 76. Answer-engine experimentation protocol

**Scope.** Most claims about answer-engine behaviour come from a single observation, repeated as a belief. This chapter is a protocol for testing one claim at a time, with a written hypothesis, a repeatable measurement and a decision rule.

## 76.1 What can be tested and what cannot

| Testable | Not testable from outside |
|---|---|
| Whether a passage is extractable | Which passages the engine selects |
| Whether a page is retrieved for a prompt set | The ranking model's weights |
| Whether phrasing changes citation | The index composition |
| Whether structure changes representation | The grounding or safety rules |
| Whether access changes retrieval | Future platform changes |

Test the left column. Claims about the right column are speculation, and should be labelled as such or dropped.

## 76.2 Pre-registration

Write the test down before running it, in this form:

1. **Claim.** What you believe, in one sentence.
2. **Change.** Exactly what you will modify, on which URLs.
3. **Expected effect.** Which prompts, which direction, how large.
4. **Measurement.** Panel version, engines, runs per prompt, dates.
5. **Decision rule.** What result would make you keep the change, and what would make you revert it.
6. **Known confounds.** Platform changes, seasonality, other releases in the window.

A pre-registration takes ten minutes and prevents the most common error in this field, which is choosing the interpretation after seeing the result.

## 76.3 The unit of analysis

Sessions are the wrong unit. Answers are not sessions, and a citation may produce no session at all. The unit is the prompt-run:

- each prompt is a case;
- each run is a repeat of the case;
- the pass rate per prompt is the measure;
- the panel-level share is the aggregate.

This matters because three runs per prompt let you see instability, and instability is the main reason a single observation is worthless.

## 76.4 Noise and how large an effect must be

With 100 prompts and a baseline presence of 20 percent, the standard error is near 4 points, so a change smaller than about 8 points is indistinguishable from noise. [CONFIRMED: binomial arithmetic; correlations between clustered prompts make the real band wider]

Practical rules:

- Design the test to detect the effect you care about, or do not run it.
- Prefer one large change with a clear expected effect over five small changes.
- Repeat prompts three times and use the mean per prompt, not a single run.
- Report the interval, not only the point estimate.

## 76.5 The control condition

Without a control, a change in the panel is not attributable to your change. Cheap controls:

1. **Untouched pages.** A set of pages in the same cluster that you do not modify.
2. **Unchanged prompts.** Prompts that your change should not affect, tracked in parallel.
3. **Held-out engine.** If you change one engine's retrieval, keep another as a reference.
4. **Before and after with repeats.** Weak but better than a single before-and-after.

The untouched-page control is the most useful and the least used. If both the changed and unchanged pages move together, the platform moved, not you.

## 76.6 A worked protocol

The following is illustrative, with invented numbers:

- Claim: answers quoted from our page sit below a hero image, so extraction loses the opening answer.
- Change: move the answer paragraph above the hero on 40 pages in one cluster.
- Expected: cited share for 25 prompts rises from about 20 to about 35 percent within four weeks.
- Measurement: panel version 4, engine A only, three runs per prompt, two dates.
- Decision rule: keep if the share rises by more than 10 points and the control set is flat; revert if the control set moves by more than 5 points.
- Confounds: no engine release in the window; no other content release in the cluster.

This protocol is small, cheap, and its result can be explained to someone who was not there.

## 76.7 Reading the result

| Result pattern | Interpretation |
|---|---|
| Changed set up, control flat | Evidence for the change |
| Changed set up, control up | Platform effect, not the change |
| Changed set flat, control flat | No detected effect; report the interval |
| Changed set down | Revert and record the negative result |
| One prompt moved, others flat | Single-case anecdote, not a result |

## 76.8 Negative and null results

Record them. Three reasons:

- A null result stops a colleague repeating the same test.
- A negative result is a real finding about a technique others recommend.
- A library of tests is the only defence against folklore.

A null result is not a failure of the programme. A programme with no null results is not measuring.

## 76.9 When not to test

- When the panel is not stable enough to detect the effect.
- When several changes ship in the same window.
- When the platform is changing weekly; wait or test a different engine.
- When the cost of the test exceeds the value of the decision.

## 76.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Every test succeeds | Prompts chosen where you already appear | Panel sampling frame |
| No test ever succeeds | Effect too small for the panel | Power calculation |
| Results differ from a colleague | Different engine, region or date | Capture record |
| Test result reversed next month | Platform change or noise | Control set and dates |
| Team debates the interpretation | Pre-registration skipped | Write the decision rule first |
