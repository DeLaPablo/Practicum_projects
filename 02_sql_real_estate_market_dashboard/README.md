# Real Estate Market of Saint Petersburg and Leningrad Region (SQL + Dashboard)

**English** | [Русский](README.ru.md)

## Overview
An analysis of apartment sale listings for a real estate agency planning to enter the Saint Petersburg and Leningrad Region market.

**Goal:** find the most attractive property segments by listing activity time and identify market seasonality to plan the business strategy and marketing campaigns.

**Data:** the `real_estate` schema in PostgreSQL — listings (publication dates, days on market, price), apartment features (area, rooms, balconies, number of floors, ceiling height), cities and settlement types.

**What I did:**
- initial data exploration: table sizes, duplicates, referential integrity, missing values;
- outlier filtering at the 99th percentile;
- ad hoc task 1: segmented listings by days on market (1–30, 31–90, 91–180, 181+ days) and compared property features in Saint Petersburg and the region;
- ad hoc task 2: monthly seasonality of listing publications and removals;
- an interactive Yandex DataLens dashboard with filters for business users.

**Tools:** SQL (PostgreSQL): CTEs, window functions, `PERCENTILE_DISC`, `CASE`; DBeaver; Yandex DataLens.

**Dashboard:** https://datalens.yandex/n2kz9oridvnq7

## Results
- Most listings either stay up **for more than six months** (31% in both Saint Petersburg and the region) or are removed within 1–3 months.
- **Larger properties** take longer to sell: in Saint Petersburg the average area grows from 54.7 m² (1–30 days) to 65.8 m² (181+ days). Price per square meter is only weakly related to time on market.
- Saint Petersburg is more expensive and has taller buildings than the region: **109–115 thousand RUB/m² vs 67–72 thousand RUB/m²**, 11–13 floors vs 7–8.
- The market is most active **in autumn (September–November)**: this is the peak for both publications (November — 11.2%) and removals (October — 10.3%). January and May have the fewest publications.
- Price per square meter and area change only slightly by month: seasonality shows up in the number of deals, not in property features.

**Recommendations:** launch advertising campaigns for sellers in late summer and early autumn; for large apartments, which take longer to sell, plan pricing and promotion separately for the peak months.

## Files
- `01_data_exploration.sql` — initial exploration and data quality checks.
- `02_adhoc_analysis.sql` — ad hoc tasks: listing activity time and seasonality.
