# 97. Appendix D: templates and record formats

**Scope.** The forms referenced across the corpus, written as skeletons so they can be copied. Each template is short on purpose: a form that takes an hour is not filled in.

## 97.1 The content brief

```markdown
# Brief: [target question]
Owner: / Reviewer: / Date:
Intent class: definition | comparison | procedure | problem | commercial
Answer (1-2 sentences):
Evidence (source, date, method):
Audience and what they already know:
Structure (headings in order):
Internal links (3-5 targets):
Acceptance (what a reader can do afterwards):
Non-goals (what this page does not cover):
```

The acceptance line is the test. A brief without it produces a draft that cannot be rejected except on taste.

## 97.2 The refresh brief

```markdown
# Refresh: [URL]
Before record: queries, impressions, clicks, presence (date captured):
Change planned (one change):
Why the page is failing (stage):
Evidence to add or update:
Structure to keep (headings that earn snippets):
Success test and decision rule:
Review date:
```

A refresh without the before record cannot be evaluated, and should not be approved.

## 97.3 The monthly report

```markdown
# Report: [month]
Headline (one sentence: what changed, does it matter):
Outcome (3 numbers, each with comparison and method):
Diagnosis (stage that moved, why):
Decision required / owner / date:
Uncertainty (what the evidence cannot show):
Panel version and run dates:
Changes shipped this month (with dates):
```

## 97.4 The panel record

```markdown
Panel version: / Date frozen: / Owner:
Region: / Language: / Engines:
Prompts: (count) / Runs per prompt: (3)
Changelog: added (n), retired (n), reasons:
Capture location: (store path)
```

## 97.5 The change log entry

```markdown
# Change: [short name]
Date shipped: / Owner:
What changed (template or page set):
Expected effect (metric, direction, size):
Measurement (panel version, control set, dates):
Result (date measured, outcome):
Reverted? (yes/no, reason):
```

The result line is written weeks later. A log that is only written at ship time is a diary, not a record.

## 97.6 The decision record

```markdown
# Decision: [name]
Date: / Accountable:
Context and evidence:
Options considered (and why rejected):
Decision (one sentence):
Expected effect and how measured:
Review date: / Dissent recorded:
```

## 97.7 The experiment pre-registration

```markdown
# Test: [claim in one sentence]
Change (exactly which URLs):
Expected effect (prompts, direction, size):
Measurement (panel version, engines, runs, dates):
Control (pages or prompts not changed):
Decision rule (keep if / revert if):
Known confounds (releases, season, platform):
Pre-registered by / date:
```

The decision rule is written before the result. Without it, the interpretation is chosen afterwards.

## 97.8 The post-incident review

```markdown
# Incident: [class]
Observed (date, time, first signal):
Impact (sections, traffic, revenue):
Timeline (checks, findings, actions, dates):
Class established (technical | index | ranking | surface):
What worked / what wasted time:
Control that would have caught it earlier:
Review owner / date:
```

## 97.9 The template register row

| Field | Example |
|---|---|
| Template | Category page |
| URL pattern | `/c/{category}` |
| URL count | 4,200 |
| Intended index state | Indexed |
| Canonical rule | Self |
| Structured data | CollectionPage, ItemList, BreadcrumbList |
| Owner | Engineering |
| Last reviewed | 1 December 2026 |

## 97.10 The location record

| Field | Notes |
|---|---|
| Legal and trading name | Match the registry |
| Address | One canonical format |
| Phone | The number that is answered |
| Hours | Including holiday exceptions |
| Services at this location | Not the national list |
| Owner | Local accountability |
| Listing status | Claimed and verified |
| Last audited | Date and auditor |

## 97.11 How these fit together

1. The brief starts the work.
2. The change log entry records what shipped and later what happened.
3. The decision record captures the rule behind a template change.
4. The pre-registration governs any test of an answer-surface claim.
5. The post-incident review closes a failure.

A programme with all five produces institutional memory. A programme with none restarts every year.
