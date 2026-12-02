# Part IV — GEO (6 of 6)

## Perplexity, Claude and other generative engines

---

## 9.1 Perplexity

### 9.1.1 Crawlers

| Agent | Purpose | robots.txt |
|---|---|---|
| PerplexityBot | Surfaces and links sites in search results; not used for foundation-model training | Honoured |
| Perplexity-User | Fetches a page when a user asks a question | Generally ignored, because the user initiated the fetch |

Perplexity documents that PerplexityBot will not index the full or partial text of a disallowed site, but may still index the domain, headline and a brief factual summary. It also states that its third-party index providers are contractually required to respect robots.txt for news publishers.

### 9.1.2 What the product rewards

Perplexity answers are citation-dense: numbered sources are shown inline, often many per answer. Practitioner observation `[EXPERIMENTAL]` suggests:

- Pages that directly answer a sub-question are retrieved and cited.
- Recency matters for news and product queries.
- Clear, factual paragraphs outperform promotional prose.
- Forum and community sources are frequently cited for experiential questions.
- Tables and lists are extracted cleanly.

### 9.1.3 Practical steps

1. Allow PerplexityBot unless you have a deliberate policy reason not to.
2. Ensure content is available without JavaScript.
3. Answer sub-questions in self-contained passages.
4. Keep facts current and dated.
5. Monitor referrers from perplexity.ai and brand mentions.

---

## 9.2 Anthropic Claude

### 9.2.1 Crawlers

| Agent | Purpose | robots.txt |
|---|---|---|
| ClaudeBot | Collects content that may contribute to model training | Honoured |
| Claude-SearchBot | Crawls to improve search result quality | Honoured |
| Claude-User | Retrieves pages for user queries | Honoured, per Anthropic |
| Claude-Agent | Hosted browser driven by an agent | Identified by user agent and published IPs |

Anthropic states its bots honour robots.txt, including for user-initiated fetches, which distinguishes it from OpenAI and Perplexity's description of their user-triggered agents. It publishes IP ranges and has begun recognising an IETF AI-training preference signal.

### 9.2.2 Optimisation implications

The same structural principles apply: clean HTML, direct answers, clear entities, current facts. Claude's search features reward pages that read as authoritative documentation. Long, well-structured technical pages with explicit headings are advantaged over marketing pages.

---

## 9.3 Other significant surfaces

| Surface | Grounding | Notes |
|---|---|---|
| Gemini | Google Search, knowledge graph | Governed by Search inclusion and Google-Extended |
| Grok | Web and X content | Real-time social signals; different index |
| You.com | Own index plus partners | Citation-oriented; allows publisher controls |
| Brave Search and Summarizer | Independent index | Privacy-focused; own crawler |
| Yandex and Baidu assistants | Regional indexes | Local-language optimisation matters |
| Meta AI | Web plus platform content | Limited publisher documentation |
| Amazon Rufus | Product catalogue and reviews | Feed and review quality dominate |
| Vertical assistants | Domain data | Structured data and APIs matter more than pages |

### 9.3.1 The generalisation trap

A tactic that works on one platform often fails on another because retrieval sources differ. Google's answers depend on Google's index; Copilot's on Bing's; ChatGPT's on OpenAI's search stack; Perplexity's on its own and partner indexes. A page absent from Bing cannot be retrieved by Copilot no matter how well it performs in Google.

Therefore: verify index presence per platform before optimising content for that platform. This single discipline prevents most wasted GEO effort.

---

## 9.4 Comparing platform leverage

| Lever | Google AIO | Copilot | ChatGPT | Perplexity | Claude |
|---|---|---|---|---|---|
| Search index inclusion | Required | Required (Bing) | Usually required | Required | Required |
| Special publisher control | Search Console AI control | Page-level AI preferences | robots.txt per bot | robots.txt | robots.txt |
| Structured data | Helps | Helps | Helps | Helps | Helps |
| Freshness | Varies | Varies | Varies | High | Varies |
| Citation density | Moderate | Moderate | Low to moderate | High | Moderate |
| First-party analytics | Generative AI report | AI Performance report | Referrals only | Referrals only | Referrals only |

Read this table as a map of uncertainty, not as a ranking of importance. The cells that say "varies" are the ones where testing beats assumption.
