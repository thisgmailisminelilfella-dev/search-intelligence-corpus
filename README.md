<div align="center">

# Search Intelligence Corpus

**A working knowledge system for SEO, AEO and GEO**

<sub>Edition 1.1 · December 2026 · MIT · 114 chapters</sub>

</div>

---

A structured operating manual for visibility across **classical search**, **answer engines** and **generative engines**.

It is built in two layers:

| Layer | Files | Purpose |
|---|---|---|
| **Fast path** | [`SKILL.md`](SKILL.md) | Answer most tasks without opening the library: task classification, answer contract, constants, output shapes, loading budget |
| **Operating protocol** | [`docs/00-PROTOCOL`](docs/00-PROTOCOL.md) | The working procedure: task loop, decision trees, full templates, budget, quality gates |
| **Reference** | [`docs/INDEX.md`](docs/INDEX.md) | The tiered map of 114 chapters, each with the question it answers |

> **Scope note.** This corpus covers SEO, AEO and GEO and the programme, team and governance work around them. It does not guarantee visibility in any engine. Where evidence is thin, the text says so.

---

## Start here

| I want to… | Open |
|---|---|
| Use this as an AI skill | [`SKILL.md`](SKILL.md) |
| Follow the working procedure | [`docs/00-PROTOCOL`](docs/00-PROTOCOL.md) |
| Understand the machinery | [`docs/01`](docs/01-foundations.md) |
| Diagnose a problem | [`docs/22`](docs/22-diagnostics-eligibility.md) · [`docs/23`](docs/23-diagnostics-ranking-and-aeo.md) · [`docs/112`](docs/112-appendix-writing-a-diagnosis.md) |
| Start a programme | [`docs/68`](docs/68-programme-setup-first-90-days.md) |
| Run an audit | [`docs/94`](docs/94-appendix-audit-checklists.md) |
| Build a unified strategy | [`docs/21`](docs/21-unified-strategy.md) · [`docs/61`](docs/61-unified-roadmap-templates.md) |
| Measure AI visibility | [`docs/59`](docs/59-monitoring-ai-visibility.md) · [`docs/75`](docs/75-ai-visibility-measurement-pipeline.md) |
| Check a statistical claim | [`docs/63`](docs/63-statistics-for-practitioners.md) · [`docs/95`](docs/95-appendix-definitions-and-formulas.md) |
| Report to executives | [`docs/88`](docs/88-executive-and-board-reporting.md) |
| Find every chapter | [`docs/INDEX.md`](docs/INDEX.md) |

---

## The three disciplines

| | SEO | AEO | GEO |
|---|---|---|---|
| **Unit of success** | Ranked URL | Extracted answer | Cited or accurately represented source |
| **Consumer** | Human scanning results | Human or assistant wanting one answer | Human reading a synthesis |
| **Mechanism** | Retrieval and ranking | Passage extraction | Retrieval, reranking, grounding, generation |
| **Main risk** | Being outranked | Present but not selected | Absent or misrepresented |
| **Main measurement** | Rankings, clicks, conversions | Feature ownership, zero-click share | Citations, accuracy, referrals |

They share crawl, index, rendering, structure and trust. They diverge at retrieval, selection and presentation. [`docs/21`](docs/21-unified-strategy.md) resolves the conflicts.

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
- That specific GEO tactics reliably increase citations (published evidence is disputed after replication).
- That a single number measures AI visibility.
- That recovery after an incident can be given a date from outside.

---

## Maintenance

Primary sources are registered in [`docs/33`](docs/33-maintenance-and-sources.md) with review cadences; dated platform changes are recorded in [`docs/41`](docs/41-platform-change-log.md), and superseded claims in [`docs/106`](docs/106-appendix-corrections-log.md). New chapters follow [`docs/108`](docs/108-appendix-extension-standard.md).

## Contributing

Corrections are welcome, especially where a primary source contradicts a claim. Include the documentation URL, the date verified and a quotation of the relevant passage. Do not add claims that cannot be sourced, and do not add case studies that were not measured.

## Licence

[MIT](LICENSE) © 2026 thisgmailisminelilfella-dev
