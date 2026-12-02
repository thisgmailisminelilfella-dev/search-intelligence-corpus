# Part II — SEO (2 of 7)

## Rendering, indexing and canonicalisation

---

## 2.4 Rendering and JavaScript SEO

### 2.4.1 The rendering contract

If content or links exist only after client-side JavaScript executes, the site depends on the engine's renderer. That dependency introduces four costs: latency (rendering is queued, so indexing can lag days), fragility (one JS error produces an empty render), resource dependency (blocked JS or CSS prevents correct rendering), and cross-engine inconsistency (renderers differ in JS support and timeouts).

Google documents rendering as part of the indexing pipeline and states that blocked resources break it. Keep primary content in the initial HTML where it can be kept there.

### 2.4.2 Framework-specific guidance

| Framework | Default rendering | SEO implication | Recommendation |
|---|---|---|---|
| Next.js App Router | Server components plus streaming | Good by default; watch client-only boundaries | Keep primary content in server components; use the metadata API |
| Next.js Pages Router | SSG/SSR/CSR per page | CSR pages risk late indexing | Prefer static or server rendering for indexable pages |
| React SPA (CRA/Vite) | Client-side | Highest risk | Migrate to SSR/SSG or prerender |
| Nuxt/Vue | SSR/SSG available | Good if used | Avoid client-only wrappers around content |
| Angular | CSR by default; SSR available | Risky without SSR | Use Angular Universal or prerender |
| Astro | Static by default | Excellent | Keep interactive islands isolated |
| SvelteKit | SSR/SSG configurable | Good if configured | Ensure prerender for content routes |
| Shopify and WooCommerce themes | Server-rendered | Generally fine | Watch app-injected scripts and lazy-loaded content |

Framework defaults change between major versions. Verify current documentation rather than relying on a remembered default.

### 2.4.3 What to verify, in order

1. **Raw HTML contains** the H1, main body text, internal links, canonical, hreflang, meta robots and JSON-LD.
2. **Rendered HTML does not contradict** raw HTML (for example, a canonical rewritten on hydration).
3. **No content behind interaction** — accordions, tabs and load-more controls that only mount on click.
4. **History API routing** produces real URLs that return 200 on direct request.
5. **Infinite scroll** has paginated crawlable equivalents.
6. **Lazy-loaded images** use loading=lazy without hiding the source URL; srcset is correct.
7. **Third-party scripts** do not block rendering or inject noindex.

### 2.4.4 Diagnosing a rendering problem in 20 minutes

- Fetch the URL with a Googlebot user agent and inspect the HTML for the H1 and body text.
- Check canonical and JSON-LD presence in the same response.
- Compare with view-source in a browser with JavaScript disabled.
- Check URL Inspection rendered HTML in Search Console.
- Check the network waterfall for blocked resources.
- Check server logs for renderer requests (they resemble Chrome from Google IP ranges).

Two common root causes. First, a WAF or bot-protection rule blocks the renderer's requests to API endpoints, leaving the page blank; whitelisting verified Google IP ranges for rendering usually fixes it. Second, data is fetched only after an interaction, so the rendered snapshot is empty even though a user sees content.

### 2.4.5 The hydration anti-pattern

A specific failure deserves naming: server-rendered HTML is correct, then client hydration replaces critical metadata.

Symptoms: Search Console shows one canonical while the live page shows another; the title flashes and changes after load; structured data is removed or duplicated on hydration; internal links become client-side handlers without href.

Diagnosis: compare raw HTML to rendered HTML for the same URL. Fix: do not mutate canonical, title, meta robots or JSON-LD in client code; derive them once on the server.

---

## 2.5 Indexing and canonicalisation

### 2.5.1 Why duplicates exist

URL parameters (sorting, filters, tracking, session IDs); HTTP versus HTTPS and www variants; pagination and archives; syndicated content and press releases; product variants; printer-friendly and AMP versions; staging or regional domains; partner copies and scraped content.

### 2.5.2 A canonicalisation decision tree

1. Is the variant a different user experience with independent demand? If yes, keep it indexable with unique content.
2. If no, does it have backlinks or traffic? If yes, 301 to the canonical target.
3. If no links and no demand, noindex (crawlable) or remove with 410/301.
4. If the variant must exist for users but not for search, use rel=canonical plus consistent internal links.
5. Never point canonicals across domains unless you control both and intend consolidation.

The distinction between 301 and rel=canonical matters. A 301 removes the old URL from serving and consolidates; rel=canonical keeps the old URL accessible but asks the engine to treat the target as representative. For duplicate content, 301 is stronger. For reachable variants, canonical is appropriate.

### 2.5.3 Canonical conflicts to detect

- HTML canonical differs from the HTTP Link canonical.
- Canonical points to a noindex page.
- Canonical points to a 404 or redirect.
- Sitemap lists non-canonical URLs.
- hreflang points to non-canonical URLs.
- Internal links predominantly point to non-canonical variants.
- Canonical changes on hydration.

Any one can cause the engine to ignore the declared canonical and choose its own. The engine aggregates signals: redirects, sitemaps, internal links, similarity and history. Your declared canonical is one input among several.

### 2.5.4 Index bloat control

| Source of bloat | Control |
|---|---|
| Faceted navigation | Allow only valuable facets; block the rest; canonicalise survivors |
| Internal search | noindex plus robots block; never link internally except to curated pages |
| Tag and author archives | Keep only if curated and substantive; else noindex |
| Pagination | Self-canonical; ensure deep items are linked from category pages |
| Calendar and date archives | noindex unless genuinely useful |
| Staging | Authenticate or block at the edge |
| UTM links | Never linked internally; canonical handles inbound |

### 2.5.5 Bloat versus starvation

Compare the count of indexable URLs in the inventory with the count reported in the engine's index-status report, then sample 200 URLs across templates. If exclusions cluster in thin templates, you have bloat or selection failure. If valuable templates show low coverage and low crawl, you have starvation. The remedies are opposite: bloat is fixed by removing URL space; starvation is fixed by improving discovery and internal linking.
