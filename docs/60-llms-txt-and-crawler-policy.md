# 60. llms.txt, crawler policy and licensing

**Scope.** Publishers face a real decision: allow AI crawlers, sell access to them, or block them. This chapter separates documented platform behaviour from the proposals and marketing claims surrounding it.

## 60.1 What llms.txt is and is not

llms.txt is a proposed convention (a Markdown file at the site root) for describing a site to language models: a summary, curated links and usage notes.

- It is a proposal, not a standard. [CONFIRMED: the convention originates with a 2024 proposal by Jeremy Howard; it is not ratified by any standards body]
- Adoption by engines is uneven and undocumented at the level of retrieval behaviour. [STRONG]
- Google states that Search does not use llms.txt. [CONFIRMED: Google public statement]
- Treating it as a visibility tactic for Google Search is a category error.

Legitimate uses: describing licensing terms for AI use, pointing to canonical summaries, and giving a machine-readable version of your public information position. Those are documentation and policy uses, not ranking levers.

## 60.2 The four-bot reality

Engines separate indexing crawlers from user-triggered fetchers.

| Purpose | Pattern | Publisher implication |
|---|---|---|
| Indexing for answers | Dedicated bot, documented token | Blocking removes you from that engine's answers |
| User-initiated fetch | Often from user IPs or a user token | Blocking does not stop the user action |
| Training | Separate token where declared | Blocking changes training inclusion, not answers |
| Monitoring or ads | Separate token | Blocking has little visibility effect |

Google documents Google-Extended as a control for generative AI training and grounding, separate from Googlebot. OpenAI documents GPTBot as a crawling control and OAI-SearchBot for search. Anthropic and Perplexity document similar splits. [CONFIRMED: vendor documentation]

Practical rule: decide per purpose, not per company. A single robots.txt rule for an entire vendor usually blocks more than intended.

## 60.3 robots.txt mechanics that matter

- robots.txt is advisory for well-behaved crawlers and is not enforcement. [CONFIRMED: RFC 9309]
- Changes propagate within roughly 24 hours for OpenAI crawlers. [CONFIRMED: OpenAI documentation]
- Rules match on path prefixes; escaping and wildcards are limited and often misapplied.
- A disallow blocks fetching, not indexing of an already-known URL.
- Perplexity documents that even with its crawler blocked, it may still index domain, headline and summary from other sources. [CONFIRMED: Perplexity documentation] Blocking is not invisibility.

## 60.4 Licensing and commercial positions

Options, from open to closed:

1. **Open.** Allow all bots, publish openly, accept that content becomes training material.
2. **Answer-only.** Allow indexing bots, block training crawlers, keep content citable.
3. **Paid access.** Use documented crawler controls plus contractual licences; enforceability depends on jurisdiction and is untested at scale. [HYPOTHESIS]
4. **Closed.** Block all AI crawlers and rely on classical search.

Decision inputs: whether citations create value for you, whether your content is a product, and whether legal counsel supports enforcement. Do not adopt a policy because a competitor did; their economics differ.

## 60.5 Implementation checklist

1. Inventory which bots currently fetch your site, verified by IP not user agent.
2. Write a purpose-based policy, one line per purpose.
3. Test changes in staging and verify with a fetch tool.
4. Keep the policy in version control with a changelog.
5. Re-audit quarterly; tokens change.

## 60.6 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Excluded from one engine | That engine's bot blocked | robots rule per token |
| Blocked but still appears | Indexing from third-party sources | Alternative sources for the same facts |
| Policy change had no effect | CDN or WAF rule earlier in the path | Edge configuration |
| Training blocked, answers unaffected | Separate tokens | Vendor token list |
