# 85. Vertical playbook: education, nonprofit and public sector

**Scope.** Institutions in this group share three constraints: small budgets, legal obligations to publish, and content produced by many people with no marketing role. This chapter turns those constraints into a plan.

## 85.1 The demand shape

| Property | Institutions | Consequence |
|---|---|---|
| Budget | Small or none | Template-level fixes beat new content |
| Seasonality | Sharp and date-driven | Deadlines dominate demand |
| Obligation | Some pages must exist and be findable | Publication is a duty, not a campaign |
| Authorship | Distributed across departments | Consistency needs a standard |
| Audience | People in need, often urgent | Clarity is an accessibility issue |
| Measurement | Applications, enrolments, service completion | Traffic is a poor proxy |

## 85.2 Course, programme and service pages

A course page has to answer the questions a person asks in order: what is it, who is it for, what does it cost, when does it run, how do I apply, what happens next.

| Field | Why it matters | Structured data |
|---|---|---|
| Title and level | Matching to the searcher | Course name, description |
| Dates and duration | Seasonality dominates | Course instance dates |
| Eligibility | Filters out wrong applicants | Prerequisites in text |
| Cost and funding | The deciding factor for many | Offer where a price exists |
| Location and mode | Commuting and remote | Place and course mode |
| Application route | The conversion step | Linked from every page |

Structured data for courses and events is unusually valuable here because the demand is date-driven and the surface is specific. [CONFIRMED: search engines document Course and Event structured data with required properties]

## 85.3 Documents and PDF estates

Public institutions accumulate PDFs: policies, minutes, reports, forms. Three rules:

1. Every PDF that carries demand gets an HTML summary page that links to it, so the content is usable on a phone.
2. PDFs must have real titles in metadata, not scanner defaults.
3. Old versions are archived, not deleted silently; a superseded policy links to its replacement.

A PDF estate with no summaries is invisible to many readers and unhelpful to answer systems that cannot extract a scanned document.

## 85.4 Accessibility as a search advantage

Accessibility requirements and search requirements overlap: semantic headings, real link text, transcripts, captions, alt text that describes function, and forms with labels.

What to do first:

- One H1 per page and a logical heading order.
- Captions and transcripts for every video, which also make the content extractable.
- Real text instead of text inside images, which is both an accessibility and an extraction issue.
- Descriptive link text instead of click here, which is both a usability and a context signal.

[STRONG: accessible structure improves machine readability; the overlap is mechanical, not a ranking claim]

## 85.5 Plain language

Plain language is the highest-yield content change in this sector. It reduces support load and makes pages extractable.

Rules: short sentences, one idea per paragraph, the answer before the background, defined terms, and a summary at the top of a long policy.

## 85.6 Deadlines and events

| Content | Failure | Fix |
|---|---|---|
| Application deadlines | Date only in a PDF | Date on the page, in structured data, in the calendar |
| Event listings | Past events still promoted | Archive with clear dates |
| Service changes | Announced in a PDF | Announcement page linked from the service page |
| Closures | Not published anywhere findable | Status page plus notice |

## 85.7 Procurement and constraints

- Template fixes usually need a supplier change request, so batch them into one request with evidence.
- Accessibility and search fixes often share a supplier ticket; combine them to justify the cost.
- Measure before the request: index coverage, render parity, page speed and the PDF estate.

## 85.8 Measurement

- Applications started and completed, per programme, with the source page.
- Service completion rate for transactional services.
- Share of pages that meet the plain-language standard.
- Support contacts per published page, which measures clarity.

## 85.9 A worked example

Illustrative, invented: a college with 1,400 course pages, of which 300 had dates only in a PDF and no structured data. Adding dates to the pages and to Course structured data, plus an HTML summary for each of the 60 most-used policy PDFs, raised applications from organic by a fifth in one cycle, measured against the previous cycle.

The numbers are placeholders. The mechanism is the point: dates and summaries converted existing demand.

## 85.10 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Course pages rank, applications do not follow | Dates or cost missing | Page fields |
| Policies invisible | PDF only | Summary pages |
| Event pages appear after the event | No date handling | Archive rule |
| Support load high on one service | Plain-language failure | Read the page aloud |
| Template fix never shipped | No evidence in the request | Measure before asking |
