# A/B Test of a New Recommendation Algorithm (Python, Statistics)

**English** | [Русский](README.ru.md)

## Overview
An entertainment app with an "infinite" feed of short videos earns money from an ad-free paid subscription and from showing ads to users without a subscription. The recommender systems team built a new algorithm that, in their view, shows users more interesting content.

**Goal:** calculate the A/B test parameters, check that the test was run correctly and evaluate whether the new algorithm improves engagement of new users.

**Data:** app user sessions — historical data for 11.08–23.09.2025 (~436 thousand sessions), the first day of the test (14.10.2025) and the full test period (14.10–02.11.2025).

**What I did:**
- exploratory analysis: dynamics of active and registered users, distribution of pages viewed in the first session;
- chose the target metric — the share of successful first sessions (4 or more pages viewed) — and estimated its baseline;
- calculated the sample size for a relative MDE (`statsmodels`, `NormalIndPower`) and the test duration based on historical traffic;
- monitored the test on its first day: group sizes, user overlap, group homogeneity by device and region;
- formulated hypotheses, proxy and guardrail metrics;
- evaluated the result with a one-sided z-test for proportions (α = 0.05) and assessed test sensitivity with a confidence interval for the difference.

**Tools:** Python, pandas, matplotlib, statsmodels, Jupyter Notebook.

## Results
- **Baseline of the target metric:** about **31%** of first sessions are successful; the metric is stable day to day (fluctuations within ~2 p.p.).
- **Test parameters:** to detect a 3% relative lift (from 30% to 30.9%) with α = 0.05 and power 0.8, the test needs **41,041 users per group**. The estimated duration is 9 days based on total traffic, but only new users enter the test, so actual recruitment would take about 19 days.
- **The test ran correctly:** group sizes differ by 0.74%, there is no user overlap, and the device and region structure matches (differences up to ~2 p.p.). Shares were calculated per unique user — calculating them per session produced a false regional skew of up to 6 p.p.
- **30,579 users took part in the test** (15,163 in group A, 15,416 in group B) — about 37% of the required sample, so the test is not sensitive enough to detect a 3% effect.
- **The new algorithm did not improve the metric:** the share of successful first sessions is 31.57% in group A and 31.47% in group B (a difference of −0.11 p.p.). Z-test: z = −0.198, **p-value = 0.578** — no grounds to reject the null hypothesis. The 95% confidence interval for the difference (from −1.15 to +0.94 p.p.) includes both zero and the target effect, so a 3% lift can be neither confirmed nor ruled out with this data.

**Recommendations:** do not roll out the algorithm in its current form — there is no evidence of improvement. If a 3% lift matters to the business, extend the test to ~41 thousand new users per group; in parallel, check proxy metrics and individual audience segments.

## Files
- `ab_test_recommendations.ipynb` — notebook with the solution.
