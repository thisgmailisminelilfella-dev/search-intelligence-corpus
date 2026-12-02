# Part IV — GEO (supplement)

## Agentic interfaces, product data and multimodal discovery

---

## 27.1 Agentic commerce: what changes

An agentic interface does not read a page and summarise it. It performs a task: compare options, check availability, fill a basket, or complete a booking. That changes the requirements from *readable* to *machine-operable*.

| Requirement | Why it matters |
|---|---|
| Structured product data | Agents need attributes, not prose |
| Accurate availability | Agents act on stock status |
| Explicit pricing and fees | Agents compare numerically |
| Clear shipping and returns | Agents evaluate total cost |
| Machine-readable policies | Agents check constraints |
| Stable identifiers (SKU, GTIN) | Agents deduplicate offers |
| Accessible endpoints or feeds | Agents cannot render complex UI reliably |

`[HYPOTHESIS]` that specific feed formats will dominate; `[CONFIRMED]` that structured product data is required by platforms that already surface shopping results.

### 27.1.1 A minimum product data standard

1. Stable product identifier and variant identifiers.
2. Title with the distinguishing attributes.
3. Price, currency, tax treatment.
4. Availability and handling time.
5. Shipping options and costs.
6. Return policy summary.
7. Structured specifications.
8. Primary image with descriptive alt text.
9. `Product` and `Offer` markup matching the page.

This is not speculative; it is the same data quality that shopping surfaces have required for years, now applied to a new interface.

---

## 27.2 APIs and feeds as visibility channels

A page is not the only surface. For machine-mediated discovery:

- **Product feeds** for shopping and agentic commerce.
- **Public APIs** with documentation for integrations and agents.
- **Datasets** published with schemas and licences.
- **Sitemaps** and IndexNow for discovery.
- **llms.txt** for documentation navigation `[HYPOTHESIS]`.

A catalogue available only through a JavaScript UI is invisible to agents that cannot render it. Exposing a documented feed is a GEO intervention with a clear mechanism.

---

## 27.3 Multimodal discovery

| Asset | Machine-readable requirements |
|---|---|
| Images | Descriptive filenames, alt text, captions, structured data, OCR-friendly text |
| Video | Transcript, chapters, `VideoObject` markup, descriptive title |
| Audio | Transcript, episode metadata, chapter markers |
| Documents | Extractable text, headings, metadata, stable URLs |
| Slides | Text in HTML rather than images, speaker notes |

Generated answers increasingly include images and video. A video with a transcript and chapters can be retrieved for questions its spoken content answers; the same video without a transcript cannot.

---

## 27.4 Emerging interfaces: what to watch

Watch, but do not over-invest before evidence:

1. In-answer transactions and checkout.
2. Agent-to-agent protocols for product discovery.
3. Assistant integrations inside productivity tools.
4. Voice interfaces with longer context.
5. Local assistants with place data.

For each, ask the same questions: which index does it use, what is documented, what can a publisher control, and what can be measured? If the answer is "nothing documented and nothing measurable", the correct posture is monitoring, not a strategy.

---

## 27.5 A decision rule for new surfaces

Adopt a new optimisation surface when all four are true:

1. Your audience uses it in material numbers.
2. It retrieves from a source you can influence.
3. The influence is technically feasible on your stack.
4. The effect is measurable, even approximately.

If one is false, monitor instead. This prevents the pattern of chasing every announcement with a new "optimisation service" that cannot be evaluated.

---

## 27.6 Prompt and agent readiness checklist

- [ ] Primary content available without JavaScript
- [ ] Stable, descriptive URLs
- [ ] Machine-readable product and organisation data
- [ ] Public documentation for APIs
- [ ] Crawler access decided per bot
- [ ] Consistent entity naming and identifiers
- [ ] Facts current and dated
- [ ] Contact and policy information explicit
