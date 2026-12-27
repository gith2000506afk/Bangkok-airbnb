# Data Cleaning and Transformation Log

**Principles:** raw files are never modified; records are flagged rather than deleted; no values are imputed.

**Pipeline:** raw files → DuckDB `raw_*` tables → `dim_*` / `fact_*` tables → CSV extracts for Tableau.

## 1. Cleaning decisions
| ID | Field | Issue | Rows | Treatment | Rationale |
|---|---|---|---|---|---|
| C01 | price | Stored as text with symbols | All priced | Parsed to `price_num` | Enable calculation |
| C02 | price | Missing | 2,259 | `price_flag = missing` | No imputation |
| C03 | price | Above 20,000 | 235 | `price_flag = too_high` | Close to the 99th percentile |
| C04 | price | Below 300 | 97 | `price_flag = too_low` | Implausibly far below the median |
| C05 | price | Valid range | 28,331 | `price_flag = ok` | Basis of all price metrics |
| C06 | reviews | Listing never reviewed | 9,972 | `no_review = true` | Scores stay empty |
| C07 | 14 columns | Entirely empty | — | Excluded | No information |
| C08 | bathrooms_text | Free text | about 406 unparsed | `bathrooms_num` left empty | Avoid guessing |

Thresholds 300 and 20,000 are analyst judgements and should be revisited if the data is refreshed.

## 2. Derived fields and aggregations
| Output | Logic |
|---|---|
| district | Renamed from neighbourhood_cleansed |
| bath_shared | True if bathrooms_text mentions "shared" |
| n_amenities | Count of items in the amenities list |
| host_group | 1, 2–4 or 5+ listings per host_id |
| fact_reviews_monthly | Review count per listing per month |
| fact_calendar_summary | Share of unavailable days, next 30 / 90 / 365 days |

## 3. Privacy
Host names, reviewer names, review text and profile links are not published.
