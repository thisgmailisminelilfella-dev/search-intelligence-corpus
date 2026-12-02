# Part VI — Diagnostics (1 of 3)

## Eligibility failures: crawl, render, index

Each diagnostic entry follows the same structure: symptoms, possible causes, evidence to collect, procedure, interpretation, remedies, priority, risks, verification.

---

## 13.1 Pages not indexed

**Symptoms.** Index-status report shows "Crawled — currently not indexed", "Discovered — currently not indexed", or "Excluded by noindex". Site search returns few results. Impressions near zero for known pages.

**Possible causes.**

1. `noindex` or `X-Robots-Tag` present.
2. `robots.txt` blocking.
3. Canonical pointing elsewhere.
4. Duplicate or near-duplicate content.
5. Thin or low-value content.
6. Server errors or timeouts during crawl.
7. Rendering failure leaving an empty page.
8. Crawl budget exhausted by low-value URLs.
9. Manual action.

**Evidence.** URL Inspection per template sample; `curl` of headers and HTML; crawl logs filtered by status; sitemap inclusion; canonical audit; rendered-HTML comparison.

**Procedure.**

1. Pick 10 URLs per template.
2. For each, run URL Inspection and record status, canonical, robots directives.
3. Fetch each with a Googlebot user agent; record status, meta robots, canonical, H1, word count.
4. Check whether the URL appears in an internal link graph with at least one inlink.
5. Check the crawl log for fetches and status codes.
6. Compare templates: if one template is excluded and others are not, the cause is template-specific.

**Interpretation.**

| Pattern | Likely cause |
|---|---|
| All URLs in a template excluded by noindex | Template configuration error |
| Crawled but not indexed, thin content | Quality/selection |
| Discovered but not crawled | Crawl budget or weak internal linking |
| Canonical points elsewhere | Canonical configuration or duplication |
| 5xx in logs | Infrastructure |

**Remedies, in order.** Fix directives, restore crawlability, resolve canonical conflicts, consolidate duplicates, improve content substance, increase internal links, reduce URL bloat.

**Priority.** Critical when revenue pages are affected; high when the affected set is growing.

**Risks.** Removing `noindex` from pages that should stay out of the index; canonical changes that split signals; mass deletion that loses links.

**Verification.** Re-inspect the same URLs after 1–4 weeks; track indexed count by template; confirm impressions appear.

---

## 13.2 Crawl is not happening

**Symptoms.** New content takes weeks to be discovered; crawl stats flat or declining; logs show few requests.

**Possible causes.** Weak internal linking; blocked resources; server errors; low site quality; robots.txt blocking; WAF blocking; DNS or CDN issues; sitemap errors.

**Evidence.** Crawl stats by response code; server logs by verified IP; sitemap status; internal link depth; response-time percentiles.

**Procedure.** Verify bot access by IP, not user agent. Fetch `robots.txt` as the bot would. Check for 429/403 patterns. Confirm sitemaps parse. Measure click depth of new URLs.

**Remedies.** Fix access, improve internal links, reduce error rates, remove crawl traps, submit sitemaps, use IndexNow for Bing.

**Verification.** Crawl requests per day trend; time-to-first-crawl on a sample of new URLs.

---

## 13.3 Rendering produces empty pages

**Symptoms.** Indexed pages show no content in search; URL Inspection screenshot is blank; structured data missing.

**Possible causes.** Client-side rendering failure; blocked JS/CSS; WAF blocking API calls; hydration errors; content behind interaction.

**Evidence.** Raw versus rendered HTML; console errors; network failures; blocked resources in robots.txt.

**Remedies.** Server-render primary content; allow JS/CSS; whitelist renderer IPs; move content out of interaction; fix hydration mutations.

**Verification.** Rendered HTML contains the H1, body text, links and JSON-LD; re-inspection after re-crawl.

---

## 13.4 The wrong page ranks

**Symptoms.** A secondary page ranks for a query while the intended page does not; impressions alternate between URLs.

**Possible causes.** Cannibalisation; internal anchors pointing to the wrong page; canonical confusion; duplicate content; stronger signals on the unintended page.

**Evidence.** Search Console query→page matrix; internal anchor report; canonical and hreflang audit.

**Remedies.** Consolidate content; differentiate intent; redirect or canonicalise; rewrite internal anchors; remove the weaker page if redundant.

**Verification.** Query→page mapping stabilises; the intended URL gains impressions.

---

## 13.5 Traffic dropped after a release

**Symptoms.** Sharp decline within days of deployment.

**Possible causes.** Accidental `noindex`; robots.txt change; canonical regression; redirect errors; template rendering failure; URL structure change without redirects; analytics tag removed.

**Evidence.** Deploy diff; crawler logs; index status; rendered HTML; analytics implementation check.

**Procedure.** Compare pre- and post-deploy HTML for a sample of templates. Check robots.txt history. Crawl the site and diff against the previous crawl.

**Remedies.** Revert the specific regression; restore redirects; re-enable indexing; re-add tags.

**Verification.** Index status recovers; traffic returns over 1–3 weeks.

---

## 13.6 Diagnostic discipline

Three rules apply to every entry above:

1. **Sample by template, not by page.** Template-level causes produce template-level patterns.
2. **Verify with two independent instruments.** Index status plus logs; rendered HTML plus screenshot.
3. **Write down the hypothesis and the falsifying observation before acting.** A diagnosis that cannot fail is not a diagnosis.
