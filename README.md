---
license: cc-by-4.0
pretty_name: 2026 Multi-Vertical Ad Attribution & Consent Mode v2 Benchmark Dataset
task_categories:
  - tabular-classification
  - other
tags:
  - marketing-attribution
  - consent-mode-v2
  - server-side-gtm
  - google-ads
  - meta-capi
  - privacy
  - web-measurement
size_categories:
  - n<1K
---

# 2026 Multi-Vertical Ad Attribution & Consent Mode v2 Benchmark Dataset

Empirical November 26, 2026 read-only HTTP scan of **222 live production websites** (out of 260 attempted) across B2B SaaS, Shopify Plus / DTC Ecommerce, Healthcare & Legal, and FinTech / Enterprise, plus the companion 28-site B2B SaaS initial-HTML baseline.

Published by **[AttributionRepair](https://attributionrepair.com/research/)** (Farhan Munshi).

## Headline Findings (n = 222 Verified HTTP 200–399 Sites)

- **CMP without synchronous inline Consent Mode v2 defaults:** 87 of 122 CMP-equipped sites (**71.3%**) showed no synchronous inline `gtag('consent','default',...)` or `ad_user_data` declaration in initial HTML, a primary driver of `gcd=13l3l3l3l1` async consent race conditions.
- **Third-party booking/form embeds & click-ID exposure:** Documents observed `calendly.com`, `chilipiper.com`, and `typeform.com` embeds alongside explicit `gclid`/`gbraid`/`fbclid` persistence and first-party Server-Side GTM (`sGTM`) loaders in raw initial HTML.

## Files Included

- `data/2026-multi-vertical-attribution-study.csv` & `.json` — 222-site multi-vertical dataset
- `data/2026-b2b-attribution-leak-study.csv` & `.json` — 28-site B2B SaaS baseline dataset
- `datapackage.json` — Frictionless Data descriptor
- `dataset-metadata.json` — Kaggle upload metadata
- `CITATION.cff` — Academic / Zenodo citation file

## Methodological Boundary (Important)

This dataset records **initial-HTML (first 350 KB) and HTTP response headers only**. Consent Mode v2 defaults, click-ID scripts, or first-party sGTM loaders injected post-hydration via client JavaScript bundles or edge proxies are intentionally outside static-HTML scope.

## Related Open Tools & Links

- Live interactive report & vertical breakdowns: https://attributionrepair.com/research/
- Free Edge Funnel Leak Inspector: https://attributionrepair.com/tools/funnel-inspector/
- Open-source CLI (`attribution-check`): https://github.com/farhanmunshi-ops/attribution-check
- Public read-only diagnostic MCP server: `https://attributionrepair.com/mcp`

## Citation

```bibtex
@dataset{munshi_2026_attribution_benchmark,
  author       = {Munshi, Farhan and {AttributionRepair}},
  title        = {2026 Multi-Vertical Ad Attribution and Consent Mode v2 Benchmark Dataset},
  month        = nov,
  year         = 2026,
  publisher    = {AttributionRepair},
  version      = {2026.11},
  url          = {https://attributionrepair.com/research/}
}
```
