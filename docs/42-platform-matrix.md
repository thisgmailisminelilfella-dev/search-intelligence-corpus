# Cross-Platform Matrix

## How the generative surfaces actually differ

This matrix is the practical companion to Parts III–IV. Read every row as: what the platform does, what a publisher can control, and what can be measured.

---

## 33.1 Retrieval source

| Platform | Primary retrieval | Fallback | Publisher consequence |
|---|---|---|---|
| Google AI Overviews | Google Search index | Fan-out across the same index | Ranking and indexation in Google are prerequisites |
| Google AI Mode | Google Search index | Fan-out, multi-turn | Same, with more sub-question coverage |
| Gemini apps | Google Search grounding when enabled | Model knowledge | Grounding is a product setting, not a publisher choice |
| Bing AI summaries | Bing index | Bing ranking systems | Bing indexation required |
| Microsoft Copilot | Bing index | Partner data | Bing indexation and AI preferences |
| ChatGPT Search | OpenAI search stack | Partner and web indexes | Crawler access and index presence |
| Perplexity | Own and partner indexes | User-triggered fetch | Crawlability and factual density |
| Claude search | Search index | User-triggered fetch | Crawlability and structure |

**Decision rule:** before optimising for any platform, confirm the page is present in *that* platform's retrieval source. Most wasted GEO effort is optimisation for an index the page is not in.

---

## 33.2 Crawler control

| Platform | Training control | Search control | Granularity |
|---|---|---|---|
| Google | Google-Extended | Search Console generative control | Site-level plus page directives |
| Microsoft | AI Training preference | AI Grounding preference (Allow, DisallowExtended, Disallow) | Page-level, meta or header |
| OpenAI | GPTBot | OAI-SearchBot | Per-bot, robots.txt |
| Anthropic | ClaudeBot | Claude-SearchBot | Per-bot, robots.txt |
| Perplexity | Not applicable | PerplexityBot | Per-bot, robots.txt |

**Decision rule:** decide training and retrieval separately, per platform. The default on most platforms is inclusion; opting out is a deliberate commercial decision that requires a documented rationale.

---

## 33.3 Content requirements

| Requirement | Importance | Platform sensitivity |
|---|---|---|
| Indexed page | Essential | All |
| Server-rendered text | Essential | All |
| Answer-first passage | High | Google, Perplexity, ChatGPT |
| Clear headings | High | All |
| Entity naming consistency | High | All |
| Tables for comparisons | High | Perplexity, Copilot, AI Mode |
| Dates on changeable facts | High | All |
| Sources and citations | High | All, especially consequential topics |
| Structured data | Medium | Shopping, local, rich results |
| llms.txt | Unproven | None documented for search |

---

## 33.4 Measurement availability

| Platform | First-party reporting | Citation-level detail | Referral clarity |
|---|---|---|---|
| Google Search | Performance report, generative AI report | Aggregate impressions | Partial |
| Microsoft | AI Performance report | Cited pages, grounding queries, citation share | Good |
| OpenAI | None | None | Referrals often unattributed |
| Perplexity | None | None | Referrals visible |
| Anthropic | None | None | Referrals visible |

**Decision rule:** in the absence of first-party data, use a fixed prompt panel, referral analytics and brand demand. Report the method with every number.

---

## 33.5 Platform-specific tactics that do not transfer

| Tactic | Works on | Does not imply |
|---|---|---|
| Google Search Console AI control | Google | Any effect on Bing or OpenAI |
| Bing AI Performance optimisation | Microsoft | Google citation behaviour |
| llms.txt publication | Coding agents, possibly | Google Search inclusion |
| FAQ schema | Rich-result eligibility | AI answer inclusion |
| Google-Extended blocking | Gemini training and grounding | AI Overview inclusion |
| IndexNow | Bing discovery | Google discovery |

---

## 33.6 A portfolio approach

Treat platforms as a portfolio with different expected returns and costs.

1. Rank platforms by the share of your addressable audience that uses them.
2. Rank by whether you are present in their retrieval source.
3. Rank by whether you can measure the effect at all.
4. Invest first in the platforms where presence, control and measurement overlap.
5. Maintain a defensive presence elsewhere: be indexed and accurate, even without a dedicated programme.

For most organisations in 2026, that produces: Google (mandatory), Bing/Copilot (mandatory for Microsoft ecosystems), ChatGPT (high priority for technical and consumer audiences), Perplexity (high priority for research and comparison queries), Claude (growing, especially for technical documentation).

This ranking is an assumption, not a finding. Verify it against your own audience data.
