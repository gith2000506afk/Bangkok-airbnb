# Metric Tree

## A. North Star and guardrails

| Type | Metric | Definition | Formula | Better | Frequency |
|---|---|---|---|---|---|
| North Star | Active rate | Listings reviewed in last 12 months | ltm > 0 / all | Higher | Per snapshot |
| Guardrail | Segment sample size | Listings behind a metric | COUNT | 30 or more | Per report |
| Guardrail | Valid price coverage | price_flag = ok | ok / all | 90% or more | Per run |
| Guardrail | Validation match rate | SQL vs independent | matched / checked | 100% | Per run |

## B. Drivers

```mermaid
flowchart TD
  N[Active rate] --> S[Competing supply]
  N --> P[Price positioning]
  N --> R[Operating reputation]
  N --> D[Demand]
  S --> S1[5+ host share]
  P --> P1[P25-P75 range]
  R --> R1[Superhost share, rating]
  D --> D1[Reviews per year, blocked rate]
```

The links are analytical assumptions, not proven causes.

## C. Metric dictionary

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
