# A/B Test Design: confirming the retention targets

## Why a test
The analysis showed that At Risk + Cannot Lose Them buyers are worth about 1.4 times more per contact than Hibernating buyers, and that 134,320 cart abandoners are a large recoverable pool. All of it assumes the same response rate (2%, 5%, 10%) for every group, because the dataset has no contact or response records. Only an experiment can measure the real response rates and show how much revenue a campaign adds that would not have happened anyway (incremental revenue).

## Questions
1. Does a win-back message to At Risk + Cannot Lose Them buyers increase purchases compared with no message?
2. Does the same message do better or worse for Hibernating buyers?
3. Does a cart reminder recover abandoned carts?

## Design
Three experiments, each randomized 50/50 at the user level into a treatment group (gets the message) and a control group (gets nothing).

| Experiment | Population | Users available | Treatment | Control |
|---|---|---|---|---|
| A | At Risk + Cannot Lose Them | 12,863 | Win-back email: reminder of recently viewed items + one small offer | No message |
| B | Hibernating (random sample the same size as A) | 156,045 | Same email and offer as A | No message |
| C | Cart abandoners | 134,320 | Cart reminder email with the abandoned item | No message |

Using the same message in A and B makes the two segments directly comparable.

## Metrics
- **Primary metric:** purchase rate within 14 days of the message (share of users with at least one purchase).
- **Business metric:** incremental net revenue per contact = (average revenue per treated user - average revenue per control user) - cost per contact (sending cost + offer cost).
- **Guardrails:** unsubscribe and spam-complaint rate, discount cost against margin, average order value. Agree stop thresholds before launch.

## Sample size
Assumptions (to be replaced with the real baseline from the first week of data): 3% of control users purchase within 14 days, 5% of treated users do, 5% significance level (two-sided), 80% power.
- Needed: about **1,500 users per group** (treatment and control each).
- If the true lift is smaller (3% vs 4%): about **5,300 per group**.
- Experiment A has about 6,400 per group, so it can detect a 1-point lift. B and C have far more users than needed.

Recheck with a sample size calculator once the real baseline is known.

## Duration
14-day measurement window after sending, plus about one week for setup and one for analysis.

| Step | When |
|---|---|
| Rebuild segments with current data, check consent, randomize | Week 0 |
| Send messages, no changes during the test | Day 0 |
| Measure purchases | Days 0 to 14 |
| Analysis and decision | Week 3 |

Avoid launching during a large sale event (for example Black Friday), because purchase behavior is unusual then and the result may not generalize.

## Decision rules (set in advance)
1. **Ship a campaign** only if the purchase-rate difference has a 95% confidence interval above zero **and** incremental net revenue per contact is positive.
2. **Choose between At Risk and Hibernating** by incremental net revenue per contact. Because At Risk orders are worth 1.4 times more (420.94 vs 300.53), At Risk stays the better target as long as its lift is at least about 71% of Hibernating's lift. If Hibernating's lift is much higher, target Hibernating or both.
3. **Cart reminders (C)** are worth scaling if incremental revenue per contact exceeds the cost of sending and the offer.
4. If results are inconclusive, extend the test or enlarge the sample before deciding.

## Risks and limits
- **Consent (GDPR):** only contact users who agreed to marketing emails, and include an unsubscribe link. The consenting users may behave differently from all users.
- **Segment drift:** segments must be rebuilt at launch, since these ones come from October 2019.
- **Revenue is skewed:** a few very large orders can dominate revenue per user, so analyze with confidence intervals (for example bootstrap) and consider capping extreme orders.
- **Wholesale accounts** are excluded and handled through account management.
- **Cannibalization:** a discount may bring forward purchases that would have happened anyway. The control group measures this.

## What this test would tell us
The real response rates behind the 2%, 5%, and 10% scenarios, the incremental revenue per contact for each target, and whether the 1.4 times advantage of At Risk holds.