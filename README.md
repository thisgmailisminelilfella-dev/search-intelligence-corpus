<div align="center">

# Search Intelligence Corpus

**A professional knowledge system for SEO, AEO and GEO**

<sub>Edition 1.1 · December 2026 · MIT · 114 chapters</sub>

</div>

---

A structured operating manual for search visibility across **classical search**, **answer engines** and **generative engines** — written to be reasoned with, not merely quoted.

It works two ways: **for people**, as mechanisms, diagnostics, procedures, templates, checklists and audits; **for AI systems**, as a [`SKILL.md`](SKILL.md) skill with evidence labels and explicit uncertainty.

> **Scope note.** This corpus covers SEO, AEO and GEO, plus the programme, team and governance work around them. It does not claim to make a reader omniscient, and it does not guarantee visibility in any engine. Where evidence is thin, the text says so.

---

## Start here

| I want to… | Open |
|---|---|
| Load this as an AI skill | [`SKILL.md`](SKILL.md) |
| Read scope and evidence labels | [`docs/00`](docs/00-front-matter.md) |
| Understand the machinery | [`docs/01`](docs/01-foundations.md) |
| Diagnose a problem | [`docs/22`](docs/22-diagnostics-eligibility.md) · [`docs/62`](docs/62-diagnostic-case-bank.md) · [`docs/112`](docs/112-appendix-writing-a-diagnosis.md) |
| Start a programme | [`docs/68`](docs/68-programme-setup-first-90-days.md) |
| Build the instruments | [`docs/69`](docs/69-building-the-audit-instrument-pack.md) |
| Run an audit | [`docs/94`](docs/94-appendix-audit-checklists.md) |
| Build a unified strategy | [`docs/21`](docs/21-unified-strategy.md) · [`docs/61`](docs/61-unified-roadmap-templates.md) |
| Compare platforms | [`docs/42`](docs/42-platform-matrix.md) |
| Choose a vertical playbook | [`docs/79`](docs/79-vertical-b2b-saas.md)–[`docs/85`](docs/85-vertical-education-nonprofit-public-sector.md) |
| Work on international sites | [`docs/44`](docs/44-international-and-hreflang.md) · [`docs/92`](docs/92-international-operations.md) |
| Work on commerce | [`docs/46`](docs/46-ecommerce-facets-and-crawl-control.md) · [`docs/80`](docs/80-vertical-ecommerce-retail.md) |
| Do a migration | [`docs/49`](docs/49-site-migrations.md) |
| Improve Core Web Vitals | [`docs/50`](docs/50-core-web-vitals-field-programme.md) |
| Improve answer visibility | [`docs/52`](docs/52-answer-first-writing.md) |
| Measure AI visibility | [`docs/59`](docs/59-monitoring-ai-visibility.md) · [`docs/75`](docs/75-ai-visibility-measurement-pipeline.md) |
| Choose metrics | [`docs/43`](docs/43-kpi-library.md) · [`docs/95`](docs/95-appendix-definitions-and-formulas.md) |
| Avoid statistical mistakes | [`docs/63`](docs/63-statistics-for-practitioners.md) |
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

## Structure

| Part | Chapters | Contents |
|---|---|---|
| Foundations | `00`–`01` | Scope, labels, mechanisms |
| SEO | `02`–`08`, `36`, `39`, `44`–`51` | Crawling to migrations |
| AEO | `09`–`12`, `37`, `40`, `52`–`55` | Answers, snippets, voice, zero-click |
| GEO | `13`–`20`, `38`, `56`–`60`, `75` | Grounding, citation, panels |
| Strategy and diagnostics | `21`–`24`, `42`, `61`–`62`, `87`, `112` | Conflicts, diagnosis, recovery |
| Implementation | `68`–`78`, `86`, `91`–`93` | Programmes, instruments, scale |
| Verticals | `79`–`85` | Seven sectors |
| Measurement and leadership | `43`, `63`–`67`, `88`–`90`, `110` | Statistics, reporting, maturity |
| Tools and learning | `25`–`32`, `99` | Tools, templates, study paths |
| Reference | `33`–`35`, `41`, `106`, `108` | Sources, glossary, corrections |
| Appendices | `94`–`98`, `100`–`105`, `107`, `109`, `111`, `113` | Checklists, formulas, banks |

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
- That recovery after an incident can be given a date from outside.

---

## Maintenance

Primary sources are registered in [`docs/33`](docs/33-maintenance-and-sources.md) with review cadences; dated platform changes are recorded in [`docs/41`](docs/41-platform-change-log.md), and superseded claims in [`docs/106`](docs/106-appendix-corrections-log.md). New chapters follow [`docs/108`](docs/108-appendix-extension-standard.md).

## Contributing

Corrections are welcome, especially where a primary source contradicts a claim. Include the documentation URL, the date verified and a quotation of the relevant passage. Do not add claims that cannot be sourced, and do not add case studies that were not measured.

## Licence

[MIT](LICENSE) © 2026 thisgmailisminelilfella-dev
