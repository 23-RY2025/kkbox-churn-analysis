# KKBox Churn Analysis

Analysis of subscriber churn in a music streaming dataset: does price explain it, or is something else going on?

**Data:** KKBox churn dataset from Kaggle (not included here, per the competition rules):
https://www.kaggle.com/c/kkbox-churn-prediction-challenge

**Tools:** Python (pandas), Jupyter, Tableau Public. Requires pandas.

**Dashboard:** https://public.tableau.com/app/profile/aleena.ry/viz/KKBoxchurnbypriceandrenewaltype/Churnbypriceandrenewaltype

## Approach
1. Read the large transactions file in chunks and kept only users with a renewal label.
2. Kept each user's latest transaction and joined it to their churn label.
3. Compared churn rates by plan price (30-day plans only), then split by renewal type (auto-renew vs manual).
4. Excluded price groups with fewer than 1,000 users.

## Key findings
- Overall churn is about 6.4%.
- The 149 plan churned more than the 99 plan (6.4% vs 2.3%), but most of that gap came from manual-renew users.
- On the same plan, manual-renew users churned about 6-7x more than auto-renew users (about 26% vs about 4%).

## Recommendation
Test nudging new subscribers to turn on auto-renew before relying on price cuts.

## Limitations
- Association, not causation: users who choose auto-renew may simply be more committed.
- No explicit free-trial stage in the data; the first renewal is treated as conversion.
- Data is from 2017 and covers one service.

## Files
- `kkbox_churn_analysis.ipynb`: the full analysis
- `churn_by_price_and_renewal.csv`: summary table used for the Tableau chart
