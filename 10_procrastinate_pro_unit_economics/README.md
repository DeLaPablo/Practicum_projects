# Procrastinate Pro+: Unit Economics and Payback of Acquisition Channels (Python)

**English** | [Русский](README.ru.md)

## Overview
Procrastinate Pro+ is an app with entertainment content: videos, podcasts and blogs. At the start of summer it added sports content, and the marketing strategy was adjusted for the launch. Interest in the product grew, but revenue stopped keeping pace with acquisition spend. Under the business model, user acquisition must pay back within 28 days.

**Goal:** analyse the product's unit economics over the first 28 days, find the cause of revenue stagnation, determine which channels pay back, and give recommendations to the marketing team.

**Data:** visits, purchases and daily ad spend for 01.04–30.11.2024 — about 162 thousand sessions and 75 thousand users, 34 thousand purchases, 4 paid acquisition channels.

**What I did:**
- preprocessing and data checks: types, missing values, duplicates, session consistency;
- user profiles: date and channel of the first session, each user's CAC from the channel's daily spend (total CAC reconciled with total spend), daily lifetime of events and purchases;
- analysis horizon: LTV and ROI include only users with a full 28 days of observation;
- engagement: DAU, MAU and Stickiness — for the product overall and by channel;
- 28-day CAC, LTV and ROI by monthly cohort, then by weekly cohort and channel, together with purchase conversion and rolling retention on days 14–28;
- weekly spend dynamics by channel;
- 10-week ROI heatmaps for channels that did not pay back, and the payback week of each cohort.

**Tools:** Python: pandas, numpy, matplotlib, seaborn; Jupyter Notebook.

## Results
- **Interest in the product is growing.** From April to November, MAU grew by about 55% (from 9,069 to 14,097), average DAU almost 1.8 times, and Stickiness from 5.3% to 6.2% after the sports content launch.
- **Payback dropped starting in June.** The April and May cohorts paid back within 28 days (ROI of about +11%). From June, average CAC grew from 0.73 to 1.32 (+80%), while 28-day LTV grew only from 0.82 to 1.20 (+45%), and ROI turned negative for almost all monthly cohorts (from −6% to −12%).
- **The budget moved to expensive channels.** TipTop and FaceBoom account for 85% of spend. From June, TipTop's share grew from 23% to 49%, while the share of the most efficient channel, RocketSuperAds, fell from 26% to 8%.

| Channel | Share of users | CAC | 28-day LTV | Retention, days 14–28 | 28-day ROI |
|---|---|---|---|---|---|
| FaceBoom | 38% | 1.11 | 0.53 | 1.3% | −52% |
| TipTop | 24% | 1.83 | 1.86 | 20.0% | +2% (−4% from June) |
| RocketSuperAds | 19% | 0.64 | 1.47 | 10.0% | +130% |
| MediaTornado | 19% | 0.26 | 0.42 | 10.3% | +60% |

- **FaceBoom does not pay back even in 10 weeks:** none of the 25 weekly cohorts broke even, the best result is −31%. Purchase conversion is normal (about 11%), but users almost never come back, and ROI stops growing after 2–3 weeks.
- **TipTop pays back, but more and more slowly.** The channel has the most engaged audience: from June, retention grew to 23% and conversion to 12%. But after the budget increase, CAC grew 2.7 times (from 0.81 to 2.17), and the median payback period went from 2 to 4 weeks, and from late August to 5–7 weeks — beyond the 28-day target.

**Recommendations:** cut or pause spending on FaceBoom and re-test the channel with different targeting; reduce TipTop's budget to a level where CAC returns to its previous values; restore and gradually increase the budget of the profitable RocketSuperAds and MediaTornado channels while keeping CAC under control; track ROI by weekly cohort and channel every week.

## Files
- `procrastinate_pro_unit_economics.ipynb` — notebook with the solution.
- `requirements.txt` — libraries needed to run the notebook.
