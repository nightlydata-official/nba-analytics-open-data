
# NBA Analytics Open Data (Hoops Nightly)

Weekly NBA on/off, injury impact, rest, travel and season simulation metrics. Updated every week from the live data on [hoopsnightly.com](https://hoopsnightly.com/data-license?utm_source=github).

Last update: **2026-12-07** · 20 tables · License: **CC BY 4.0**

## Quick start

Python with pandas, reading straight from GitHub:

```python
import pandas as pd
base = "https://raw.githubusercontent.com/nightlydata-official/nba-analytics-open-data/main/data/"
df = pd.read_csv(base + "on-off-players.csv")
```

Hugging Face `datasets` (each table is a config):

```python
from datasets import load_dataset
ds = load_dataset("nightlydata/nba-analytics-open-data", "on-off-players")
```

## Where to get it

- GitHub: https://github.com/nightlydata-official/nba-analytics-open-data
- Hugging Face: https://huggingface.co/datasets/nightlydata/nba-analytics-open-data
- Kaggle: https://www.kaggle.com/datasets/nightlydata/nba-analytics-open-data
- Zenodo (monthly versions with a DOI): https://doi.org/10.5281/zenodo.24786127
- Live JSON API: https://hoopsnightly.com/api/open
- Column types and descriptions: `datapackage.json`

## Tables

### on-off
On/off: team net rating with each player on and off the floor this season.

- `data/on-off-players.csv` (236 rows, 14 columns)

Live JSON: https://hoopsnightly.com/api/open?part=on-off

### injury-impact
Injury impact: expected wins with and without each injured or key player.

- `data/injury-impact-injured.csv` (74 rows, 21 columns)
- `data/injury-impact-mostValuable.csv` (60 rows, 21 columns)

Live JSON: https://hoopsnightly.com/api/open?part=injury-impact

### injury-wave
Injury wave: players out per team per day over the last weeks.

- `data/injury-wave-teams.csv` (30 rows, 7 columns)

Live JSON: https://hoopsnightly.com/api/open?part=injury-wave

### defense-vs-position
Defense vs position: what each team allows by position, and tonight's edges.

- `data/defense-vs-position-teams.csv` (30 rows, 70 columns)
- `data/defense-vs-position-tonight-edges.csv` (24 rows, 17 columns)

Live JSON: https://hoopsnightly.com/api/open?part=defense-vs-position

### rest-and-travel
Rest and travel: back-to-backs, 3-in-4, 5-in-7, miles and time-zone changes per team.

- `data/rest-and-travel-teams.csv` (30 rows, 16 columns)

Live JSON: https://hoopsnightly.com/api/open?part=rest-and-travel

### simulator
Season simulator: rating, expected wins, 10th-90th percentile and playoff odds per team.

- `data/simulator-teams.csv` (30 rows, 40 columns)

Live JSON: https://hoopsnightly.com/api/open?part=simulator

### milestones
Milestones: career marks players are close to, and the ones reached.

- `data/milestones-near.csv` (104 rows, 33 columns)
- `data/milestones-reached.csv` (12 rows, 15 columns)

Live JSON: https://hoopsnightly.com/api/open?part=milestones

### margin
Margin notes: the unusual statistical facts found each day.

- `data/margin.csv` (300 rows, 59 columns)

Live JSON: https://hoopsnightly.com/api/open?part=margin

### ledger
Ledger: graded NBA reporting claims (our verdict only).

- `data/ledger-claims.csv` (13 rows, 16 columns)
- `data/ledger-tracked.csv` (4 rows, 3 columns)

Live JSON: https://hoopsnightly.com/api/open?part=ledger

### shot-dna
Shot DNA: field-goal attempts, FG% against the league average, share and league rank in five zones (restricted area, paint, mid-range, corner 3, above the break) per player and team, plus shot-diet twins.

- `data/shot-dna-league.csv` (5 rows, 4 columns)
- `data/shot-dna-teams.csv` (30 rows, 20 columns)
- `data/shot-dna-players.csv` (306 rows, 30 columns)
- `data/shot-dna-twins.csv` (24 rows, 4 columns)

Live JSON: https://hoopsnightly.com/api/open?part=shot-dna

### schedule-difficulty
Schedule Difficulty: every regular-season game scored 0-100 from back-to-backs, rest, road trips, miles, time zones and opponent strength; team ranks for the rest of the season and the next 14 days.

- `data/schedule-difficulty-tiers.csv` (5 rows, 3 columns)
- `data/schedule-difficulty-teams.csv` (30 rows, 18 columns)
- `data/schedule-difficulty-games.csv` (2460 rows, 13 columns)

Live JSON: https://hoopsnightly.com/api/open?part=schedule-difficulty

## How to cite
DOI: [10.5281/zenodo.24786127](https://doi.org/10.5281/zenodo.24786127) (Zenodo, always resolves to the latest version)


> Source: Hoops Nightly, hoopsnightly.com (CC BY 4.0)

You are free to use, share and adapt the data, including commercially, as long as you credit Hoops Nightly with a link to https://hoopsnightly.com.
Full terms: https://hoopsnightly.com/data-license

```bibtex
@dataset{nba_analytics_open_data,
  title     = {NBA Analytics Open Data (Hoops Nightly)},
  author    = {Hoops Nightly},
  year      = {2026},
  publisher = {Zenodo},
  url       = {https://hoopsnightly.com/data-license},
  doi       = {10.5281/zenodo.24786127}
}
```

## Notes

- Metrics are computed by Hoops Nightly from public game data; definitions and methods are on https://hoopsnightly.com/methodology.
- Nested values are flattened to `parent.child` columns; lists are stored as JSON strings.
- Team and league names are used only to identify the teams; this dataset is independent and not affiliated with any league or team.
