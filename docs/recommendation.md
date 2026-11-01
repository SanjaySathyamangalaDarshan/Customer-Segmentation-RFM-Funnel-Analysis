# Recommendation: where to spend the retention budget

## Decision
With a limited retention budget, who should be contacted first, and where in the funnel should we act?

## Recommendation
1. **Contact At Risk + Cannot Lose Them first** (12,863 buyers, 9.9% of revenue, average order value 420.94). At equal response rates each contact is worth about 1.4 times more than a Hibernating contact (21.05 vs 15.03 at a 5% response rate). About 78% of them bought through the cart, so cart-based messages (saved cart, price drop) can reach them.
2. **Fix the cart stage with a cart-abandonment reminder** (134,320 users carted and never bought; 39.8% of cart users). This is the largest recoverable pool. Start where the most carts are lost: smartphones (about 76,000 abandoned carts) and items priced 165 and above.
3. **Do not run a broad Hibernating campaign.** It is the largest segment (45% of buyers, 23.8% of revenue) but earns less per order (301), and part of its size is a one-month window effect. Test it on a small sample only.
4. **Handle two groups outside win-back campaigns:** Wholesale Key Accounts (348 accounts, 6.3% of revenue, about 41,900 each) need account management, and Champions (13,955 buyers, 20.9% of revenue) need loyalty retention, not win-back.

## Estimated recoverable revenue (scenarios, not forecasts)
| Response rate | At Risk + Cannot Lose Them | Cart abandoners | Both levers |
|---|---|---|---|
| 2% | about 0.11M | about 0.87M | about 0.98M |
| 5% | about 0.27M | about 2.18M | about 2.45M |
| 10% | about 0.54M | about 4.35M | about 4.89M |

The two groups do not overlap (abandoners never bought; At Risk buyers did). Hibernating would add about 2.34M at 5%, but each contact earns less (15.03 per contact).

## What would change this recommendation
- Hibernating buyers respond at about 7% or more while At Risk responds at 5% (they then match per contact).
- Cart abandoners respond much worse than dormant buyers.

## Limits
Response rates are assumptions (the data has no contact or response records), revenue is gross, and the data covers one month. The hypothesis was formed from the same data used to check it.

## Next step
Run an A/B test to measure the real response rates (design in `docs/ab_test_design.md`).