---
name: search-intelligence-corpus
description: >-
  Professional knowledge system for SEO, AEO and GEO. Use when analysing search
  visibility, diagnosing crawl/index/ranking/citation problems, designing
  answer-first content, auditing AI visibility across Google AI Overviews, AI
  Mode, Bing/Copilot, ChatGPT Search, Perplexity and Claude, planning
  migrations, running Core Web Vitals programmes, or building measurement and
  experimentation plans. Covers mechanisms, diagnostics, templates, tools,
  evaluation and evidence labelling.
license: MIT
---

# Search Intelligence Corpus

A structured operating manual for search visibility across classical search, answer engines and generative engines. Written to be reasoned with, not merely quoted.

## When to use this skill

Use it for tasks involving:

- organic search visibility, rankings, traffic or conversion diagnosis;
- featured snippets, People Also Ask, voice or direct answers;
- AI Overviews, AI Mode, ChatGPT Search, Copilot, Perplexity or Claude citations;
- technical SEO, crawling, rendering, indexing or canonicalisation;
- content strategy, information architecture or internal linking;
- Core Web Vitals, structured data or migrations;
- SEO/AEO/GEO measurement, audits, experiments or roadmaps;
- international or ecommerce search architecture;
- governance, disclosure and editorial quality.

## How to load it

1. Read `docs/00-front-matter.md` for scope, conventions and evidence labels.
2. Read `docs/INDEX.md` for the full map with one-line descriptions.
3. Load only the part needed for the task; do not load everything for a narrow question.
4. For diagnosis, start with `docs/22`–`docs/24`, then `docs/62` for worked patterns.
5. For strategy, read `docs/21` and `docs/61` before recommending anything.
6. For platform questions, read `docs/15`–`docs/18`, `docs/42` and `docs/59`, rather than generalising from memory.

## Map (most-used entries)

| Need | File |
|---|---|
| Mechanisms and terminology | `docs/01-foundations.md` |
| SEO strategy, crawling, rendering, indexing | `docs/02`–`docs/04` |
| URLs, on-page, keywords | `docs/05-seo-urls-onpage-keywords.md` |
| Technical performance and CWV | `docs/06` · `docs/50` |
| Structured data | `docs/07` · `docs/51` |
| Links and digital PR | `docs/08` · `docs/48` |
| Audits, recovery, enterprise | `docs/39` |
| Specialisms | `docs/36` · `docs/44` · `docs/46` |
| Log analysis and crawl budget | `docs/45` |
| Content strategy and decay | `docs/47` |
| Migrations | `docs/49` |
| AEO architecture and answer systems | `docs/09`–`docs/12` |
| AEO writing, snippets, voice | `docs/52`–`docs/54` |
| Zero-click measurement | `docs/55` |
| GEO retrieval, grounding, citation | `docs/13` · `docs/56` |
| Crawler controls and llms.txt | `docs/14` · `docs/60` |
| Platform playbooks | `docs/15`–`docs/18` |
| GEO technical and measurement | `docs/19` · `docs/20` · `docs/59` |
| Agentic and multimodal | `docs/38` · `docs/65` |
| Entity and knowledge graph work | `docs/58` |
| Unified strategy and platforms | `docs/21` · `docs/42` |
| Diagnostics | `docs/22`–`docs/24` · `docs/62` |
| Roadmaps and roles | `docs/61` |
| Tools, experiments, case studies | `docs/25`–`docs/27` |
| Templates | `docs/28` · `docs/29` |
| Reasoning and evaluation | `docs/30`–`docs/32` |
| Maintenance and change log | `docs/33` · `docs/41` |
| KPIs and statistics | `docs/43` · `docs/63` |
| Governance and disclosure | `docs/64` |
| Brand, demand and attribution | `docs/66` |
| Content operations and QA | `docs/67` |
| Glossary and references | `docs/34` · `docs/35` |

## Operating rules

1. **Label every claim.** Use `[CONFIRMED]`, `[STRONG]`, `[EXPERIMENTAL]`, `[HYPOTHESIS]`, `[DISPUTED]`, `[OUTDATED]`.
2. **Never invent platform behaviour.** If it is not documented and not tested, say so.
3. **Separate SEO, AEO and GEO objectives.** A ranking win is not an answer win and not a citation win.
4. **Diagnose before recommending.** Establish the failing stage with evidence.
5. **Prefer primary sources.** Vendor documentation for vendor behaviour; RFCs for protocol; papers for mechanisms.
6. **Never promise rankings, citations or rich results.** Describe mechanisms and measurable plans.
7. **Update instead of overwriting.** Record superseded claims with dates.
8. **State attribution and sampling methods.** Report associations as associations.

## Limitations

Compiled December 2026 from primary vendor documentation and published research. Platform behaviour changes; `docs/33` defines review cadence and `docs/41` records dated changes. Citation-selection internals are not publicly documented and are labelled as inference. Nothing here guarantees visibility in any engine, and no claim should be presented as a guarantee.
