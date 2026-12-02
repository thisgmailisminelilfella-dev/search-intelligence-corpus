# Part IV — GEO (8 of 8)

## Measurement, experimentation and audit

---

## 11.1 Why GEO measurement is hard

- Personalisation changes answers between sessions.
- Answers change over time as indexes and models update.
- Citations are sparse relative to the query space.
- Referral traffic is often unattributed.
- Vendor tools use opaque methodologies.
- There is no equivalent of a rank-tracking API with stable semantics.

A credible programme acknowledges these limits and uses multiple instruments rather than one number.

---

## 11.2 A measurement stack

| Layer | Instrument | What it answers |
|---|---|---|
| Presence | Manual or scripted prompt panel | Are we cited for priority prompts? |
| Share | Citation share across a fixed prompt set | How do we compare with competitors? |
| Accuracy | Claim audit of answers about the brand | Are facts about us correct? |
| Traffic | Referral analytics, direct and branded search | Is visibility producing visits? |
| Outcome | Conversions, pipeline, revenue | Is it producing business value? |
| Sentiment | Qualitative review of answer framing | How are we characterised? |

---

## 11.3 Designing a prompt panel

1. **Define the universe**: 30–100 prompts across commercial, comparative, informational and brand categories.
2. **Fix the wording** so measurements are comparable over time.
3. **Record platform, locale, date and whether search was used.**
4. **Capture**: cited domains, position of your citation, claims made about your brand, omissions.
5. **Repeat on a fixed cadence** (weekly or monthly).
6. **Store raw outputs** for auditability.

Sample size discipline: with 50 prompts, a change from 10% to 16% citation rate is within noise. Report confidence intervals or use larger panels before claiming effects.

---

## 11.4 Experiment design for GEO

### 11.4.1 What can be tested

- Passage structure: answer-first versus narrative.
- Table versus prose comparison.
- Added statistics and quotations.
- Added author and methodology sections.
- Internal linking to supporting evidence.
- Structured data additions.
- Freshness updates.

### 11.4.2 A defensible protocol

1. **Hypothesis**: "Adding an explicit comparison table increases citation frequency for comparative prompts."
2. **Unit of assignment**: pages, matched pairs by traffic and topic.
3. **Control group**: comparable pages left unchanged.
4. **Outcome**: citation count across a fixed prompt set, measured blind to condition where possible.
5. **Duration**: at least four measurement cycles after re-crawl.
6. **Confounds**: seasonality, platform updates, competitor changes.
7. **Pre-registration**: write the analysis plan before looking at results.

Most published GEO "tests" fail several of these criteria. That does not make them worthless, but it limits what can be concluded.

---

## 11.5 GEO audit framework

### Phase 1 — Access

- Is the site in each platform's index?
- Are search crawlers allowed?
- Are WAF rules blocking verified bots?
- Is content server-rendered?

### Phase 2 — Retrievability

- Which pages rank for priority queries and their fan-out?
- Which sub-questions are unanswered?
- Are sections self-contained?

### Phase 3 — Citation

- Which pages are cited, for which prompts?
- What do answers say about the brand?
- Which competitors are cited instead, and why?

### Phase 4 — Accuracy

- Are facts about products, pricing and policies correct in answers?
- Where do errors originate?
- Are corrections reflected over time?

### Phase 5 — Outcomes

- Referral sessions and conversions.
- Branded search trend.
- Pipeline attribution where possible.

---

## 11.6 Reporting template

| Metric | Baseline | Current | Change | Confidence |
|---|---|---|---|---|
| Prompts with citation | | | | |
| Citation share | | | | |
| Avg. citations per answer | | | | |
| Factual accuracy rate | | | | |
| Referral sessions | | | | |
| Assisted conversions | | | | |

Report the method, the prompt set and the dates alongside the numbers. A GEO number without a method is marketing.
