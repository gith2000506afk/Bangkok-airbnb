# KPI Specification

## Primary KPI

| Item | Detail |
|---|---|
| Name | Active rate (North Star) |
| Business meaning | Proxy for the ability of a segment to attract guests |
| Formula | COUNTD(listing_id with number_of_reviews_ltm > 0) / COUNTD(listing_id) |
| Grain | Listing |
| Time window | 12 months before the snapshot |
| Segments | District, room type, bedrooms, host group, Superhost |
| Source | dim_listings; market value about 52.9%, derived from Superhost and other listings |

## Metric definitions

| Metric | Definition | Formula | Grain | Filters | Source | Refresh | Value / note |
|---|---|---|---|---|---|---|---|
| Total listings | Distinct listings | COUNTD(listing_id) | Listing | — | dim_listings | Snapshot | 30,922 |
| Total hosts | Distinct host accounts | COUNTD(host_id) | Host | — | dim_listings | Snapshot | 7,989 |
| District share | Share of supply | district / all | District | — | dim_listings | Snapshot | Top 3: 40.5% |
| Median price | Median listed price | MEDIAN(price_num) | Listing | price_flag = ok | dim_listings | Snapshot | 1,600 THB (assumed) |
| P25 / P75 | Middle price range | PERCENTILE 0.25 / 0.75 | Listing | price_flag = ok | dim_listings | Snapshot | Tools interpolate differently |
| 5+ host share | Listings of hosts with 5+ | 5+ / all | Listing | host_group = 5+ | dim_hosts | Snapshot | 67.3% |
| Superhost share | Superhost listings | superhost / all | Listing | — | dim_listings | Snapshot | 36.8% |
| Active rate | Recently reviewed listings | ltm > 0 / all | Listing | — | dim_listings | Snapshot | about 52.9% (derived from two groups) |
| Never-reviewed rate | No reviews | no_review / all | Listing | — | dim_listings | Snapshot | 32.2% |
| Average rating | Mean score | AVG(rating) | Listing | rated only | dim_listings | Snapshot | Not full satisfaction |
| Reviews per year | Annual reviews | SUM(n_reviews) | Listing-month | by year | fact_reviews_monthly | Snapshot | 2026 to 25 Sep |
| Blocked 30/90/365 | Unavailable days | AVG(pct_blocked) | Listing | — | fact_calendar_summary | Snapshot | 32.6 / 25.5 / 25.5% |
