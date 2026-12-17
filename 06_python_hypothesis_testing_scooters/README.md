# GoFast Scooter Rental: Testing Product Hypotheses (Python, Statistics)

**English** | [Русский](README.ru.md)

## Overview
An analysis of one year of data from the GoFast scooter rental service: user demographics, riding behavior, revenue and the benefit of a paid subscription.

**Goal:** check whether the Ultra subscription is more profitable for the service than the free Free plan, and evaluate product ideas — a discount for long rides and a surcharge for exceeding a distance threshold.

**Data:** three tables — users (age, city, subscription type), 18,068 rides (distance, duration, date) and tariffs (price per minute, start fee, subscription fee).

**What I did:**
- preprocessing: data types, ride month, duplicate removal, rounding duration up to whole minutes (billing is per minute);
- exploratory analysis: cities, share of subscribers, age, ride duration distribution;
- calculated monthly revenue per user using the tariff formula;
- tested three hypotheses with t-tests (one-sample and independent samples, α = 0.05);
- modeled ride duration and distance with a normal distribution (CDF, PPF).

**Tools:** Python, pandas, matplotlib, SciPy (`scipy.stats`), Jupyter Notebook.

## Results
- **54%** of users ride without a subscription, **46%** with Ultra. The average ride lasts 17.8 minutes; half of all rides take 14–22 minutes.
- **Subscribers ride longer:** 18.6 vs 17.4 minutes, p < 0.001. The difference is significant but small — about a minute.
- **Subscribers' rides do not exceed the 3,130 m that is optimal for wear:** p = 0.92, no grounds to conclude otherwise.
- **Subscribers bring more revenue:** 359 vs 322 RUB per month (**+11%**), p < 0.001.
- Rides longer than 30 minutes are only **about 2%**, while 20–30-minute rides are **about 38%**. 90% of rides are shorter than **4.5 km**.

**Recommendations:** develop the Ultra subscription; tie subscriber promotions to 20–30-minute rides rather than to rare rides over 30 minutes; use 4.5 km as a reference threshold for a distance surcharge.

## Files
- `scooter_subscription_hypotheses.ipynb` — notebook with the solution.
