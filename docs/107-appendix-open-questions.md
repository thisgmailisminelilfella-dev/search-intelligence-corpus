# 107. Appendix N: open questions

**Scope.** Questions this corpus cannot answer, with the design that would answer each one. Naming what is unknown is part of the method; a corpus that claims to answer everything is not measuring anything.

## 107.1 Why keep a list of unknowns

Three reasons:

1. A professional working from this corpus should know where the evidence stops.
2. An open question with a design is a research plan; without one it is a complaint.
3. Claims in this field are often repeated without a test. A list of unknowns is a defence against folklore.

## 107.2 Selection and retrieval

**Which passages are selected for a given prompt, and why?** Unknown. The design: a controlled experiment with identical content at two URLs, differing only in structure. Measure citation rate across repeated runs. The confound: the engine may cite only one URL per domain.

**How much does passage order within a page matter?** Unknown. The design: identical passages, two orders, two URL sets, repeated runs.

**Does the number of sources in an answer change citation likelihood?** Unknown. The design: prompts where you are cited and prompts where you are not, holding topic and authority roughly constant. The confound: topic difficulty is not measurable from outside.

## 107.3 Structure and format

**What passage length maximises quotation?** Partly unknown. The design: vary length only, hold everything else, measure quotation rate. The confound: the engine's own answer length changes with the topic.

**Do tables outperform prose for comparison prompts?** Likely, but not established quantitatively. The design: paired pages, one table-first and one prose-first, same facts, same date, repeated prompts.

**Does a question-shaped heading improve extraction?** Unknown. The design: heading variant on the same content, two URL sets, panel measurement.

## 107.4 Entity and provenance

**How much weight do author entities carry?** Unknown. [HYPOTHESIS] The design: pages with and without author entities, matched by topic and age, measure citation rate.

**Does sameAs affect representation accuracy?** Unknown. The design: an entity audit before and after adding sameAs, with a control set of entities left unchanged.

**Do corrections policies influence citation?** Unknown. The design: paired publisher pages, one with a visible corrections policy, one without, matched by beat.

## 107.5 Crawling and controls

**What is the actual effect of blocking answer-time crawlers?** Direction is clear, magnitude is not. The design: per-market or per-section policy changes with matched controls. The confound: the engine may already hold cached copies.

**How long does a content policy take to propagate?** Unmeasured. The design: change robots and observe crawl requests daily for 60 days, recording the last request per bot.

**Do published crawler ranges cover all requests?** Often incomplete. The design: log verification against ranges for 90 days and count unmatched verified requests.

## 107.6 Measurement

**What is the real error rate of automated presence classification?** Vendor-dependent. The design: label 300 captures by hand and compare with the automated result, per engine.

**How correlated are prompts within a topic cluster?** Unknown, and it determines the real noise band. The design: compute within-cluster correlation for a panel with repeated runs.

**What fraction of lost clicks is substitution rather than ranking loss?** Not measurable from aggregate data. The design: matched surfaces with and without answers, tracked over time.

**Can answer-engine visibility be incremented at all?** Plausibly, but no published holdout study exists. [EXPERIMENTAL] The design: matched markets, six months, pre-registered decision rule.

## 107.7 Strategy

**Which investment order produces the best return?** Unknown and context-dependent. The design: programme-level comparisons are almost impossible; prefer within-site sequencing with controls.

**Does brand equity reduce citation effort?** Plausible. [HYPOTHESIS] The design: prompts naming established and unknown brands in the same category, citation rate measured.

## 107.8 How to investigate an open question

1. Write the claim as falsifiable: what observation would count against it.
2. Choose the smallest design that could detect the effect you care about.
3. Pre-register the decision rule before running.
4. Use a control, even a weak one.
5. Record the result and publish the negative ones.

## 107.9 Diagnostic table

| Situation | Wrong response | Right response |
|---|---|---|
| Question cannot be answered | Assert an answer | Name the gap and the design |
| A paper claims a large effect | Repeat the number | Ask about replication |
| A vendor publishes a score | Use it as measurement | Ask for the method |
| A test shows nothing | Bury the result | Publish the null result |
