# 65. Agentic search and AI agents

**Scope.** Assistants are moving from answering questions to taking actions: comparing, filling forms and purchasing. This chapter covers what that changes for publishers and commerce.

## 65.1 What an agent does differently

An agent reads a page to complete a task, not to read for pleasure.

| Reader | Needs |
|---|---|
| Human | Narrative, visual hierarchy, trust signals |
| Answer engine | Extracted passage, citation-worthiness |
| Agent | Structured, unambiguous data it can act on |

An agent needs prices, availability, options and constraints in machine-readable form. It rarely needs prose.

## 65.2 Controllability is the point

Before agents can transact, they must be able to read and navigate your site reliably.

- Server-rendered pages with semantic HTML. [STRONG]
- Consistent, stable URLs; no client-only routing for critical pages.
- Explicit availability, price and shipping data in structured form.
- Clear errors and reachable states; an agent cannot debug your JavaScript.
- Machine-readable policies: returns, shipping, warranties, jurisdiction.

## 65.3 Agentic commerce surfaces

OpenAI documents a commerce protocol and merchant onboarding for agentic checkout; Google documents commerce integrations for agent browsing. Specifics change quickly; consume the vendor documentation at the time of implementation, not from memory. [STRONG: vendor documentation exists and evolves]

Do not assume eligibility. Check current requirements, and treat any enrolment programme as an experiment with its own measurement.

## 65.4 Feeds and structured product data

- Maintain a product feed with identifiers, price, availability and shipping.
- Keep the feed consistent with page content and structured data.
- Treat the feed as a product surface with an owner and a quality budget.
- Monitor feed errors weekly; excluded items are invisible to every downstream surface.

## 65.5 The measurement question

Agent referrals are typically low-volume and hard to attribute. Start with:

- referral parameters and their conversion rates;
- branded search lift after agent exposure;
- direct and app sessions in the period;
- manual checks: ask an assistant to buy or compare in your category.

Record the observation date and method; do not report a referral number as total agent influence.

## 65.6 What to build first

Ordered by return for most businesses:

1. Fix structured product data and feed accuracy.
2. Make critical pages server-rendered and crawlable.
3. Write unambiguous policy pages an agent can read.
4. Only then, evaluate participating in agent checkout programmes.

## 65.7 Diagnostic table

| Symptom | Likely cause | Fix |
|---|---|---|
| Agent quotes wrong price | Feed and page disagree | Single source of truth |
| Agent cannot complete checkout | Client-only flow or unclear errors | Server-rendered, explicit states |
| Agent ignores your products | No structured availability | Add feed and markup |
| Agent referrals convert poorly | Intent mismatch or trust gap | Inspect landing page and policy |
