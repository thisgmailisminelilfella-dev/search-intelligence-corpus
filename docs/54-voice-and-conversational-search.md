# 54. Voice and conversational search

**Scope.** Voice assistants answer one question with one answer. This chapter covers what changes when there is no screen, no list and no second chance.

## 54.1 The constraints

- One answer, spoken. No results page, no comparison view, no opportunity to scan.
- Short answers are read aloud; longer ones are truncated or linked to a screen.
- Follow-up turns are common; the assistant keeps the conversational context.
- Local intent dominates on mobile voice: hours, location, phone, directions.

Consequence: a voice answer must be correct on the first sentence or it is useless.

## 54.2 What wins a voice answer

| Requirement | Why |
|---|---|
| Short direct answer | Read aloud in one breath |
| Unambiguous subject | No pronouns, no context dependence |
| Factual accuracy | No chance to correct with a second sentence |
| Local details | Local queries dominate voice |
| Structured data for local entities | Feeds knowledge panels and assistants |

## 54.3 Local voice readiness

Checklist for physical businesses:

1. Business name, address and phone identical everywhere: site, listings, maps, structured data.
2. Hours of operation maintained, including holidays, with a clear update process.
3. Location pages that name the neighbourhood and the service area.
4. LocalBusiness structured data with geo coordinates and opening hours.
5. Reviews that are real, recent and responded to.

Consistency is the mechanism. A mismatch between the site and the map listing is the most common reason a local assistant gives a competitor answer. [STRONG]

## 54.4 Conversational follow-ups

A voice session is a conversation, not a single query. Winning the follow-up requires:

- the first answer to be correct, so the user continues;
- the page to answer the natural next question;
- the brand to be nameable, so the user can ask about it directly.

Practical implication: cluster related answers on one page with clear question headings, so a follow-up can be satisfied by the same source. [HYPOTHESIS: assistants resolve follow-ups through their own query generation; the mechanism is not fully documented]

## 54.5 Where voice fails commercially

- Multi-step purchases with no screen: rare and generally not worth optimising for.
- Comparison shopping by voice: the assistant gives one recommendation; being second is invisible.
- Complex technical support: the user switches to screen when the first answer fails.

Prioritise voice effort where intent is simple and local: hours, prices, availability, directions, definitions.

## 54.6 Measurement

Voice traffic is hard to attribute. Practical proxies:

- quote of calls and direction requests from local listings;
- branded search growth after campaigns;
- assistant referral parameters where they exist;
- share of local queries where the business appears in assistant answers, sampled manually.

Do not present a voice visibility number as exact. Label it a sample.

## 54.7 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Assistant gives wrong hours | Inconsistent local data | Listing versus site versus markup |
| Assistant names a competitor | Local data mismatch or weak reviews | Name, address, phone consistency |
| Voice answers truncate at the useful part | Answer too long | Shorten the opening passage |
| No local visibility | Missing LocalBusiness data | Markup and map listing |
