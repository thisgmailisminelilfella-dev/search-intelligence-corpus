# Part XIII — Knowledge Maintenance

## Source registry, change control and monitoring

---

## 24.1 Why maintenance is part of the method

Search documentation changes. Crawler names change. Controls are added and withdrawn. A knowledge base without a maintenance method becomes a source of confident, outdated advice. This part defines what to monitor, how often, and what to do when a source changes.

---

## 24.2 Source registry (verified December 2026)

| Source | Publisher | URL | Reliability | Review cadence |
|---|---|---|---|---|
| Google Search Essentials | Google | developers.google.com/search/docs/essentials | Primary | Quarterly |
| Google spam policies | Google | developers.google.com/search/docs/essentials/spam-policies | Primary | Quarterly |
| Guide to ranking systems | Google | developers.google.com/search/docs/ranking/ranking-systems-guide | Primary | Quarterly |
| AI features and your website | Google | developers.google.com/search/docs/appearance/ai-features | Primary | Quarterly |
| Guide to generative AI optimization | Google | developers.google.com/search/docs/fundamentals/ai-optimization-guide | Primary | Quarterly |
| Generative AI controls | Google | developers.google.com/search/docs/fundamentals/gen-ai-controls | Primary | Quarterly |
| Search generative AI control (Search Console) | Google | support.google.com/webmasters/answer/16908024 | Primary | Quarterly |
| Attribution and factuality | Google | developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality | Primary | Quarterly |
| Core Web Vitals | web.dev / Google | web.dev/articles/vitals | Primary | Semiannual |
| CWV thresholds | web.dev / Google | web.dev/articles/defining-core-web-vitals-thresholds | Primary | Semiannual |
| OpenAI crawlers | OpenAI | developers.openai.com/api/docs/bots | Primary | Quarterly |
| Anthropic crawler guidance | Anthropic | support.claude.com/en/articles/8896518 | Primary | Quarterly |
| Perplexity crawlers | Perplexity | docs.perplexity.ai/docs/resources/perplexity-crawlers | Primary | Quarterly |
| Perplexity robots.txt FAQ | Perplexity | perplexity.ai/help-center/en/articles/10354969 | Primary | Quarterly |
| Bing Webmaster guidance | Microsoft | bing.com/webmasters/help | Primary | Quarterly |
| Bing AI Performance | Microsoft | bing.com/webmasters/help/ai-performance | Primary | Quarterly |
| Microsoft AI preferences | Microsoft | bing.com/webmasters/help/new-ai-preferences | Primary | Quarterly |
| Microsoft AI grounding in Copilot Studio | Microsoft Learn | learn.microsoft.com/copilot-studio | Primary | Semiannual |
| Robots exclusion protocol | IETF | datatracker.ietf.org (RFC 9309) | Standard | Rarely |
| Schema.org vocabulary | Schema.org | schema.org | Standard | Semiannual |
| llms.txt proposal | Jeremy Howard / community | llmstxt.org | Primary | Semiannual |
| GEO paper | Aggarwal et al., KDD 2024 | dl.acm.org/doi/10.1145/3637528.3671900 | Academic | As cited |
| GEO preprint | Aggarwal et al. | arxiv.org/abs/2311.09735 | Academic | As cited |

### 24.2.1 Reliability classes

- **Primary:** published by the operator of the system. Authoritative for that system, but may be incomplete.
- **Standard:** technical standards bodies. Authoritative for protocol, not for vendor behaviour.
- **Academic:** peer-reviewed or preprint research. Strong for mechanisms; limited for production specifics.
- **Practitioner:** documented tests and observations. Useful for hypotheses; not proof.
- **Vendor marketing:** lowest class. Treat claims about efficacy as advertising.

---

## 24.3 What changes and how often to check

| Topic | Volatility | Monitoring |
|---|---|---|
| Crawler user agents and IP ranges | Medium | Monthly automated check |
| Publisher controls and defaults | Medium | Quarterly |
| AI feature eligibility rules | Medium | Quarterly |
| Ranking system documentation | Low | Quarterly |
| Core Web Vitals thresholds | Very low | Annual |
| Structured data guidelines | Low | Quarterly |
| Academic findings | Low | Semiannual |
| Tool capabilities and pricing | High | Before purchase |
| SERP feature behaviour | High | Monthly |

---

## 24.4 Change procedure

When a source changes:

1. **Record the change** with date, URL and a quotation of the changed passage.
2. **Assess the impact** on current recommendations: which sections depend on it?
3. **Do not overwrite silently.** Preserve the previous state and note what changed.
4. **Update dependent sections** consistently, including claims that cited the old behaviour.
5. **Re-test** where the change affects a tactic, not just a definition.
6. **Log the revision** in the changelog.

### 24.4.1 Superseded claims register

| Claim | Source | Date superseded | Replaced by |
|---|---|---|---|
| FID is a Core Web Vital | web.dev | March 2024 | INP |
| rel=next/prev used for pagination | Google | 2019 | Not used |
| FAQ rich results widely available | Google | 2023 | Restricted to gov/health |
| Helpful content is a separate system | Google | March 2024 | Part of core ranking |
| Google sitemap ping endpoint | Google | 2023 | Removed |

---

## 24.5 Monitoring checklist

**Monthly**

- [ ] Crawler documentation for OpenAI, Anthropic, Perplexity, Google, Microsoft
- [ ] Search Console product updates
- [ ] Bing Webmaster Tools updates
- [ ] Record any new user agent or control

**Quarterly**

- [ ] Ranking systems guide and spam policies
- [ ] AI feature documentation and eligibility
- [ ] Structured data supported types
- [ ] Re-run the prompt panel and compare with baseline

**Annually**

- [ ] Rebuild the source registry
- [ ] Re-assess the evidence labels in Parts II–IV
- [ ] Retire outdated claims

---

## 24.6 What this edition could not verify

1. The precise citation-selection function of any production generative engine.
2. The weight of freshness, authority or corroboration in citation choice.
3. Whether llms.txt affects any production retrieval system.
4. The exact effect of structured data on citation frequency.
5. Vendor claims about training data that cannot be externally audited.
6. Production effects of GEO tactics beyond vendor-published or replicated studies.
7. The behaviour of surfaces not publicly documented at the time of writing.

Where these gaps affect a recommendation, the text labels it as uncertain. Where a reader needs a decision, the text recommends testing rather than asserting.
