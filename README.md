<div align="center">

# Search Intelligence Corpus

**A professional knowledge system for SEO, AEO and GEO**

<sub>Edition 1.0 · December 2026 · MIT</sub>

</div>

---

A structured operating manual for search visibility across **classical search**, **answer engines** and **generative engines** — written to be reasoned with, not merely quoted.

It is designed to be used in two ways:

- **by people:** mechanisms, diagnostics, procedures, templates and audits;
- **by AI systems:** as a [`SKILL.md`](SKILL.md) skill with evidence labels and explicit uncertainty.

> **Scope note.** This corpus covers SEO, AEO and GEO. It does not claim to make a reader omniscient, and it does not guarantee visibility in any engine. Where evidence is thin, the text says so.

---

## Quick start

| I want to… | Open |
|---|---|
| Load this as an AI skill | [`SKILL.md`](SKILL.md) |
| Read scope, conventions and evidence labels | [`docs/00-front-matter.md`](docs/00-front-matter.md) |
| Understand the machinery | [`docs/01-foundations.md`](docs/01-foundations.md) |
| Diagnose a problem | [`docs/22`](docs/22-diagnostics-eligibility.md) · [`docs/23`](docs/23-diagnostics-ranking-and-aeo.md) · [`docs/24`](docs/24-diagnostics-technical-and-business.md) |
| Build a unified strategy | [`docs/21-unified-strategy.md`](docs/21-unified-strategy.md) |
| Compare platforms | [`docs/42-platform-matrix.md`](docs/42-platform-matrix.md) |
| Choose metrics | [`docs/43-kpi-library.md`](docs/43-kpi-library.md) |
| Work on Google AI surfaces | [`docs/15-geo-google-platforms.md`](docs/15-geo-google-platforms.md) |
| Work on Bing/Copilot | [`docs/16-geo-microsoft-copilot.md`](docs/16-geo-microsoft-copilot.md) |
| Work on ChatGPT Search | [`docs/17-geo-openai-chatgpt.md`](docs/17-geo-openai-chatgpt.md) |
| Work on Perplexity/Claude | [`docs/18-geo-perplexity-claude-others.md`](docs/18-geo-perplexity-claude-others.md) |
| Test an AI's competence | [`docs/31`](docs/31-evaluation-tests.md) · [`docs/32`](docs/32-evaluation-rubric.md) |
| Keep knowledge current | [`docs/33`](docs/33-maintenance-and-sources.md) · [`docs/41`](docs/41-platform-change-log.md) |

---

## The three disciplines, in one table

| | SEO | AEO | GEO |
|---|---|---|---|
| **Unit of success** | Ranked URL | Extracted answer | Cited or accurately represented source |
| **Consumer** | Human scanning results | Human or assistant wanting one answer | Human reading a synthesis |
| **Mechanism** | Retrieval and ranking | Passage extraction | Retrieval, reranking, grounding, generation |
| **Main risk** | Being outranked | Present but not selected | Absent or misrepresented |
| **Main measurement** | Rankings, clicks, conversions | Feature ownership, zero-click share | Citations, accuracy, referrals |

They share crawl, index, rendering, structure and trust. They diverge at retrieval, selection and presentation. [`docs/21`](docs/21-unified-strategy.md) resolves the conflicts.

---

## Table of contents

### Part I — Foundations
- [Foundations of search and machine retrieval](docs/01-foundations.md) — retrieval, crawling, rendering, indexing, ranking, RAG, fan-out, metrics

### Part II — SEO
- [Strategy, pipeline and crawling](docs/02-seo-strategy-and-crawling.md)
- [Rendering, indexing and canonicalisation](docs/03-seo-rendering-and-indexing.md)
- [Architecture and internal linking](docs/04-seo-architecture-and-internal-links.md)
- [URLs, on-page work and keyword research](docs/05-seo-urls-onpage-keywords.md)
- [Technical performance and Core Web Vitals](docs/06-seo-technical-performance.md)
- [Structured data](docs/07-seo-structured-data.md)
- [Links, digital PR and measurement](docs/08-seo-links-measurement.md)
- [Audits, updates, recovery, automation, enterprise](docs/39-seo-audits-and-updates.md)
- [Specialisms: local, ecommerce, international, media, migrations](docs/36-seo-specialisms.md)

### Part III — AEO
- [Answer engines, question behaviour and extraction](docs/09-aeo-architecture.md)
- [Featured snippets, PAA and answer features](docs/10-aeo-snippets-and-paa.md)
- [Direct-answer architecture and voice](docs/11-aeo-direct-answers-and-voice.md)
- [Trust, credibility and industry patterns](docs/12-aeo-trust-and-industry.md)
- [Measurement, audits and implementation](docs/37-aeo-measurement-and-audits.md)
- [Question pattern library](docs/40-aeo-question-patterns.md)

### Part IV — GEO
- [Generative retrieval, grounding and citation](docs/13-geo-architecture.md)
- [Crawler access, publisher controls and llms.txt](docs/14-geo-crawlers-and-controls.md)
- [Google: AI Overviews, AI Mode, Gemini](docs/15-geo-google-platforms.md)
- [Microsoft: Bing and Copilot](docs/16-geo-microsoft-copilot.md)
- [OpenAI: ChatGPT Search](docs/17-geo-openai-chatgpt.md)
- [Perplexity, Claude and other engines](docs/18-geo-perplexity-claude-others.md)
- [Technical GEO and content engineering](docs/19-geo-technical-and-content.md)
- [Measurement, experimentation and audits](docs/20-geo-measurement-and-audits.md)
- [Agentic commerce, feeds and multimodal discovery](docs/38-geo-agentic-and-multimodal.md)

### Part V — Unified strategy
- [Where the disciplines share, differ and conflict](docs/21-unified-strategy.md)
- [Cross-platform comparison matrix](docs/42-platform-matrix.md)

### Part VI — Diagnostics
- [Crawl, render, index and eligibility](docs/22-diagnostics-eligibility.md)
- [Ranking, answer and citation failures](docs/23-diagnostics-ranking-and-aeo.md)
- [Technical and business-impact failures](docs/24-diagnostics-technical-and-business.md)

### Parts VII–XV
- [Tools and technology directory](docs/25-tools-directory.md)
- [Experimental research library](docs/26-experiments.md)
- [Case studies](docs/27-case-studies.md)
- [Audit and research templates](docs/28-templates-audit.md) · [AEO/GEO and reporting templates](docs/29-templates-aeo-geo.md)
- [Reasoning frameworks](docs/30-reasoning-frameworks.md)
- [Evaluation tests](docs/31-evaluation-tests.md) · [Evaluation rubric and exercises](docs/32-evaluation-rubric.md)
- [Knowledge maintenance and source registry](docs/33-maintenance-and-sources.md)
- [Dated platform change log](docs/41-platform-change-log.md)
- [KPI library](docs/43-kpi-library.md)
- [Glossary](docs/34-glossary.md)
- [References](docs/35-references.md)

---

## Evidence labels

| Label | Meaning |
|---|---|
| `[CONFIRMED]` | Official documentation or reproducible direct evidence |
| `[STRONG]` | Multiple credible independent sources, consistent |
| `[EXPERIMENTAL]` | Limited testing or early research |
| `[HYPOTHESIS]` | Plausible, not established |
| `[DISPUTED]` | Conflicting evidence |
| `[OUTDATED]` | Previously valid, superseded |

Vendor claims about their own systems are commitments, not independently verified facts. Citation-selection internals are not publicly documented and are labelled as inference.

---

## What is deliberately not claimed

- That any page can be guaranteed to rank, be quoted or be cited.
- That SEO, AEO and GEO are interchangeable.
- That llms.txt improves Google Search visibility (Google states it is not used).
- That specific GEO tactics reliably increase citations in production systems (published evidence is disputed after replication).
- That a single number measures AI visibility.

---

## Maintenance

Primary sources are registered in [docs/33](docs/33-maintenance-and-sources.md) with review cadences, and dated changes are recorded in [docs/41](docs/41-platform-change-log.md). Crawler names, controls and platform behaviour change; the registry records when each claim was verified and what superseded it.

---

## Contributing

Corrections are welcome, especially where a primary source contradicts a claim. Include the documentation URL, the date verified and a quotation of the relevant passage. Do not add claims that cannot be sourced.

## Licence

[MIT](LICENSE) © 2026 thisgmailisminelilfella-dev
