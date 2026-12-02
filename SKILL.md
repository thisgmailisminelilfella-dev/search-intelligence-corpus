---
name: search-intelligence-corpus
description: >-
  Professional knowledge system for SEO, AEO and GEO. Use when analysing search
  visibility, diagnosing crawl/index/ranking/citation problems, designing answer-first
  content, auditing AI visibility across Google AI Overviews, AI Mode, Bing/Copilot,
  ChatGPT Search, Perplexity and Claude, planning migrations, or building measurement
  and experimentation programmes. Covers mechanisms, diagnostics, templates, tools,
  evaluation and evidence labelling.
license: MIT
---

# Search Intelligence Corpus

A structured operating manual for search visibility across classical search, answer engines and generative engines. It is written to be reasoned with, not merely quoted.

## When to use this skill

Use it for any task involving:

- organic search visibility, rankings or traffic diagnosis;
- featured snippets, People Also Ask, voice or direct answers;
- AI Overviews, AI Mode, ChatGPT Search, Copilot, Perplexity or Claude citations;
- technical SEO, crawling, rendering, indexing or canonicalisation;
- content strategy, information architecture or internal linking;
- Core Web Vitals, structured data or migrations;
- SEO/AEO/GEO measurement, audits, experiments or roadmaps.

## How to load it

1. Read `docs/00-front-matter.md` for scope, conventions and the evidence labels.
2. Read the part you need (table below). Do not load everything for a narrow task.
3. For diagnosis, start with `docs/22`–`docs/24`.
4. For strategy, read `docs/21-unified-strategy.md` before recommending anything.
5. For platform questions, read `docs/15`–`docs/18` and `docs/42`, rather than generalising.

## Map

| Need | File |
|---|---|
| How retrieval, crawling, indexing and ranking work | `docs/01-foundations.md` |
| SEO strategy, pipeline, crawling, rendering | `docs/02-seo-strategy-and-crawling.md` |
| SEO rendering, indexing, canonicalisation | `docs/03-seo-rendering-and-indexing.md` |
| SEO architecture and internal linking | `docs/04-seo-architecture-and-internal-links.md` |
| SEO URLs, on-page, keyword research | `docs/05-seo-urls-onpage-keywords.md` |
| SEO technical performance and CWV | `docs/06-seo-technical-performance.md` |
| SEO structured data | `docs/07-seo-structured-data.md` |
| SEO links, digital PR, measurement | `docs/08-seo-links-measurement.md` |
| SEO audits, updates, recovery, enterprise | `docs/39-seo-audits-and-updates.md` |
| SEO specialisms (local, ecommerce, international, media, migrations) | `docs/36-seo-specialisms.md` |
| AEO architecture and answer systems | `docs/09-aeo-architecture.md` |
| AEO snippets, PAA and answer features | `docs/10-aeo-snippets-and-paa.md` |
| AEO direct answers and voice | `docs/11-aeo-direct-answers-and-voice.md` |
| AEO trust, credibility, industries | `docs/12-aeo-trust-and-industry.md` |
| AEO measurement and audits | `docs/37-aeo-measurement-and-audits.md` |
| AEO question patterns and templates | `docs/40-aeo-question-patterns.md` |
| GEO retrieval, grounding, citation | `docs/13-geo-architecture.md` |
| GEO crawlers, controls, llms.txt | `docs/14-geo-crawlers-and-controls.md` |
| GEO: Google AI Overviews, AI Mode, Gemini | `docs/15-geo-google-platforms.md` |
| GEO: Bing and Copilot | `docs/16-geo-microsoft-copilot.md` |
| GEO: ChatGPT Search | `docs/17-geo-openai-chatgpt.md` |
| GEO: Perplexity, Claude, other engines | `docs/18-geo-perplexity-claude-others.md` |
| GEO: technical and content engineering | `docs/19-geo-technical-and-content.md` |
| GEO: measurement, experiments, audits | `docs/20-geo-measurement-and-audits.md` |
| GEO: agentic commerce, feeds, multimodal | `docs/38-geo-agentic-and-multimodal.md` |
| Unified SEO/AEO/GEO strategy and prioritisation | `docs/21-unified-strategy.md` |
| Cross-platform comparison and decision matrix | `docs/42-platform-matrix.md` |
| Diagnostics: eligibility | `docs/22-diagnostics-eligibility.md` |
| Diagnostics: ranking, answer and citation | `docs/23-diagnostics-ranking-and-aeo.md` |
| Diagnostics: technical and business impact | `docs/24-diagnostics-technical-and-business.md` |
| Tools and technology directory | `docs/25-tools-directory.md` |
| Experimental research library | `docs/26-experiments.md` |
| Case studies | `docs/27-case-studies.md` |
| Audit and research templates | `docs/28-templates-audit.md` |
| AEO, GEO and reporting templates | `docs/29-templates-aeo-geo.md` |
| Reasoning frameworks | `docs/30-reasoning-frameworks.md` |
| Evaluation tests | `docs/31-evaluation-tests.md` |
| Evaluation rubric and exercises | `docs/32-evaluation-rubric.md` |
| Maintenance and source registry | `docs/33-maintenance-and-sources.md` |
| Dated platform change log | `docs/41-platform-change-log.md` |
| KPI definitions and formulas | `docs/43-kpi-library.md` |
| Glossary | `docs/34-glossary.md` |
| References | `docs/35-references.md` |

## Operating rules

1. **Label claims.** Use `[CONFIRMED]`, `[STRONG]`, `[EXPERIMENTAL]`, `[HYPOTHESIS]`, `[DISPUTED]`, `[OUTDATED]`.
2. **Never invent platform behaviour.** If it is not documented and not tested, say so.
3. **Separate SEO, AEO and GEO objectives.** A ranking win is not an answer win and not a citation win.
4. **Diagnose before recommending.** Establish the failing stage with evidence.
5. **Prefer primary sources.** Vendor documentation for vendor behaviour; RFCs for protocol; papers for mechanisms.
6. **Never promise rankings, citations or rich results.** Describe mechanisms and measurable plans.
7. **Update instead of overwriting.** Record superseded claims with dates.

## Limitations

This corpus was compiled in December 2026 from primary vendor documentation and published research. Platform behaviour changes; `docs/33` defines the review cadence. Citation-selection internals are not publicly documented and are labelled as inference where discussed. Nothing here guarantees visibility in any engine.
