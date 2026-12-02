# Part IV — GEO (2 of 6)

## Crawler access, publisher controls and machine-readable files

---

## 5.1 The three-bot pattern

Every major AI operator now separates its crawlers by purpose. The distinction is the single most important technical fact in GEO.

| Operator | Training | Search/index | User-triggered fetch |
|---|---|---|---|
| OpenAI | GPTBot | OAI-SearchBot | ChatGPT-User |
| Anthropic | ClaudeBot | Claude-SearchBot | Claude-User (plus Claude-Agent for agentic browsing) |
| Perplexity | none documented | PerplexityBot | Perplexity-User |
| Google | Google-Extended (training and grounding of Gemini apps) | Googlebot | Googlebot plus user agents for user-triggered fetches |
| Microsoft | Bingbot plus AI training controls | Bingbot | Copilot grounding controls |

### 5.1.1 Why the split matters

Blocking the training crawler is a training decision. Blocking the search crawler removes you from that platform's answers. Blocking the user-triggered fetcher prevents live retrieval when a user asks about your page.

A common, defensible configuration for a publisher that wants citations but not training:

```
User-agent: GPTBot
Disallow: /

User-agent: OAI-SearchBot
Allow: /

User-agent: ChatGPT-User
Allow: /
```

And equivalently for Anthropic and Perplexity, using their documented tokens.

### 5.1.2 Documented behaviour, per vendor

- **OpenAI** documents that a site opted out of OAI-SearchBot will not be shown in ChatGPT search answers, though it may still appear as a navigational link. Robots.txt changes can take about 24 hours to take effect. OpenAI publishes IP ranges as JSON files per bot.
- **Anthropic** documents that blocking Claude-SearchBot prevents indexing for search, which may reduce visibility and accuracy in search answers; blocking Claude-User may reduce visibility in user-directed search. Anthropic says its bots honour robots.txt, including for user-initiated fetches.
- **Perplexity** documents that PerplexityBot will not index the full or partial text of a disallowed site, but that it may still index the domain, headline and a brief factual summary. Perplexity-User generally ignores robots.txt because a user initiated the fetch.
- **Google** separates Search generative AI inclusion through a Search Console control, and training/grounding of Gemini apps through the Google-Extended token.

These are vendor statements about their own systems. They are commitments, not independently verifiable facts.

---

## 5.2 Google's controls

Google provides several independent controls:

| Control | Scope | Where |
|---|---|---|
| Search generative AI control | Inclusion of links and content in AI Overviews, AI Mode and generative features in Discover | Search Console settings |
| Google-Extended | Training and grounding for certain Gemini products | robots.txt |
| GoogleOther | Non-Search uses such as R&D crawls | robots.txt |
| `nosnippet`, `data-nosnippet`, `max-snippet` | Preview and snippet length | Meta tags and attributes |
| `noindex` | Index inclusion | Meta robots, headers |

The Search generative AI control was rolled out broadly in 2026. Excluding a site removes it from those features and from the traffic and impressions they generate. Google states the control is not used as a ranking signal elsewhere.

---

## 5.3 Microsoft's controls

Microsoft documents a page-level AI preference framework extending beyond robots.txt:

- **AI Training preference**, settable at page level via meta tag or HTTP header, overriding robots.txt.
- **AI Grounding preference**, separate from training, with three states: Allow (default), DisallowExtended (grounding in Microsoft-operated experiences but not third-party grounding services), and Disallow.
- Legacy `NOCACHE` and `NOARCHIVE` tags affect inclusion and linking in Copilot-style experiences.

Bing Webmaster Tools also provides an **AI Performance report** showing cited pages, average cited pages per day, grounding queries, and citation share.

---

## 5.4 llms.txt, assessed

### 5.4.1 What it is

A proposed Markdown index at `/llms.txt`, introduced by Jeremy Howard in September 2024, revised in 2026. It lists key pages with short descriptions so agents can find content without parsing HTML. It grants nothing and blocks nothing.

### 5.4.2 What the evidence says

- Adoption is real but uneven: roughly 5–13% of top sites in large scans, higher among developer-tool sites.
- Google states that Search does not use llms.txt, including for generative features.
- OpenAI and Anthropic crawler documentation does not mention reading it.
- Server-log studies have found little evidence of AI search crawlers fetching it.
- Coding agents do use it when pointed at documentation.

`[STRONG]` that llms.txt does not improve Google Search visibility. `[HYPOTHESIS]` that it may help agentic or coding tools. It is cheap to publish and harmless, but it is not a GEO lever for search answers.

---

## 5.5 WAF and bot-management pitfalls

A large share of "AI cannot see my site" cases are infrastructure problems:

- Bot protection blocking verified crawler IPs.
- Rate limiting that treats crawlers as attackers.
- Geolocation or JS challenges in front of content.
- CDN rules blocking JSON or API endpoints used by the page.

Verification method: check logs for the published IP ranges of each bot, confirm 200 responses for the HTML, and test with the vendor's documented user agent from a controlled environment. Do not rely on user-agent strings alone; they are spoofable, and blocking by string can harm legitimate traffic.
