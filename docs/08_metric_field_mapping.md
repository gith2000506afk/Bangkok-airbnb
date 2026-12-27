# Metric–Field Mapping

| Metric | Logic | Tables | Fields | Join | Filter | Grain |
|---|---|---|---|---|---|---|
| Total listings | COUNTD(listing_id) | dim_listings | listing_id | — | — | Listing |
| Total hosts | COUNTD(host_id) | dim_listings | host_id | — | — | Host |
| District share | district / all | dim_listings | district, listing_id | — | — | District |
| Median price | MEDIAN(price_num) | dim_listings | price_num, price_flag | — | ok | Listing |
| P25–P75 | PERCENTILE | dim_listings | price_num, district, room_type, bedrooms | — | ok | Segment |
| District price ratio | max / min median | dim_listings | district, price_num | — | 100+ priced | District |
| 5+ host share | 5+ / all | dim_listings, dim_hosts | host_id, host_group | host_id | — | Listing |
| Superhost share | superhost / all | dim_listings | is_superhost | — | — | Listing |
| Active rate | ltm > 0 / all | dim_listings | number_of_reviews_ltm | — | — | Listing |
| Never-reviewed rate | no_review / all | dim_listings | no_review | — | — | Listing |
| Average rating | AVG(rating) | dim_listings | review_scores_rating | — | rated | Listing |
| Reviews per year | SUM(n_reviews) | fact_reviews_monthly | month, n_reviews | listing_id | by year | Year |
| Blocked rate | AVG(pct_blocked) | fact_calendar_summary | pct_blocked_30/90/365 | listing_id | — | Listing |
