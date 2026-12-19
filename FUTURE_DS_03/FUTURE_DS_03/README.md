# FUTURE_DS_03: Marketing Funnel & Conversion Performance Analysis

Future Interns, Data Science & Analytics, Task 3.

## Problem
A Portuguese bank ran telemarketing campaigns to sell term deposits. Where do customers drop off, which segments and channels convert best, and how can conversion improve?

## Data
UCI Bank Marketing, `bank-additional-full.csv` (Moro et al., 2014): 41,188 rows, 21 columns. No missing values; 12 exact duplicates removed, leaving **41,176 contacts and 4,639 subscriptions (11.27%)**. The data has no web traffic, so the funnel follows call engagement depth.

## Funnel
| Stage | Customers | % of contacted | Conversion at stage |
|---|---|---|---|
| Contacted | 41,176 | 100% | 11.3% |
| Engaged (call >= 1 min) | 36,997 | 89.9% | 12.5% |
| Qualified (call >= 3 min) | 20,597 | 50.0% | 19.8% |
| Deep (call >= 5 min) | 11,248 | 27.3% | 27.8% |

Only 1 of 4,639 subscribers came from a call under a minute.

## Key insights
- **Diminishing returns on repeat calls:** conversion falls from 13.0% (1st call) to 5.5% for customers called 6+ times. These customers are 8.2% of the list, took 30.6% of call effort and gave 4.0% of subscribers.
- **Prior relationship:** previous-campaign successes convert at 65.1% vs 8.8% for customers with no prior outcome.
- **Timing:** May has 33.4% of volume at 6.4% conversion; March, September, October and December convert 44-51% on small volume.
- **Rates:** conversion is 45.7% when 3-month Euribor is under 1% and 4.8% when above 4%.
- **Channel:** cellular 14.7% vs landline 5.2%. Cellular is better in 7 of 10 months, but landline was used mostly in May and June, so part of the gap is timing.
- **Segments:** students 31.4%, retirees 25.3%, under-25s 24.0%, 65+ 47.3%; blue-collar 6.9%, services 8.1%.

## Recommendations
1. Cap attempts at 3-5 per customer (calls 1-3 produce about 88% of sales) and move the saved calls to fresh leads.
2. Call warm leads first: past successes, then prior contacts.
3. Prefer cellular numbers; A/B test shifting volume out of May.
4. Improve the first 60 seconds (script, training) and track the share of calls under 1 minute as a KPI.
5. Tailor offers for students, retirees and under-25s; review the pitch for blue-collar and services.
6. Time pushes for favourable rate environments.

## Limitations
Observational data, so gaps are associations, not causes. Call duration is only known after the call, so it diagnoses the funnel but cannot be used to choose whom to call. Small segments (March, December) should be tested before scaling. Funnel stages are defined by call length, not by separate pipeline steps.

## Files
- `funnel_analysis.ipynb`: full analysis (run from the repo root)
- `dashboard.html`: interactive dashboard (open in a browser; Chart.js loads from a CDN)
- `data/`: dataset and its description
- `linkedin_post.md`: draft post

Tools: Python (pandas, matplotlib), Chart.js. Dataset citation: S. Moro, P. Cortez and P. Rita, "A Data-Driven Approach to Predict the Success of Bank Telemarketing", Decision Support Systems, 2014.
