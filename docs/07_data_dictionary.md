# Data Dictionary

No direct personal identifiers are included in these tables.

## dim_listings

| Field | Type | Definition | Rule |
|---|---|---|---|
| listing_id | Text | Listing identifier | Unique; keep as text |
| host_id | Integer | Host identifier | Not null |
| district | Text | District | 50 values |
| latitude, longitude | Decimal | Approximate coordinates | Within Bangkok |
| room_type | Text | Room type | Entire home/apt, Private, Shared, Hotel room |
| property_type | Text | Property type | As sourced |
| accommodates | Integer | Maximum guests | Above 0 |
| bathrooms_num | Decimal | Bathrooms | Empty if unparsed |
| bath_shared | Boolean | Shared bathroom | True / False |
| bedrooms, beds | Integer | Bedrooms, beds | 0 or more; may be empty |
| price_num | Decimal | Listed nightly price, THB assumed | Use when price_flag = ok |
| price_flag | Text | Price quality flag | ok, missing, too_low, too_high |
| minimum_nights | Integer | Minimum stay | 1 or more |
| availability_365 | Integer | Open days in next 365 | 0–365 |
| number_of_reviews | Integer | All reviews | 0 or more |
| number_of_reviews_ltm | Integer | Reviews in last 12 months | 0 or more |
| review_scores_rating, cleanliness, location, value | Decimal | Review scores | 0–5 or empty |
| is_superhost | Boolean | Superhost status | True / False |
| estimated_occupancy_l365d | Decimal | Source estimate | Not actual occupancy |
| estimated_revenue_l365d | Decimal | Source estimate | Not actual revenue |
| no_review | Boolean | Never reviewed | True / False |
| n_amenities | Integer | Amenity count | 0 or more |

## dim_hosts

| Field | Type | Definition | Rule |
|---|---|---|---|
| host_id | Integer | Host identifier | Unique |
| n_listings | Integer | Listings in Bangkok | 1 or more |
| host_group | Text | Portfolio band | 1, 2-4, 5+ listings |
| is_superhost | Boolean | Any listing flagged Superhost | True / False |
| host_years | Integer | Years hosting | 0 or more |

## dim_neighbourhoods

| Field | Type | Definition | Rule |
|---|---|---|---|
| district | Text | District name | Unique, 50 values |

## fact_reviews_monthly

| Field | Type | Definition | Rule |
|---|---|---|---|
| listing_id | Text | Listing identifier | Exists in dim_listings |
| month | Date | First day of month | Up to Sep 2026 |
| n_reviews | Integer | Reviews | Total 721,646 |

## fact_calendar_summary

| Field | Type | Definition | Rule |
|---|---|---|---|
| listing_id | Text | Listing identifier | Unique |
| pct_blocked_30, 90, 365 | Decimal | Share of unavailable days | 0–100; not occupancy |
