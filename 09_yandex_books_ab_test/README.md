# Yandex Books: Product Metrics, Hypothesis Testing and an Interface A/B Test (SQL, Python)

**English** | [Русский](README.ru.md)

## Overview
The final project of a course module, made up of three studies:
1. **SQL:** product metrics for the Yandex Books service — MAU of authors and titles, Retention, LTV and revenue per hour of reading.
2. **Python:** testing the hypothesis that users in Saint Petersburg read and listen more than users in Moscow.
3. **Python:** evaluating the correctness and results of an A/B test of a new interface for the BitMotion Kit online store.

**Goal:** calculate the service's key metrics, check whether the city affects user activity, and decide whether the new interface improves purchase conversion.

**Data:**
- the Yandex Books database for 01.09–11.12.2024 (PostgreSQL): listening and reading sessions, content, authors, cities;
- an export of activity hours for users in Moscow and Saint Petersburg for the same period;
- participants and events of the `interface_eu_test` A/B test from December 2020.

**What I did:**
- SQL queries: top authors and titles by MAU, daily cohort Retention, LTV by city, revenue per hour of reading;
- cleaned the sample for the hypothesis test: excluded users who appear in both cities; compared the distributions;
- one-sided Welch's t-test (α = 0.05);
- checked the A/B test setup: compliance with the spec, group overlap, participants of a competing test, duplicates and service events;
- set the analysis horizon to 7 days after registration; calculated the required sample size (`statsmodels`);
- one-sided z-test for proportions and a confidence interval for the effect.

**Tools:** SQL (PostgreSQL); Python: pandas, numpy, SciPy, statsmodels, matplotlib, seaborn; Jupyter Notebook.

## Results

### Yandex Books metrics (01.09–11.12.2024)
- **Top authors by MAU in November:** Andrey Usachev — 7,107, Liana Shnaider — 3,338, Igor Nosov — 3,063. The top 3 titles are children's audiobooks.
- **Retention of the December 2 cohort** (4,259 users): 63% return on day 1, the minimum is 47% on day 5 (a Saturday), then a plateau at about 52–54%; a weekly cycle is visible.
- **LTV for the period:** Moscow — 764.55 RUB (16,808 users), Saint Petersburg — 731.82 RUB (12,559 users).
- **Revenue per hour of reading is declining:** 61.70 RUB in September → 53.09 RUB in October → 51.04 RUB in November: reading hours grow faster than MAU.

### Moscow vs Saint Petersburg
- Excluded 244 users who appeared in both cities (488 rows), leaving 5,990 users in Moscow and 2,306 in Saint Petersburg.
- Average activity is 10.85 h and 11.26 h, with medians of about 0.9 h in both cities; the distribution is heavily right-skewed (maximum 857–979 h).
- One-sided Welch's t-test: **p-value = 0.33** — no grounds to reject the null hypothesis. According to this data, the city does not affect user activity.

### A/B test of the new interface
- Removed 36,318 duplicate events and `GLOBAL` service records; excluded all **887 participants of the competing** `recommender_system_test`.
- The analysis includes 4,952 users in group A and 5,011 in group B (a 1.18% difference). For an MDE of +3 p.p. at a 30% baseline, α = 0.05 and 80% power, **2,964 users per group** are needed — the sample is sufficient.
- 7-day purchase conversion: **A — 27.81%, B — 29.54%**, a lift of +1.73 p.p. (+6.2%).
- One-sided z-test: **p-value = 0.028** — the lift is statistically significant. However, the two-sided 95% confidence interval for the effect is from −0.05 to +3.51 p.p., and the one-sided lower bound is only +0.24 p.p.: the result is borderline, and the target lift of +3 p.p. was not reached.

**Recommendations:** the new interface can be considered for rollout after checking guardrail metrics and behavior in segments; adjust the expected effect to ~1.5–2 p.p.; to confirm it with confidence, extend or repeat the test.

## Files
- `sql_metrics.sql` — SQL queries for the Yandex Books product metrics.
- `yandex_books_ab_test.ipynb` — notebook with the hypothesis test and A/B test analysis.
- `requirements.txt` — libraries needed to run the notebook.
