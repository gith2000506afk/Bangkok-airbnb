# Guardrails

| Guardrail | Why | Threshold | Measure | Frequency | Owner |
|---|---|---|---|---|---|
| Segment sample size | Avoid small-sample conclusions | 30+ (lookup); 100+ (district price) | Valid price count | Per report | DA |
| Valid price coverage | Detect data loss | 90%+ (now 91.6%) | ok / all | Per run | DA |
| Validation match | Ensure correct figures | 100% (28/28) | SQL vs pandas | Per run | DA |
| Average rating | Growth must not cost quality | Not below segment | AVG rating | Monthly after launch | Operations |
| Price outliers | Avoid distortion | Exclude below 300 or above 20,000 | price_flag | Per run | DA |
| No personal data | Privacy | No name or text columns | Export review | Before publishing | BA |
| Legal compliance | Avoid unlawful operation | Written legal opinion | Document | Before investment | Legal |

## Goodhart risks

Optimising the KPI could encourage deep discounting, pressure on guests to leave reviews, or crowding into busy districts.

**Early warnings:** prices falling below P25, declining ratings, more open calendar days, shrinking margin.
