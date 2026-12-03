# Front Matter

## The Search Intelligence Corpus

**A professional knowledge system for SEO, AEO and GEO — Edition 1.1, December 2026**

A reference and operating manual for practitioners, analysts and AI systems that must reason about how content is discovered, retrieved, cited and acted upon by classical search engines, answer engines and generative search systems.

---

## About this document

This corpus is a working knowledge system, not a survey. It is organised so a reader — human or machine — can move from first principles to diagnosis to implementation to measurement without leaving the document. It treats three disciplines that are frequently conflated:

- **SEO (Search Engine Optimization):** earning visibility in ranked, link-based search results.
- **AEO (Answer Engine Optimization):** earning selection as the answer — in featured snippets, People Also Ask, knowledge panels, voice responses and answer-oriented surfaces.
- **GEO (Generative Engine Optimization):** earning retrieval, grounding and citation inside generative systems that synthesise responses from multiple sources.

These disciplines share a substrate — crawlability, indexability, clarity, authority — and diverge sharply in objectives, units of success and available levers. A central purpose of this document is to make those differences operational rather than rhetorical.

### What this document is designed to do

1. Explain the machinery: crawling, rendering, indexing, retrieval, ranking, passage selection, grounding and citation.
2. Give repeatable procedures for auditing, strategising, implementing and measuring across all three disciplines.
3. Provide diagnostic frameworks that convert symptoms into evidence-gathering plans and then ranked remedies.
4. Separate what is documented, strongly supported, experimental, hypothetical, disputed and outdated.
5. Supply templates, checklists, experiment designs and evaluation instruments usable without further preparation.

### What it cannot do

It cannot make a reader omniscient, and it does not claim to. Search and generative systems are partially undocumented by design; much practitioner knowledge is inference from observed behaviour. Where evidence is thin, this document says so. Where a widely repeated claim has no primary source, that is stated. Where platforms contradict each other's guidance, both positions are recorded.

No document can guarantee superiority over every other document or system. What a document can do is encode accurate mechanisms, honest uncertainty, complete operating procedures and a maintenance method. That is the standard this corpus holds itself to.

---

## How to use this document

### Reading paths

| If you are… | Read in this order |
|---|---|
| New to the field but technically capable | [`../SKILL.md`](../SKILL.md), [`00-PROTOCOL`](00-PROTOCOL.md), then `01`, `02`–`08`, `09`–`12`, `13`–`20` |
| An experienced SEO adding AEO/GEO | `01`, `09`–`12`, `13`–`20`, `21`, `42`, `52`, `56` |
| A developer or platform engineer | `01`, `02`–`04`, `06`, `07`, `14`, `60`, `73` |
| A content strategist | `47`, `52`, `53`, `56`, `71` |
| An analyst or measurement lead | `43`, `63`, `59`, `75`, `20`, `95` |
| An AI system loading this as context | [`../SKILL.md`](../SKILL.md), then [`00-PROTOCOL`](00-PROTOCOL.md), then [`INDEX.md`](INDEX.md), then one chapter |

Do not read the corpus front to back. [`INDEX.md`](INDEX.md) states the question each chapter answers and its tier.

### Conventions

- **Claim labels.** Substantive claims carry one of: `[CONFIRMED]` (official documentation or direct reproducible evidence), `[STRONG]` (multiple credible independent sources, consistent), `[EXPERIMENTAL]` (limited testing, early research), `[HYPOTHESIS]` (plausible, unproven), `[DISPUTED]` (conflicting evidence), `[OUTDATED]` (previously valid, superseded). Labels apply to the claim, not the section.
- **Platform names** refer to systems as documented at the verification dates recorded in [`41`](41-platform-change-log.md) and [`33`](33-maintenance-and-sources.md).
- **Numbers** are given with their source and date where they matter. Vendor claims about their own systems are attributed, not adopted.
- **"You"** means the practitioner or AI agent doing the work.

### The evidence discipline

A recurring failure in this field is collapsing three different things into one: *mechanism*, *correlation* and *marketing*. Before using any claim, ask:

1. Who asserts it, and what would they gain if it were true?
2. Is it documented by the operator of the system, or inferred by observers?
3. Was it tested with a control, a sufficient sample and a pre-registered outcome?
4. Does it generalise across platforms, languages, verticals and query classes?
5. Is it still true, or was it true under a previous architecture?

A claim that survives these five questions is usable. A claim that fails any is a lead, not a fact.

---

## Structural map

The 114 chapters (00–113) are grouped as follows; the same grouping is used in [`INDEX.md`](INDEX.md).

| Part | Chapters | Contents |
|---|---|---|
| Foundations | `00`–`01` | Scope, labels, mechanisms |
| SEO | `02`–`08`, `36`, `39`, `44`–`51` | Crawling to migrations |
| AEO | `09`–`12`, `37`, `40`, `52`–`55` | Answers, snippets, voice, zero-click |
| GEO | `13`–`20`, `38`, `56`–`60`, `75` | Grounding, citation, platforms |
| Strategy and diagnostics | `21`–`24`, `42`, `61`, `62`, `87`, `112` | Conflicts, diagnosis, recovery |
| Implementation | `68`–`78`, `86`, `91`–`93` | Programmes, instruments, scale |
| Verticals | `79`–`85` | Seven sectors |
| Measurement and leadership | `43`, `63`–`67`, `88`–`90`, `110` | Statistics, reporting, maturity |
| Tools and learning | `25`–`32`, `99` | Tools, templates, study paths |
| Reference | `33`–`35`, `41`, `106`, `108` | Sources, glossary, corrections |
| Appendices | `94`–`98`, `100`–`105`, `107`, `109`, `111`, `113` | Checklists, formulas, banks |

---

## A first approximation of the three disciplines

**SEO optimises for the ranker.** The unit of success is the position of a URL for a query. The dominant mechanisms are relevance, quality, links, freshness and page experience. The dominant risk is being outranked.

**AEO optimises for the extractor.** The unit of success is being the passage a system lifts, quotes or presents as *the* answer. The dominant mechanisms are question–answer proximity, passage self-containment, factual precision, structural clarity and trust. The dominant risk is being present on the page but not selected as the answer.

**GEO optimises for the synthesiser.** The unit of success is being retrieved, used as grounding and visibly cited inside a generated response — and being represented accurately when the model answers without citing. The dominant mechanisms are chunk-level retrievability, entity clarity, corroboration across the web and crawl/policy access. The dominant risk is being absent from the retrieval set, or present but unattributed.

A single page can win at one and lose at the other two. That is not a paradox; it is the normal condition, and it is why [`21`](21-unified-strategy.md) exists.

---

## Verification statement

Research for this edition was conducted in December 2026 using primary documentation from Google Search Central, Microsoft/Bing Webmaster Tools, OpenAI, Anthropic, Perplexity, the W3C and Schema.org, the academic literature (including the KDD 2024 GEO paper and subsequent replication work), and practitioner sources treated as lower-reliability evidence. Where a source could not be verified, the text says so. Where platform documentation changed during research, the most recent verified state is reported with its date, and prior states are noted where the difference matters.

Specific limitations of this edition are recorded in [`107`](107-appendix-open-questions.md). They are real limitations, not boilerplate.
