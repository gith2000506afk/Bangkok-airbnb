# Data Requirement Document

## A. Summary

| Item | Detail |
|---|---|
| Decision questions | D1–D4: district and type, reference price, competition, demand signals |
| Metrics | Active rate, median price, P25–P75, 5+ host share, reviews per year, blocked rate |
| Period | Snapshot 23–26 Sep 2026; reviews to 25 Sep 2026; next 12 months of calendar |
| Outputs | 4-page Tableau dashboard, executive summary, notebooks |

## B. Source inventory

| Source | Format | Owner | Key fields | Cadence | Access / privacy |
|---|---|---|---|---|---|
| listings | CSV.gz | Inside Airbnb | id, host_id, price | Per release | Public; host names |
| reviews | CSV.gz | Inside Airbnb | listing_id, date | Per release | Names and text |
| calendar | CSV.gz | Inside Airbnb | listing_id, date, available | Per release | Public |
| neighbourhoods | CSV, GeoJSON | Inside Airbnb | neighbourhood | Per release | Public |

## C–D. Datasets

**dim_listings:** one row per listing; key `listing_id`; joins on `host_id` and `district`; low sensitivity (approximate coordinates).

**fact_reviews_monthly:** one row per listing per month; key `(listing_id, month)`.

**fact_calendar_summary:** one row per listing; key `listing_id`.

Column definitions are in [07_data_dictionary.md](07_data_dictionary.md).

## E. Relationships

| Left | Key | Right | Cardinality |
|---|---|---|---|
| dim_hosts | host_id | dim_listings | 1–n |
| dim_neighbourhoods | district | dim_listings | 1–n |
| dim_listings | listing_id | fact_reviews_monthly | 1–n (9,972 listings have none) |
| dim_listings | listing_id | fact_calendar_summary | 1–1 |

## F. Data quality rules

See [09_data_quality_checklist.md](09_data_quality_checklist.md).

## G. Access, security and storage

Raw data stays in `data/raw` locally and is not committed. Host names, reviewer names and review text are not exported to analysis tables or dashboards. Inside Airbnb and the collection date are credited.
