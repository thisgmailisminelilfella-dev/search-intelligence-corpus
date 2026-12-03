# 50. Core Web Vitals: a field-data programme

**Scope.** Core Web Vitals are field metrics, not lab scores. This chapter covers the documented thresholds, why interaction latency replaced the old first-input metric, and how to run a programme that compounds rather than a one-off audit.

## 50.1 The documented thresholds

Measured at the 75th percentile of real page loads, split by mobile and desktop:

| Metric | Good | Needs improvement | Poor |
|---|---|---|---|
| LCP | up to 2.5 s | 2.5 to 4.0 s | above 4.0 s |
| INP | up to 200 ms | 200 to 500 ms | above 500 ms |
| CLS | up to 0.1 | 0.1 to 0.25 | above 0.25 |

[CONFIRMED: web.dev Core Web Vitals thresholds, current as of 2026]

FID was retired and replaced by INP; support for FID ended in September 2024. [CONFIRMED: web.dev, Google Search Central announcements]

## 50.2 Field versus lab

- Field data (CrUX, the Search Console report, your own Real User Monitoring) measures real sessions and real devices. It is the metric that matters.
- Lab data (Lighthouse) measures one synthetic load in one environment. It is for diagnosis, not judgement.
- Lab and field disagree routinely: a fast Lighthouse score can coexist with poor field LCP on mid-range mobile devices.

Rule: never report a Core Web Vitals improvement from lab data alone. [STRONG]

## 50.3 Why page groups matter

The Search Console report groups URLs by template similarity. Optimising one page is almost never the fix; the fix is at template level.

Procedure:

1. Export the report and group by URL pattern.
2. Rank groups by sessions, not by URL count. A weak group with 80 percent of traffic outranks a bad group with 2 percent.
3. Pick two templates per cycle. Fixing ten templates at once produces no attributable result.
4. Assign a metric owner per template, with the specific element to change.

## 50.4 LCP engineering

The LCP element is usually an image or a text block. Fix in this order:

1. Identify the actual LCP element per template with field data, not guesses.
2. Remove render-blocking resources that delay discovery of that element.
3. Serve the image in an efficient format at the right size, with fetchpriority set appropriately.
4. Preload the LCP resource only when it is genuinely the LCP resource; unnecessary preloads compete for bandwidth.
5. Reduce server response time for the HTML document; TTFB is a direct input to LCP.
6. Defer non-critical JavaScript and third-party scripts.

## 50.5 INP engineering

INP measures the latency of interactions across the whole visit, not just the first.

Common causes and remedies:

| Cause | Remedy |
|---|---|
| Long tasks on the main thread | Break work into smaller chunks, yield to the browser |
| Heavy event handlers | Debounce, defer non-visual work, move to a worker |
| Third-party scripts | Load after interaction, remove unused tags |
| Large DOM updates | Virtualise long lists, batch DOM writes |
| Hydration cost | Reduce client-side JavaScript, server-render where possible |

Diagnose with the Interaction to Next Paint breakdown in field tooling, then reproduce in a performance profile. Do not optimise by intuition.

## 50.6 CLS engineering

- Reserve space for images and embeds with explicit dimensions.
- Avoid injecting content above existing content after render.
- Use font-display swap with matched fallback metrics to reduce shift on font swap.
- Animate with transform and opacity, not with layout properties.

## 50.7 Running the programme

Quarterly cycle:

1. Read field data for the prior 28 days.
2. Choose two templates by traffic.
3. Fix the largest contributing cause per template.
4. Verify with field data after 28 days; lab data is not verification.
5. Record the change, the template, the metric and the result.

Do not promise ranking gains from Core Web Vitals. They are a documented page-experience signal; the ranking effect is context-dependent and often small relative to relevance. [STRONG: Google describes page experience as a signal; magnitude is not public]

## 50.8 Diagnostic table

| Symptom | Likely cause | First check |
|---|---|---|
| Lab good, field poor | Device and network mix ignored | Field data by device and country |
| LCP worse after redesign | New hero image or new blocking script | LCP element per template |
| INP worse after feature launch | New heavy handler or hydration | Interaction breakdown in field data |
| CLS spikes on mobile | Late-loading ads or banner | Layout shift sources with timestamps |
| No change after optimisation | Wrong template group or wrong element | Report grouped by URL pattern |
