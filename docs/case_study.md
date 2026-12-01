# Case Study: Where should a limited retention budget go?

I analysed 42.4 million e-commerce events to decide who to contact first and where in the funnel to act, and found that the obvious answers (the biggest segment, the strict funnel) were misleading.

## The problem
An online electronics and appliances store has a limited retention budget. Which customers are worth contacting, and where are valuable buyers lost between viewing, carting, and buying?

## Data and approach
- One month of events (October 2019): 42,448,764 rows; one row is one user action (view, cart, or purchase) on one product.
- Loaded into PostgreSQL, cleaned (duplicates, bad prices, bot-like users), then analysed with RFM segmentation, a user-level funnel, two hypothesis tests, an Excel cross-check, and a three-page Power BI dashboard.

## Three moments where the obvious answer was wrong

### 1. The funnel understated conversion
- **Before:** the strict view, cart, purchase funnel showed 202,739 purchasers, a 6.71% conversion.
- **What I found:** my RFM table had 347,118 buyers. 144,356 of them (41.6%) never triggered a cart event.
- **After:** about 11.5% of viewers actually bought. I reported both the strict funnel and the user paths. Cart abandoners (134,320 users) became a separate recovery pool.
- **Visual:** ![Funnel](../powerbi/Screenshots/1_funnel.png)

### 2. The biggest segment was not the best target
- **Before:** Hibernating is the largest segment (45% of buyers, 23.8% of revenue), so it looked like the biggest opportunity.
- **What I found:** one month of data makes early-October buyers look dormant, and each Hibernating buyer is worth about half the average (value index 0.5), against 2.5 for At Risk.
- **After:** I made At Risk + Cannot Lose Them the first target and tested the idea instead of assuming it.
- **Visual:** ![Segments](../powerbi/Screenshots/2_Segments.png)

### 3. A data-driven bot threshold instead of a guess
- **Before:** my first idea was a fixed cut-off, such as "more than 500 events".
- **What I found:** events per user had a median of 4 and a 99.9th percentile of 368, with a maximum of 7,436.
- **After:** I flagged users above 368 events who never added to the cart or bought, and excluded them without deleting any rows, so real heavy buyers stayed in.
- [Results of Bot Threshold](../sql/03_data_cleaning.sql)
p50_median = 4, this says 50% of all users have 4 or fewer events. p90_val = 34, this says 90% of all users have 34 or fewer events. p99_val = 141, this says 99% of all users  have 141 or fewer events. p999_val = 368, this says 99.9% of all users have 368 or fewer events. max_events = 7436, this says one user have a 7436 events which is extreme outlier.

## What I recommended
Contact At Risk + Cannot Lose Them first (about 1.4 times more value per contact than Hibernating at equal response rates, 21.05 vs 15.03 at 5%) and add a cart-abandonment reminder for the 134,320 abandoners (about 2.2M at a 5% recovery rate). Avoid a broad Hibernating campaign. **Hypothesis verdict: partly supported.**

## Limits and next step
Response rates are assumptions (no contact data), revenue is gross, and the data covers one month. I designed an A/B test to measure real response rates [`docs/ab_test_design.md`](ab_test_design.md).

## Links
[Dashboard](../powerbi/rfm_funnel_dashboard.pdf) · [Recommendation](recommendation.md) · [Hypothesis verdict](hypothesis_verdict.md) · [Messy-middle log](messy_middle_log.md)