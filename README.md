<div align="center">

# Search Intelligence Corpus

**A professional knowledge system for SEO, AEO and GEO**

<sub>Edition 1.0 · December 2026 · MIT · 68 documents</sub>

</div>

---

A structured operating manual for search visibility across **classical search**, **answer engines** and **generative engines** — written to be reasoned with, not merely quoted.

It works two ways: **for people**, as mechanisms, diagnostics, procedures, templates and audits; **for AI systems**, as a [`SKILL.md`](SKILL.md) skill with evidence labels and explicit uncertainty.

> **Scope note.** This corpus covers SEO, AEO and GEO. It does not claim to make a reader omniscient, and it does not guarantee visibility in any engine. Where evidence is thin, the text says so.

---

## Start here

| I want to… | Open |
|---|---|
| Load this as an AI skill | [`SKILL.md`](SKILL.md) |
| Read scope and evidence labels | [`docs/00`](docs/00-front-matter.md) |
| Understand the machinery | [`docs/01`](docs/01-foundations.md) |
| Diagnose a problem | [`docs/22`](docs/22-diagnostics-eligibility.md) · [`docs/62`](docs/62-diagnostic-case-bank.md) |
| Build a unified strategy | [`docs/21`](docs/21-unified-strategy.md) · [`docs/61`](docs/61-unified-roadmap-templates.md) |
| Compare platforms | [`docs/42`](docs/42-platform-matrix.md) |
| Work on international sites | [`docs/44`](docs/44-international-and-hreflang.md) |
| Work on commerce | [`docs/46`](docs/46-ecommerce-facets-and-crawl-control.md) |
| Do a migration | [`docs/49`](docs/49-site-migrations.md) |
| Improve Core Web Vitals | [`docs/50`](docs/50-core-web-vitals-field-programme.md) |
| Improve answer visibility | [`docs/52`](docs/52-answer-first-writing.md) |
| Measure AI visibility | [`docs/59`](docs/59-monitoring-ai-visibility.md) |
| Choose metrics | [`docs/43`](docs/43-kpi-library.md) |
| Avoid statistical mistakes | [`docs/63`](docs/63-statistics-for-practitioners.md) |

**Full contents:** [`docs/INDEX.md`](docs/INDEX.md) — every chapter with a one-line description.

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
- That specific GEO tactics reliably increase citations in production systems (published evidence is disputed after replication).
- That a single number measures AI visibility.

---

## Maintenance

Primary sources are registered in [docs/33](docs/33-maintenance-and-sources.md) with review cadences; dated changes are recorded in [docs/41](docs/41-platform-change-log.md). Crawler names, controls and platform behaviour change, so the registry records when each claim was verified and what superseded it.

## Contributing

Corrections are welcome, especially where a primary source contradicts a claim. Include the documentation URL, the date verified and a quotation of the relevant passage. Do not add claims that cannot be sourced.

## Licence

[MIT](LICENSE) © 2026 thisgmailisminelilfella-dev
