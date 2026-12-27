# Analysis Plan

## A. Questions and methods

| # | Question | Hypothesis | Metrics | Method | Segments | Output | Success criterion | Risk |
|---|---|---|---|---|---|---|---|---|
| 1 | Where is supply? | Concentrated | Listings, share | Descriptive | district, type | Map, bars | Totals reconcile | Snapshot |
| 2 | How do prices differ? | Location, bedrooms | Median | Descriptive, diagnostic | district, bedrooms | Bars, lookup | Sample shown | Asking price |
| 3 | Does size explain the gap? | Only partly | Price per guest | Segment control | 1-bed entire homes | Check table | Like-for-like | Not causal |
| 4 | Who dominates? | 5+ hosts | 5+ share | Concentration | host group, district | Paired bars | Reconciles to 67.3% | Multiple accounts |
| 5 | How do Superhosts differ? | Higher price, activity | Median, active rate | Group comparison | Superhost | Table | Stated as association | Selection |
| 6 | What is demand like? | Recovered | Reviews, blocked | Trend | year, district | Line, bars | Not read as bookings | Survivorship |

## B. Process

1. Confirm metric definitions and period.
2. Extract and version the snapshot.
3. Clean missing values, outliers, types and categories.
4. Run quality checks.
5. Explore distributions and segments.
6. Analyse each question.
7. State insight, evidence and confidence.
8. Recommend actions and trade-offs.
9. Build dashboard and narrative.

## C. Visualisation plan

| Visual | Purpose | Metric | Segment | Note |
|---|---|---|---|---|
| KPI cards | Scale | Listings, hosts, median | — | Show data date |
| District bars | Compare areas | Share, median | district | 100+ priced listings |
| Price lookup | Reference price | P25, median, P75 | district, type, bedrooms | Warn below 30 |
| Paired bars | Concentration | % hosts, % listings | host group | Annotate 67.3% |
| Yearly trend | Recovery | Reviews | year | 2026 is partial |
| Blocked bars | Near-term signal | 90-day rate | 500+ listings | Not occupancy |

## D. Evaluation plan (proposed, not yet run)

| Item | Design | Data | Criterion |
|---|---|---|---|
| A/B test | Two prices within P25–P75 on similar units | Bookings, calendar, price | Revenue per available night; rating guardrail |
| Before–after | First vs next 3 months, season controlled | Booking series | Occupancy change |
| Monitoring | New snapshot review | Inside Airbnb | Change in median and active rate |
| ROI | Cost–benefit per shortlisted district | Costs, real occupancy | Payback, ROI |
| Ethics and privacy | PII and legal review | Column list, legal opinion | Checklist complete |

## E. RACI (hypothetical)

| Workstream | R | A | C | I |
|---|---|---|---|---|
| Problem and KPIs | BA | PM | Investment | Team |
| Data and quality | DA | BA | Advisor | Team |
| Analysis | DA | BA | Pricing | PM |
| Dashboard | BI | BA | Operations | Team |
| Recommendation | BA | PM | Legal | Investment |
