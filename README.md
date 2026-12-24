# Sales Tax Economic Nexus CSV Analyzer

**Live demo:** [maplineops-nexus-analyzer.pages.dev](https://maplineops-nexus-analyzer.pages.dev) (Cloudflare Pages)

A free, browser-local **sales tax economic nexus analyzer** for multi-channel e-commerce sellers, SaaS founders, and e-commerce bookkeepers running year-end (December 31 / January 1) trailing-12-month nexus reviews. Drop in order exports from Shopify, Amazon, Stripe, WooCommerce, or any order CSV, map the date, ship-to state, amount, and marketplace-facilitator columns, and the analyzer totals sales and orders by ship-to state over the lookback you choose. It then compares each state with its economic nexus threshold and flags every state you've crossed or are closing in on.

No sign-up and no backend. Your order files and sales totals are processed only in your browser and never uploaded.

> **Screening aid — not tax, legal, or accounting advice.** State economic nexus thresholds, measurement periods, and marketplace rules change; verify each state with its Department of Revenue or a qualified CPA. Mapline Ops is not affiliated with Shopify, Amazon, Stripe, WooCommerce, Avalara, TaxJar, or any state Department of Revenue.

![Sales Tax Economic Nexus CSV Analyzer](docs/desktop.png)

## Features

- **Order CSV import:** Shopify, Amazon, Stripe, and WooCommerce exports or a generic order CSV. Delimiters, date formats, and columns are auto-detected, and a flexible mapper covers Order Date, Ship-To State, Order Subtotal/Amount, and the Marketplace-Facilitator flag. Several files can be loaded together. Multi-line orders that share an Order ID are combined, and cancelled, voided, non-US, and unreadable rows are skipped and listed.
- **Lookback windows:** Current Calendar Year, Prior Calendar Year, or Trailing 12 Months, relative to a review ("as of") date you set.
- **Marketplace-facilitator exclusion:** optionally leave marketplace orders out of the totals, and see how many were left out.
- **State survey plate:** an interactive US tile map plus a searchable, filterable, sortable table covering all 45 sales-tax states + DC. The 5 no-state-sales-tax states (AK, DE, MT, NH, OR) are labeled "No State Sales Tax".
- **Status badges:** Crossed (≥100%), Approaching (75–99%), Monitoring (<75%), and No State Sales Tax.
- **State detail:** the threshold rule, measurement period, sales and orders in the window, direct vs. marketplace split, overall progress, and what crossed the line.
- **Threshold reference table:** all 50 states + DC, compiled from public summaries dated October 2026 and reviewed December 24, 2026.
- **Sample data:** the fictional multi-channel store Northline Supply Co., with 10,551 orders across 18 states from 2025-01-01 to 2026-12-23. Also available as a [downloadable sample CSV](sample/sample-orders-multichannel.csv).
- **Export:** state-by-state summary as CSV or JSON, unlocked by a non-tax/non-legal-advice review checkbox. CSV exports neutralize spreadsheet formula injection.
- **Accessible and responsive:** WCAG 2.1 AA contrast, keyboard navigation, visible focus, skip link, and card layouts on small screens.

## Method

- **Money** is kept in integer cents. Refunds entered as negative amounts reduce sales and are not counted as orders.
- **Lookback windows** (review date D): Current Calendar Year = January 1 of D's year through D. Prior Calendar Year = January 1 through December 31 of the year before D. Trailing 12 Months = the day after (D minus one year) through D.
- **Progress:** sales-only states use sales %. "Either" states (sales or orders) use the higher of sales % and orders %. "Both" states (Connecticut, New York) use the lower of the two.
- **Status:** Crossed at 100% or more, Approaching from 75% to just under 100%, Monitoring below 75%. In states whose rule is "more than" the threshold (Louisiana, New York), landing exactly on the threshold counts as Approaching.

![Results with the sample store loaded](docs/results.png)

![Ohio state detail](docs/state-detail.png)

## Mobile

<img src="docs/mobile.png" alt="Sales Tax Economic Nexus CSV Analyzer on a mobile phone" width="320">

## Guides

- [All guides](guides/index.html)
- [Sales Tax Economic Nexus Thresholds by State](guides/sales-tax-economic-nexus-thresholds-by-state/index.html)
- [How to Check Shopify and Amazon Sales for Economic Nexus from CSV](guides/how-to-check-shopify-amazon-nexus-from-csv/index.html)

## Run locally

~~~bash
python3 -m http.server 8000
# open http://localhost:8000
~~~

## Files

~~~
.
├── index.html    # App markup, styles, and logic (single file, no build step)
├── sample/       # Downloadable sample order CSV
├── robots.txt
├── guides/         # Guides hub and 2 SEO guides
├── sitemap.xml
├── docs/         # Screenshots used in this README
├── LICENSE
└── README.md
~~~

## License

[MIT](LICENSE) © 2026 Branden Keiffer / Mapline Ops
