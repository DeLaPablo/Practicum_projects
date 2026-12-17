# Startup Investments: Which Industry and How to Invest (Python)

**English** | [Русский](README.ru.md)

## Overview
The final project of a course module. A financial company working with venture investments is considering entering the startup market — buying companies and growing them.

**Goal:** use historical data to answer two questions — which industry is worth investing in and which type of funding fits it (as of 2015).

**Data:** a startup database of 54,294 companies with the amounts, types and dates of raised investments, plus statistics on returns by funding type.

**What I did:**
- preprocessing: cleaning and type conversion, date handling, removing empty duplicates, normalizing text values (without it, one market segment was recognized as several: 848 segments instead of 394);
- feature engineering: groups by funding duration, classification of segments into mass, mid-size and niche;
- outlier detection with the interquartile range method, separately for each segment;
- comparison of funding types by volume and popularity, market dynamics by year, segment growth and the share of returned funds.

**Tools:** Python, pandas, matplotlib, seaborn, Jupyter Notebook.

## Results
- Funding is distributed **extremely unevenly**: companies funded for more than a year (30% of the dataset) receive 62% of all money; 12% of market segments contain 89% of companies.
- From 2005 to 2013, total funding grew 4.9 times and the number of rounds 13.6 times: the typical round shrank from **$4.5M to $0.56M**. Money became available to more companies, but each got less.
- **Venture funding** is the only type that leads both in volume ($129B) and in the number of companies (18,820), and the only one whose share of returned funds grew five years in a row.
- In 2014 the market shrank by 40%, but 10 of 48 mass segments kept growing; the leader is **Medical (+171.6%)**.

**Recommendations:** industry — Medical, with Internet as a backup (high growth rate, three years of continuous growth, volume comparable to the leaders); funding type — venture investments.

## Files
- `startup_investment_research.ipynb` — notebook with the solution.
