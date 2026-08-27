# Football Players Analytics Dashboard

An end-to-end data analytics project covering player and club data from Europe's top 5 football leagues (2023–2024 season) — from raw data cleaning in Python to an interactive dashboard in Power BI.

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi)
![Python](https://img.shields.io/badge/Python-Pandas-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

## Project Overview

The goal of this project was to take raw, messy player data sourced from Kaggle, clean and validate it with `pandas`, enrich it with club information, and build an interactive Power BI dashboard to explore player demographics across positions, ages, and clubs.

**Data source:** Kaggle — player and team data for Europe's top 5 leagues (2023–2024 season)

## Repository Structure

```
├── players.csv                  # Raw player data (as downloaded)
├── teams.csv                    # Raw team/club data
├── cleaned_players.csv          # Cleaned, merged dataset (output of the notebook)
├── main.ipynb                   # Data cleaning & preparation notebook
├── Football Players Analytics Dashboard.pbix   # Power BI dashboard
└── README.md
```

## Data Cleaning Process (Python / pandas)

The full process is documented step-by-step in [`main.ipynb`](./main.ipynb). Key steps:

1. **Type correction** — converted `date_of_birth` to a proper `datetime` type.
2. **Feature engineering** — derived an `age` column, using 2024 as the reference year (the dataset covers the 2023–2024 season).
3. **Outlier detection** — investigated players with implausible ages:
   - A 48-year-old midfielder was identified as a data quality issue and removed (`age <= 44` filter), since this age is essentially impossible in top-flight European football.
   - Removed a handful of records with `age <= 15` (including 2 rows with negative ages caused by future birth dates — a data entry error), since professional players under 16 don't realistically appear in these leagues.
4. **Enrichment** — merged in each player's club name and crest image URL from `teams.csv` via `team_id`, to support richer Power BI visuals.
5. **Sanity checks** — validated position counts and team-level player counts before exporting.
6. **Export** — saved the final cleaned dataset to `cleaned_players.csv`.

**Result:** 3,150 raw records → 3,146 clean, validated player records with no missing values or duplicates.

## Dashboard (Power BI)

The dashboard includes:

- **KPI card** — total distinct player count (squad size)
- **Bar chart** — average age by playing position
- **Bar chart** — number of players by position
- **Table** — sortable player list with name, position, age, and nationality
- **Slicer** — filter the entire dashboard by club
- **Club crest images** — pulled dynamically from each team's crest URL

## Key Findings

- The most common position across the dataset is **Defence**, followed by Midfield, Offence, and Goalkeeper.
- Squad size does not necessarily correlate with team success — some of the clubs with the largest rosters are not the highest-performing teams.
- Goalkeepers can typically continue playing in the top 5 leagues even past age 40, whereas this is rare for players in other positions.

## Tools & Skills Used

- **Python** (pandas) — data cleaning, type conversion, outlier detection, merging datasets
- **Power BI** — data modeling, DAX aggregations (Distinct Count, Average, Count), interactive visuals, custom Vega-Lite (Deneb) charts

## How to Reproduce

1. Clone this repo.
2. Open `main.ipynb` and run all cells to regenerate `cleaned_players.csv` from the raw files.
3. Open `Football Players Analytics Dashboard.pbix` in Power BI Desktop to explore the dashboard, or view the exported screenshots/PDF if you don't have Power BI installed.

> **Note:** the `.pbix` file references a local data source path. To refresh the data yourself, go to `File → Options and settings → Data source settings → Change Source`, and point it to your local copy of `cleaned_players.csv`.

## Author

- Alireza Fakhrian
- https://github.com/alireza-fakhrian