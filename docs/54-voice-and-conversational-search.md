# 54. Voice and conversational search

**Scope.** Voice assistants answer one question with one answer. This chapter covers what changes when there is no screen, no list and no second chance.

## 54.1 The constraints

- One answer, spoken. No results page, no comparison view, no opportunity to scan.
- Short answers are read aloud; longer ones are truncated or handed off to a screen.
- Follow-up turns are common; the assistant keeps the conversational context.
- Local intent dominates mobile voice: hours, location, phone, directions.

Consequence: a voice answer must be correct in its first sentence or it is useless.

A second consequence is less obvious: the assistant chooses one source. Being the second-best answer is identical to being absent, because there is no second position.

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
2. Opening hours maintained, including holidays, with a clear update process and owner.
3. Location pages that name the neighbourhood and the service area.
4. LocalBusiness structured data with geo coordinates and opening hours.
5. Reviews that are real, recent and answered.
6. One canonical phone number; call tracking numbers must not replace it in markup.

Consistency is the mechanism. A mismatch between the site and the map listing is the most common reason a local assistant gives a competitor answer. [STRONG]

The failure is usually invisible in analytics: the answer was given to someone who never visited.

## 54.4 Conversational follow-ups

A voice session is a conversation, not a single query. Winning the follow-up requires:

- the first answer to be correct, so the user continues;
- the page to answer the natural next question;
- the brand to be nameable, so the user can ask about it directly.

Practical implication: cluster related answers on one page with clear question headings, so a follow-up can be satisfied by the same source. [HYPOTHESIS: assistants resolve follow-ups through their own query generation; the mechanism is not fully documented]

Write the follow-up question into the page as a heading. If the natural next question is not on the page, the conversation moves to a competitor.

## 54.5 Screen handoff

When voice fails, the assistant offers to show results on screen. That handoff is a second chance and a measurement point.

- Make the mobile page fast; a handoff to a slow page loses the user.
- Keep the answer above the fold on mobile, not after a hero image.
- Name the action clearly: call, directions, book.
- Use the same entity names as the spoken answer, so the user recognises the page.

## 54.6 Where voice fails commercially

- Multi-step purchases with no screen: rare and generally not worth optimising.
- Comparison shopping by voice: the assistant gives one recommendation; second place is invisible.
- Complex technical support: the user switches to screen when the first answer fails.

Prioritise voice effort where intent is simple and local: hours, prices, availability, directions, definitions.

## 54.7 Measurement

Voice traffic is hard to attribute. Practical proxies:

- counts of calls and direction requests from local listings;
- branded search growth after campaigns;
- assistant referral parameters where they exist;
- share of local queries where the business appears in assistant answers, sampled manually.

Do not present a voice visibility number as exact. Label it a sample, with a date, region and query list.

## 54.8 Deliberate practice

Three drills that build the skill:

1. Take a page and speak its first sentence aloud. If it needs setup to make sense, rewrite it.
2. Ask a voice assistant your own target question in three phrasings. Record which source it used.
3. Read the answer a competitor receives. Compare the passage structure, not the wording.

## 54.9 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Assistant gives wrong hours | Inconsistent local data | Listing versus site versus markup |
| Assistant names a competitor | Local data mismatch or weak reviews | Name, address, phone consistency |
| Voice answers truncate before the useful part | Answer too long | Shorten the opening passage |
| No local visibility | Missing LocalBusiness data | Markup and map listing |
| Follow-up turns to a competitor | Next question not answered on the page | Add the follow-up heading |
