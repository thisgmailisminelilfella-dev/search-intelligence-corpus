# 98. Appendix E: vendor evaluation scorecard

**Scope.** Tool vendors make claims that are hard to test. This chapter is a scorecard and a set of questions that turn a sales conversation into evidence.

## 98.1 What you are buying

| Buy | Not buying |
|---|---|
| Data you cannot collect yourself | A guarantee of visibility |
| A repeatable measurement | A ranking mechanism |
| Automation of a defined ritual | A strategy |
| Coverage of surfaces you cannot sample | Certainty about selection |

The distinction matters because the second column is what is usually promised. A vendor that sells the first column is useful even if it is imperfect; a vendor that sells the second cannot be evaluated.

## 98.2 The scorecard

| Criterion | Weight | What evidence earns full marks |
|---|---|---|
| Method transparency | 20 | Published definition of every metric |
| Reproducibility | 15 | Exported raw data, re-runnable |
| Coverage of your surfaces | 15 | Prompts and engines you actually need |
| Data ownership and export | 10 | Full export at any time, in a usable format |
| Freshness and update cadence | 10 | Known crawl or run frequency |
| Stability of methodology | 10 | Versioned metrics and a changelog |
| Cost against budget | 10 | Priced per unit that matches use |
| Support and expertise | 5 | Named people who can diagnose |
| Security and privacy | 5 | Data handling documented and auditable |

Score each from 0 to 5, multiply by weight, and total out of 500. A vendor below 300 on method transparency and reproducibility should not be bought for measurement, whatever the other scores.

## 98.3 The questions

1. Show me the definition of every metric in the dashboard, in one page.
2. Can I export every raw observation, not only the scores?
3. What happens to history when your methodology changes?
4. Which engines, regions and prompt types do you cover, and which do you not?
5. How often is each data source refreshed, and when was it last refreshed?
6. What is your sampling frame for a panel, and can I supply my own?
7. How do you handle an engine changing its interface?
8. What is the known error rate of your classification, and how was it measured?
9. Who owns the data I upload, and what happens if I leave?
10. Which claims in your marketing are measurements, and which are estimates?

A vendor who answers all ten in writing is worth a trial. A vendor who answers none is a subscription.

## 98.4 Vendor claims and the tests

| Claim | Test | Likely outcome |
|---|---|---|
| We measure AI visibility | Ask for the definition and the sample | Often a score without a stated method |
| We track citations | Check three prompts yourself | Frequently accurate but partial |
| We predict rankings | No test exists | Treat as marketing |
| We guarantee placements | No test exists | Do not buy |
| We recover lost traffic | Ask for the mechanism | Recovery claims are not testable at purchase |
| We use proprietary AI scores | Ask for validation | A composite with no external meaning |

## 98.5 The trial

Run the trial on your own data, not a demo account.

1. Give the vendor the same 30 prompts you have captured manually.
2. Compare their output with yours, prompt by prompt.
3. Ask them to explain the three largest differences.
4. Check the export: is it complete, and is it usable without the vendor?
5. Ask one question the vendor cannot answer, and see how they respond.

## 98.6 Contract terms that matter

| Term | Why |
|---|---|
| Data export clause | Prevents lock-in |
| Methodology change notice | Protects the series |
| Price per unit of use | Prevents cost surprises |
| Data deletion on exit | Privacy obligation |
| Sub-processor list | Compliance review |
| Termination notice | Prevents auto-renewal traps |

## 98.7 A worked evaluation

Illustrative, invented: two vendors were evaluated. Vendor A scored 380 and Vendor B scored 240. Vendor B had better dashboards and a lower price. Vendor A published metric definitions, allowed full export and versioned its methodology; Vendor B refused to define its score. The programme bought Vendor A for measurement and used its free tier for surface observation, and kept a manual panel as the reference.

## 98.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Scores disputed internally | Method not published | Metric definitions |
| Cannot reproduce a vendor number | No raw export | Export clause |
| Cost rising faster than use | Pricing per seat, not per unit | Contract unit |
| History broken after an update | Methodology changed silently | Changelog |
| Tool abandoned after a year | No artefact depended on it | Decision record |
