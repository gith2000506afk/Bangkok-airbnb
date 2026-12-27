# Problem Brief

**Case:** Bangkok Airbnb market analysis to support a short-term rental entry decision (hypothetical company). 

## 1. Context and problem

**Context:** the company is considering expansion into Bangkok, where it has never operated. Inside Airbnb data collected 23–26 September 2026 records 30,922 listings, 7,989 hosts and 50 districts.

**Symptoms:** the top 3 districts hold 40.5% of supply; district median prices differ about 3.3x; hosts with 5+ listings hold 67.3% of listings; 32.2% of listings have never been reviewed.

**Impact:** a poor district choice, mispricing or unprepared competition with large operators raises investment risk.

## 2. Business objective and decisions

| Item | Detail |
|---|---|
| Business objective | Reduce market-entry risk with evidence-based decisions |
| Decisions | D1: district and property type. D2: reference listing price. D3: operating model. D4: continue due diligence or pause |
| Decision owner | Investment Director (hypothetical) |
| Expected impact | Shortlist of 3–5 districts with a reference price range; revenue and profit cannot be estimated |
| Decision deadline | Not set |

## 3. Stakeholders

| Stakeholder | Role | Question | Data product |
|---|---|---|---|
| Investment Director | Approves area (D1, D4) | Which district? Is there demand evidence? | Market and Demand pages, executive summary |
| Pricing Lead | Proposes price (D2) | What do comparable listings charge? | Pricing page, P25–P75 lookup |
| Operations Manager | Chooses model (D3) | Who competes, and to what standard? | Competition page |
| Legal Officer | Compliance review | Which rental model is permitted? | Legal risk note |
| BA / DA | Provides evidence | Are figures reliable and reproducible? | KPI spec, DRD, validation |

## 4. Scope and constraints

| Item | Detail |
|---|---|
| In scope | Supply, listed price, host structure, review activity, blocked days (30/90/365) |
| Out of scope | Bookings, occupancy, revenue, profit, investment cost, legal advice, forecasting, other cities |
| Constraints | Single snapshot; price assumed THB; public data only; no personal data published |

## 5. Initial hypotheses

- H1: district median prices differ at least 2x.
- H2: price rises with bedrooms (entire homes).
- H3: hosts with 5+ listings charge more than single-listing hosts.
- H4: Superhost listings charge more and are more active.
- H5: review activity has recovered since the pandemic.

Hypotheses were refined during exploratory analysis.

## 6. Success metric and guardrails

| Type | Metric | Definition | Formula | Frequency |
|---|---|---|---|---|
| North Star | Active rate | Listing reviewed in last 12 months | ltm > 0 / all listings | Per snapshot |
| KPI | Median listed price | Median valid price | MEDIAN(price_num), THB per night | Per snapshot |
| KPI | 5+ host share | Supply concentration | 5+ host listings / all | Per snapshot |
| Guardrail | Valid price coverage | Usable price data | ok / all (91.6%) | Per run |
| Guardrail | Validation match rate | Reconciled metrics | matched / checked (28/28) | Per run |

## 7. Data sources

| Source | Purpose | Owner | Status | Quality / privacy |
|---|---|---|---|---|
| listings.csv.gz | Supply, price, hosts | Inside Airbnb | Available | 14 empty columns; 2,259 missing prices; host names |
| reviews.csv.gz | Activity over time | Inside Airbnb | Available | 721,646 rows; names and text |
| calendar.csv.gz | Forward availability | Inside Airbnb | Available | Blocked is not booked |
| neighbourhoods | District reference and map | Inside Airbnb | Available | 50 districts, full match |
| Bookings, revenue, cost | Occupancy, profit | — | Missing | Collect during due diligence |

## 8. Delivery plan

| Session | Content | Output |
|---|---|---|
| 4 | North Star, KPIs, metric tree | Metric tree, KPI spec, guardrails |
| 5 | Data requirements | DRD, data dictionary, mapping |
| 6 | Analysis plan | Analysis plan, quality checklist |
| 7–8 | Analysis and insight | Notebooks 01–04, insights |
| 9 | Recommendation and evaluation | Dashboard, presentation |

## 9. Risks and mitigation

| Risk / assumption | Effect | Mitigation |
|---|---|---|
| Price assumed THB | Wrong unit | State the assumption |
| Outliers (88 to 1,140,000) | Distorted statistics | Flag, exclude, use median |
| Blocked days include host closures | Overstated demand | Treat as proxy |
| Short stays may need a licence | Operation not permitted | Obtain legal advice first |
