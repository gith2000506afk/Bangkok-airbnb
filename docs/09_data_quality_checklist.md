# Data Quality Checklist

| Check | Method | Threshold | Result |
|---|---|---|---|
| Unique listing id | COUNT minus COUNT DISTINCT | 0 | PASS (0) |
| Unique review id | COUNT minus COUNT DISTINCT | 0 | PASS (0) |
| Unique host_id in dim_hosts | Rows vs distinct | Equal | PASS (7,989) |
| Reviews have a listing | Anti-join | 0 orphans | PASS (0) |
| Districts in reference list | Left join | 0 unmatched | PASS (0) |
| Empty columns | % null | Drop if 100% | NOTED (14 removed) |
| Missing price | Null count | 10% or less | PASS (7.3%: 2,259) |
| No reviews | number_of_reviews = 0 | Record | NOTED (32.2%), not imputed |
| Price below 300 | price_flag | Flag | FLAGGED (97) |
| Price above 20,000 | price_flag | Flag | FLAGGED (235) |
| Bathrooms parse | Regex | Record | NOTED (about 406 empty) |
| Matches summary file | Join on id | 100% | PASS (30,922) |
| Independent recalculation | Notebook 04 | 100% | PASS (28/28) |
| Timeliness | Collection date | 6 months or less at Dec 2026 | PASS (Sep 2026) |
| Privacy | Column review | No direct PII | PASS; recheck before publishing |
