# Customer Segmentation (RFM) & Funnel Drop-off Analysis (E-Commerce)

> **Status:** Complete. SQL analysis, hypothesis test, Excel cross-check, Power BI dashboard, recommendation, A/B test design and case study are all in this repo
> **Summary:** I analysed 42.4M e-commerce events in PostgreSQL to decide where a limited retention budget should go. Findings: At Risk + Cannot Lose Them buyers are worth about 1.4x more per contact than Hibernating (the largest segment), and 134,320 cart abandoners are a second recovery pool (about 2.2M at a 5% recovery rate). The hypothesis was *partly supported*, and I designed an A/B test to confirm real response rates.

> **Skills shown:** SQL (CTEs, window functions, percentiles, views), data cleaning, RFM segmentation, funnel analysis, hypothesis testing, Excel cross-check, Power BI (DAX, 3-page dashboard), A/B test design.

## Business Context & Problem Statement

**Business Question:**
A multi-category online electronics and appliances store operates with a limited retention budget. Which user segments generate the most revenue, and at which funnel stage (`view` → `cart` → `purchase`) and within which product categories are we losing the most valuable users?

**Primary Goal:**
Target At Risk + Cannot Lose Them first and fix the cart stage with abandonment reminders, with an estimated recoverable revenue based on stated assumptions.

## Core Project Hypothesis

**Hypothesis:** At Risk and Cannot Lose Them buyers are a higher-value, more efficient retention target per contact than Hibernating buyers. Hibernating is the largest segment, but it may partly reflect the one-month data window.

**What would have overturned it:**
- Hibernating shows similar or higher recoverable revenue per contact.
- At Risk buyers show little recent browsing.
- Their funnel drop-off is no worse than other segments.

**Status:** Tested. Verdict: **partly supported** (see below and [`docs/hypothesis_verdict.md`](docs/hypothesis_verdict.md)).

### Hypothesis Verdict

**Verdict: partly supported.** I tested whether At Risk and Cannot Lose Them buyers are a better retention target per contact than Hibernating buyers. At equal response rates they are worth about 1.4 times more per contact (average order value 420.94 vs 300.53), and they are slightly more active recently (41.1% vs 38.1% viewed or carted in the last two weeks). The advantage is modest: Hibernating would match it with a response rate of about 7% against 5%. In total, Hibernating (about 2.34M at a 5% response rate) and the 134,320 cart abandoners (about 2.18M) hold far more recoverable revenue than At Risk + Cannot Lose Them (about 0.27M), so the segment advantage matters only under a limited contact budget. The dataset has no contact or response records, so the real win-back rates must be confirmed with a live A/B test.

## Key Findings 

- **Funnel:** 3,020,723 viewers, 336,961 carted, 202,739 bought via the cart. 41.6% of buyers have no cart event, so the strict funnel shows 6.71% conversion while about 11.5% of viewers actually bought.
- **Segments:** Hibernating is the largest segment (45% of buyers, 23.8% of revenue) but partly reflects the one-month window. Champions are 4% of buyers and 20.9% of revenue. 348 wholesale-like accounts bring 6.3% of revenue.
- **Two recovery levers:** At Risk + Cannot Lose Them (12,863 buyers) are the best target per contact, and 134,320 cart abandoners hold about 2.2M at a 5% recovery rate.
- **Final recommendation:** Contact At Risk + Cannot Lose Them first (about 1.4 times more value per contact than Hibernating) and add a cart-abandonment reminder for the 134,320 users who carted and never bought (about 2.2M at a 5% recovery rate). Avoid a broad Hibernating campaign, and confirm real response rates with an A/B test. Details: [`docs/recommendation.md`](docs/recommendation.md).
- **Next step:** See ['docs/ab_test_design.md'](docs/ab_test_design.md).
- **Case study:** ['docs/case_study.md'](docs/case_study.md)

## Dashboard

![Funnel page: where users drop off](powerbi/Screenshots/1_funnel.png)

![Segments page: who is worth keeping](powerbi/Screenshots/2_Segments.png)

![Hypothesis page: verdict and evidence](powerbi/Screenshots/3_hypothesis.png)

Files: [`powerbi/rfm_funnel_dashboard.pbix`](powerbi/rfm_funnel_dashboard.pbix) (opens in Power BI Desktop; it connects to a local PostgreSQL database, so refreshing needs that database) and a [PDF export](powerbi/rfm_funnel_dashboard.pdf).

## Dataset

- **Source:** eCommerce behavior data from multi category store (Kaggle, by Michael Kechinov), provided by REES46 Marketing Platform.
- **Period:** October 2019 (one month).
- **Size:** 42.4M raw event records.
- **Structure:** One row = one event (a user acting on a product at a specific time). Event types: `view`, `cart`, and `purchase`.

## Scope & Data Limitations

- **Temporal window:** The data covers strictly one month. Activity before this period is not visible, so "new" users may include returning customers, and true long-term purchase frequency is understated.
- **Segment handling:** Users who never completed a purchase are excluded from standard RFM scoring (they have no Monetary value) but are kept in the funnel analysis as a distinct "Never Purchased" group.
- **Financial metric:** Recommendations are evaluated on gross revenue impact only, because product costs and profit margins are not present in the event data.
- **Category data:** A large share of events has no category code. These are labelled `uncategorized` and form the largest group (about 1.5M viewers), so category-level findings cover only the rest of the store.
- **Cart tracking:** 41.6% of buyers have no cart event, and apparel has no cart events at all. The data can't say why (a buy-now path, carts created before October, or tracking gaps), so both the strict funnel and the user-path breakdown are reported.
- **Device and channel:** The dataset has no device or channel columns, so the funnel is split by product category instead.
- **Recoverable revenue:** Response and recovery rates (2%, 5%, 10%) are assumptions, because the dataset has no contact or response data. Dashboard page 3 uses values copied from SQL outputs.
- **Orders:** The data has no order ID or quantity, so a purchase session is used as a proxy for an order (it can slightly understate frequency).

## Tools

PostgreSQL (SQL: CTEs, window functions) · Excel (pivot cross-check) · Power BI (dashboard)

## Project Structure

```
/docs       Messy-Middle log, data dictionary, hypothesis verdict, recommendation, A/b test design, case study
/excel      Excel pivot cross-check workbook, segment reconciliation sheet and screenshot
/powerbi    Dashboard (.pbix), PDF export and screenshots
/sql        SQL scripts, run in order (01 to 18)
```
The raw dataset is not stored in this repo because of its size. Download it from the link [Dataset clickable Link](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store?select=2019-Oct.csv)

## Messy-Middle Log

See [`docs/messy_middle_log.md`](docs/messy_middle_log.md) for assumptions, mistakes caught, and trade-offs made during the analysis.

## Author

Sanjay Sathyamangala Darshan, aspiring data analyst - [LinkedIn](https://www.linkedin.com/in/sanjay-sathyamangala-darshan-4ba261206/)

