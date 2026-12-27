# Bangkok Airbnb: Short-Term Rental Market Entry Analysis

**Live dashboard:** https://public.tableau.com/views/BANGKOKAIRBNB/MARKETOVERVIEW?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

## Business problem
A hypothetical rental operator is considering Bangkok. Where is supply, what do listings charge, who would it compete with, and are there signs of demand?

## Key findings
- 30,922 listings from 7,989 hosts; the top 3 districts hold 40.5%.
- District median listed prices range from 765 to 2,500 THB (districts with 100+ priced listings).
- Hosts with 5+ listings hold 67.3% of listings, at a median price close to single-listing hosts.
- Reviews in 2025 were 2.8 times the 2019 level. Reviews are not bookings.

## Dashboard
<!-- add screenshots: ![Market](images/01_market.png) -->

## Tools
DuckDB, Python (pandas), Jupyter, Tableau.

## Repository structure
| Folder | Content |
|---|---|
| `notebooks/` | 01 inspection, 02 cleaning, 03 analysis, 04 validation |
| `docs/` | Business, data and analysis documentation |
| `tableau/` | Packaged Tableau workbook |
| `data/` | Download instructions; data files are not committed |

## How to reproduce
1. Download the files listed in [data/README.md](data/README.md) into `data/raw/`.
2. `pip install -r requirements.txt`
3. Run the notebooks in order, 01 to 04.

## Limitations
Single snapshot; listed prices (assumed THB) are not revenue; blocked calendar days are not occupancy.

*Independent analysis of public data. Not affiliated with Airbnb.*
