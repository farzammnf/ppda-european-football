# PPDA and team success in European football

Code for the article *Pressing-related defensive activity and team success across ten seasons of men's elite European club football: an analysis of passes allowed per defensive action*.

The study covers 976 team-seasons of 160 clubs in the Premier League, La Liga, Serie A, Bundesliga and Ligue 1 from 2015-16 to 2024-25 (18,011 matches).

## Contents

| Folder | Content |
|---|---|
| `notebooks/01_data_and_descriptives.ipynb` | Data checks, Tables 1, 3 and 4 |
| `notebooks/02_models.ipynb` | Mixed models, sensitivity analyses, Tables 2, 5 and 6 |
| `notebooks/03_figures.ipynb` | Data of Figures 3, 4 and 5 |
| `results/`, `figures/` | Output of the notebooks |

## How to run

Python 3.11. Save the data file as `data/team_seasons.xlsx` (see below) and run the notebooks in order; together they take less than a minute.

```
pip install -r requirements.txt
jupyter notebook
```

## Data

The data come from Hudl Wyscout under a commercial licence and cannot be shared here. Requests to access them should be directed to https://wyscout.hudl.com. The saved notebooks show the full output.

The notebooks expect one row per club and season, with averages per match, in these columns: League, Season, Team, PPDA, Possession (%), Points, Points per match, Goals scored, xG, Goals conceded, Goal difference, Shots against, Opponent passes, Defensive actions, Interceptions, Defensive duels won, Fouls, Sliding tackles, High recoveries, Most used formation.

## Notes

- The values in the data file are rounded to two decimals, so the last digit of some results can differ from the article.
- Wins are not in the data file, so the results for wins in Tables 3 and 5 are not reproduced.
- In Table 6, the data file has 68 team-seasons in 4-1-4-1 and 30 in 5-3-2 (67 and 31 in the article), so the estimates of the formations differ slightly.
- The confidence intervals of the formation means in Table 6 come from bootstrap samples, so they differ slightly from the article.

## Author

Farzam Manafzadeh
