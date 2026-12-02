# Part IV — GEO (5 of 6)

## OpenAI: ChatGPT Search

---

## 8.1 How ChatGPT Search works, as documented

OpenAI documents a search product that surfaces websites in results and cites sources. The crawler ecosystem is split:

| Agent | Purpose | robots.txt |
|---|---|---|
| OAI-SearchBot | Surfaces sites in ChatGPT search results | Honoured; opt-out removes the site from search answers, though navigational links may remain |
| GPTBot | Collects content that may train foundation models | Honoured; disallow signals training opt-out |
| ChatGPT-User | Fetches pages for user actions | May not apply, because a user initiated the action |
| OAI-AdsBot | Validates ad landing pages | Advertisers must allow it |

OpenAI notes that robots.txt changes can take about 24 hours to take effect, publishes IP ranges per bot as JSON, and states that if both search and training crawlers are allowed it may reuse one crawl for both purposes.

---

## 8.2 Implications for publishers

### 8.2.1 The training-versus-visibility trade-off

A publisher can block GPTBot and still appear in ChatGPT search via OAI-SearchBot. Conversely, allowing GPTBot does not guarantee citations. The two decisions are independent, and conflating them is a common error in policy discussions.

### 8.2.2 User-triggered fetches

ChatGPT-User retrieves a page because a person asked about it. Blocking it prevents the assistant from reading your page in that moment, which can mean answers about you rely on other sources. Since the fetch is user-initiated, robots.txt may not apply; firewall rules are the effective control if you truly want to block it.

### 8.2.3 Crawl reuse

If both crawlers are allowed, OpenAI may use one crawl for both purposes. This means the crawl you permit for search may also inform training. A publisher who cares about the distinction should make it explicitly via separate directives.

---

## 8.3 What tends to get cited

There is no published ranking function for ChatGPT citations. Observable patterns from practitioner testing, to be treated as `[EXPERIMENTAL]`:

- Pages that rank in Bing or a partner index are more likely to be retrieved.
- Direct, factual answers with numbers and dates are favoured over discursive essays.
- Pages with clear headings and scannable structure are easier to ground on.
- Sources with recognisable authority in the subject appear more often.
- Freshness matters for time-sensitive queries.
- Content behind JavaScript-only rendering is disadvantaged.

None of this is a guarantee. The system changes frequently, and citation behaviour varies by query class and by whether search is invoked.

---

## 8.4 Practical GEO checklist for ChatGPT

1. Allow OAI-SearchBot; decide GPTBot separately.
2. Confirm Bing index coverage, since retrieval often depends on it.
3. Keep primary content in server-rendered HTML.
4. Answer the question in the first paragraph.
5. State facts with units, dates and conditions.
6. Use tables for comparisons and specifications.
7. Maintain consistent entity naming across the site.
8. Publish and maintain pages that others cite (original data, definitions, documentation).
9. Monitor referral traffic and brand mentions; ChatGPT referrals are often unattributed.
10. Re-test quarterly, because behaviour changes.

---

## 8.5 Measuring ChatGPT visibility

Options, in ascending order of rigour:

| Method | What it gives | Limits |
|---|---|---|
| Manual prompt testing | Qualitative citation presence | Small samples, personalisation |
| Scripted prompt panels | Repeated measures over time | Cost, rate limits, terms of service |
| Referral analytics | Sessions from ChatGPT | Many referrals unattributed |
| Brand search lift | Demand effects | Confounded by other marketing |
| Third-party visibility tools | Aggregated citation tracking | Opaque methodology |

A defensible programme combines a fixed prompt panel (same prompts, same cadence), referral analytics, and brand-demand tracking. Report all three; none alone is sufficient.
