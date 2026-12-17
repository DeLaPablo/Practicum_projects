# "Vsyo.iz.kafe" Food Delivery: Key Metrics and Dashboard (SQL, DataLens)

**English** | [Русский](README.ru.md)

## Overview
Calculation and visualization of the key business metrics of a food delivery service in Saransk for May–June 2021, plus an analytical memo with hypotheses and recommendations.

**Goal:** assess the state of the customer base and revenue, and decide which hypotheses to test first.

**Data:** the `rest_analytics` schema in PostgreSQL — user events in the app (visits, orders, revenue, commission), cities, partner restaurants and dishes.

**Metrics:** DAU (customers who placed an order), Conversion Rate, average check (the service's commission per order), LTV of restaurants and dishes, first-week Retention Rate — overall and by monthly cohort.

**Tools:** SQL (PostgreSQL): CTEs, window functions, `FILTER`, `DATE_TRUNC`, `CASE`; Yandex DataLens: QL charts and a dashboard with an analytical memo.

**Dashboard:** https://datalens.yandex/sow9s2erkaqqb

## Results
- **DAU is unstable and not growing:** from 17 to 85 customers per day, about 48 on average; in the last week of June it fell to 26–33, roughly half of the mid-month level.
- **Conversion is relatively stable** (0.18–0.43, about 0.29 on average): with DAU falling, audience inflow is the first thing to investigate.
- **The average check grew by 8.7%** (135.88 → 147.66 RUB) while orders grew by 5.4%. The source of growth is a hypothesis that needs to be checked by breaking it down by restaurant and dish.
- **Most customers are lost on the first day:** 13.8% of new customers return on day 1 and 3.7% on day 5. The June cohort retains worse than the May one: 2.5% vs 4.6% on day 7.
- **Revenue is highly concentrated:** out of 21 partner restaurants, the two leaders account for **54.4% of LTV** (27% each).
- **Data quality issue:** dish labels contradict dish names (broccoli is labeled as a meat and fish dish), so no conclusions about the menu mix can be drawn from them.

**Recommendations:** first, stabilize traffic and find the cause of the late-June drop; in parallel, set a target Retention Rate and find out why the June cohort performs worse; fix the dish labels; reduce dependence on the two leading restaurants.

## Files
- `01_dau.sql` — DAU: customers who placed an order, by day.
- `02_conversion_rate.sql` — conversion to order, by day.
- `03_average_order_value.sql` — average check by month.
- `04_ltv_top3_restaurants.sql` — top 3 restaurants by LTV.
- `05_ltv_top2_share.sql` — the two leaders' share of total LTV.
- `06_ltv_top5_dishes.sql` — top 5 dishes by LTV in the leading restaurants.
- `07_retention_first_week.sql` — first-week Retention Rate.
- `08_retention_cohorts.sql` — Retention Rate for the May and June cohorts.
