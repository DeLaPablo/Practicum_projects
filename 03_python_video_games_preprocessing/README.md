# Video Game Sales 2000–2013: Data Preparation and Preprocessing (Python)

**English** | [Русский](README.ru.md)

## Overview
Preparing historical video game sales data for further analysis of the gaming industry.

**Goal:** clean and structure the dataset, select the relevant period of 2000–2013 and add rating categories for later analysis.

**Data:** about 17 thousand games — title, platform, release year, genre, regional sales (North America, Europe, Japan and others), critic and user scores, age rating.

**What I did:**
- converted column names to snake_case and fixed data types;
- handled missing values: dropped some rows, filled sales with the mean of the "platform + year" group, left scores empty;
- found and removed explicit and implicit duplicates (after normalizing text values);
- selected the 2000–2013 slice;
- added user and critic score categories.

**Tools:** Python, pandas, Jupyter Notebook.

## Results
- The raw dataset had **16,956 rows** with incorrect types, missing values and duplicates. Preprocessing removed 512 rows (**about 3%**), leaving 16,444.
- The 2000–2013 period was selected for analysis: **12,781 rows** in the `df_actual` dataframe.
- Added the `user_score_category` and `critic_score_category` fields: high, medium and low score, plus "no score".
- **Top 7 platforms** by number of released games: PS2, DS, Wii, PSP, X360, PS3, GBA — Sony and Nintendo consoles lead.
- The data is clean and ready for further analysis.

## Files
- `video_games_preprocessing.ipynb` — notebook with the solution.
