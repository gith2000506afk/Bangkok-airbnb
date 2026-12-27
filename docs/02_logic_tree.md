# Logic Tree

**Decision owner:** Investment Director (hypothetical)

## A. Problem and decision question

| Item | Detail |
|---|---|
| Problem statement | The company has no Bangkok experience and lacks evidence to choose area, property type, price and competitive approach among 30,922 listings |
| Decision question | Should due diligence continue, and if so where, what, at what price and against whom? |
| Success metric | Active rate of the target segment |

## B. Issue tree

| L1 | L2 | L3 | Hypothesis | Evidence | Metric | Data | Priority | Owner |
|---|---|---|---|---|---|---|---|---|
| Supply | Geography | District | Concentrated | Counts, share | District share | district | H | BA |
| Supply | Product mix | Room / property type | Mostly entire homes | Mix % | Room type mix | room_type, property_type | M | BA |
| Price | Location | District | Differs 2x or more | District median | Median price | price_num | H | DA |
| Price | Size | Bedrooms | More bedrooms, higher price | Group median | Median price | bedrooms | H | DA |
| Price | Quality | Amenities | Linked to higher price | Group median | Median price | n_amenities | M | DA |
| Competition | Concentration | Host group | 5+ hosts dominate | Listing share | 5+ host share | host_group | H | BA |
| Competition | Reputation | Superhost | Higher price and activity | Group comparison | Active rate | is_superhost | M | BA |
| Demand | Trend | Reviews per year | Recovered | 2019–2025 series | Reviews per year | n_reviews, month | H | DA |
| Demand | Near term | Blocked days | Differs by district | 90-day rate | Blocked rate | pct_blocked_90 | M | DA |

## C. Priority decision questions

| # | Question | Metric | Output | Success criterion |
|---|---|---|---|---|
| 1 | Which districts and types to shortlist? | Share, median, active rate | District comparison | 3–5 evidenced districts |
| 2 | What price for comparable listings? | Median, P25–P75 | Price lookup | Sample size shown; warning below 30 |
| 3 | Who are the main competitors? | 5+ host share, active rate | Host comparison | Key differences identified |
| 4 | Are demand signals enough to continue? | Reviews, blocked rate | Trend charts | Proxy limits stated |
| 5 | What must be true before investing? | Legal position, real occupancy | Due diligence list | Owner and deadline assigned |
