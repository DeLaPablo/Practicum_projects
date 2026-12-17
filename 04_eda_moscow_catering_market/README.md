# Moscow Restaurant Market: Exploratory Data Analysis (Python)

**English** | [Русский](README.ru.md)

## Overview
An exploratory analysis of Moscow food service venues based on Yandex Maps and Yandex Business data for summer 2022 — for investors choosing the format and location of a new venue.

**Goal:** describe the market structure and find factors related to venue ratings and average check.

**Data:** 8,406 venues in two tables — venue features (category, district, opening hours, rating, chain status, seats) and prices (price category, average check, price of a cappuccino).

**What I did:**
- merged the datasets, analysed missing values, removed implicit duplicates and added an `is_24_7` feature for round-the-clock venues;
- analysed categories, administrative districts, chain vs independent venues, seating capacity and ratings;
- correlation analysis of ratings with a phi_k matrix;
- top 15 chains and average check by district;
- final conclusions and recommendations for the client.

**Tools:** Python, pandas, matplotlib, seaborn, phik, Jupyter Notebook.

## Results
- A typical Moscow venue is an **independent café** with about 75 seats, a rating of about 4.23 and an average check of about 750 RUB. Cafés, restaurants and coffee shops make up almost **70% of the market**.
- **The Central district is oversaturated:** 2,242 venues, 2.5 times more than any other district. Restaurants and bars, not cafés, lead in the center.
- Chains occupy standardizable niches: bakeries (61%), pizzerias (52%), coffee shops (51%); chains are least common among bars (22%) and canteens (28%).
- **Ratings barely depend** on the studied features: the strongest phi_k correlation, with price category, is only 0.22. Ratings are driven by cuisine, service and atmosphere, which are not in the data.
- The median check differs between districts **more than twofold** (from 450 to 1,000 RUB), but there is no simple "further from the center — cheaper" pattern.

**Recommendations:** consider the Western district as an alternative to the center (the same median check of 1,000 RUB with three times less competition); for an independent venue, choose formats with few chains; invest in food and service quality rather than relying on location or venue size.

## Files
- `moscow_catering_eda.ipynb` — notebook with the solution.
