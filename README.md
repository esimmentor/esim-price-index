# Global Travel eSIM Price Index (open data)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25296695.svg)](https://doi.org/10.5281/zenodo.25296695)

Monthly median prices of travel eSIM data plans in **221 destinations**, built by
[eSIM Mentor](https://esimmentor.com/esim-price-index/) from 19,753 plans by 11 eSIM providers.

- **Snapshot:** December 2026 (plan prices checked 18 Oct – 29 Nov 2026)
- **Live index:** https://esimmentor.com/esim-price-index/
- **Methodology:** https://esimmentor.com/esim-price-index/methodology/
- **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use, share and adapt, with credit.

Headline: the median price of a 3 GB / 7 day travel eSIM across 208 destinations with enough data is **$13.25**.

## Files

| File | What it holds |
|---|---|
| `data/esim-price-index-2026-12.csv` | One row per destination (221 rows, 37 columns) |
| `data/esim-price-index-2026-12.json` | Same data, with snapshot metadata |

## Baskets

Four usage baskets are priced per destination:

| Basket prefix | Meaning |
|---|---|
| `1gb_7_days_` | at least 1 GB, valid at least 7 days |
| `3gb_7_days_` | at least 3 GB, valid at least 7 days |
| `10gb_30_days_` | at least 10 GB, valid at least 30 days |
| `unlimited_7_days_` | unlimited data, valid at least 7 days |

For each provider, the cheapest plan that meets the basket is used (data at least 0.97 × basket, days at least basket). Regional and global plans that cover the destination count and are labelled. $0 plans are excluded.

## Columns

| Column | Meaning |
|---|---|
| `snapshot` | Month of the snapshot (YYYY-MM) |
| `iso2` | ISO 3166-1 alpha-2 code |
| `destination` | Destination name |
| `providers_total` | Providers with at least one plan for the destination |
| `plans_total` | Plans checked for the destination |
| `checked_from`, `checked_to` | Date range in which those plan prices were checked |
| `<basket>_n` | Providers with a plan that meets the basket |
| `<basket>_coverage` | Strong (8+ providers), Limited (5–7), Insufficient (under 5; prices left empty) |
| `<basket>_median_usd` | Median of the providers' cheapest qualifying plans, USD |
| `<basket>_cheapest_usd` | Lowest qualifying price, USD |
| `<basket>_highest_usd` | Highest of the providers' cheapest qualifying prices, USD |
| `<basket>_spread` | highest ÷ cheapest |
| `<basket>_regional_plans` | How many of the counted plans are regional or global plans |
| `usd10_median_gb` | Median GB that $10 buys |
| `usd10_n` | Providers counted for `usd10_median_gb` |

Prices are list prices in USD before coupons. Empty cells mean fewer than 5 providers, so no median is published.

## How to cite

> eSIM Mentor (2026). *Global Travel eSIM Price Index, December 2026* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25296695 — live index: https://esimmentor.com/esim-price-index/

Please link to https://esimmentor.com/esim-price-index/ when you use the data in an article, chart or study.

## Updates

The live index on esimmentor.com is rebuilt daily from the eSIM Finder. This repository gets a new monthly file at the start of each month. Data is also served live at
`https://esimmentor.com/wp-json/esm-ix/v1/data?format=csv` (or `format=json`).

## Limitations

- Covers the 11 providers listed in the eSIM Mentor eSIM Finder, not every eSIM brand.
- List prices only; promotions and coupons change often.
- Destinations with few providers have no median (coverage "Insufficient").

Contact: contact@esimmentor.com
