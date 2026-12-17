# Online Game Monetization: "Secrets of Darkwood" (SQL)

**English** | [Русский](README.ru.md)

## Overview
A study of a fantasy MMORPG database: players, their characters and in-game purchases of epic items paid for with the "paradise petals" currency.

**Goal:** find out whether player and character attributes (above all, character race) affect purchases of in-game currency, and assess players' purchasing activity.

**Data:** the `fantasy` schema in PostgreSQL — tables of players, character races, in-game purchases and epic items.

**What I did:**
- calculated the share of paying players overall and by race;
- analysed the distribution of purchase amounts and found anomalous (zero-price) purchases;
- measured the popularity of epic items: share of sales and share of players who bought each item;
- solved an ad hoc task: tested the developers' hypothesis that playing as different races requires the same level of purchases.

**Tools:** SQL (PostgreSQL): CTEs, aggregate functions, `FILTER`, `JOIN`, subqueries; DBeaver.

## Results
- The share of paying players is **about 17.7%**; it barely differs between races (17–19%), so race has almost no effect on monetization.
- Players made **1.3 million purchases**. The mean purchase amount (525.7) is 7 times the median (74.9): the distribution is strongly right-skewed — most purchases are small, while rare large ones pull the mean up. 907 zero-price purchases (0.07%) were found and excluded from the analysis.
- Sales are concentrated in two items: **Book of Legends — 76.9% of purchases** (bought by 88% of players) and Bag of Holding — 20.8%. The third item accounts for only about 1%.
- **The developers' hypothesis is confirmed:** the share of buyers (60–63%) and of paying players (17–20%) is roughly the same across all races, with no significant imbalance.

**Recommendations:** develop and promote the most popular items, study high-spending players separately, and look for purchase drivers beyond character attributes — game progress, login frequency, level.

## Files
- `game_monetization_analysis.sql` — all project queries: exploratory analysis and the ad hoc task.
