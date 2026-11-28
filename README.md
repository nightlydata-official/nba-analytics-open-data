
# NBA Analytics Open Data (Hoops Nightly)

Weekly NBA on/off, injury impact, rest, travel and season simulation metrics. Updated every week from the live data on [hoopsnightly.com](https://hoopsnightly.com/data-license?utm_source=github).

Last update: **2026-11-23** · 13 tables · License: **CC BY 4.0**

## Tables

### on-off
On/off: team net rating with each player on and off the floor this season.

- `data/on-off-players.csv` (241 rows, 13 columns)

Live JSON: https://hoopsnightly.com/api/open?part=on-off

### injury-impact
Injury impact: expected wins with and without each injured or key player.

- `data/injury-impact-injured.csv` (86 rows, 20 columns)
- `data/injury-impact-mostValuable.csv` (60 rows, 20 columns)

Live JSON: https://hoopsnightly.com/api/open?part=injury-impact

### injury-wave
Injury wave: players out per team per day over the last weeks.

- `data/injury-wave-teams.csv` (30 rows, 7 columns)

Live JSON: https://hoopsnightly.com/api/open?part=injury-wave

### defense-vs-position
Defense vs position: what each team allows by position, and tonight's edges.

- `data/defense-vs-position-teams.csv` (30 rows, 70 columns)
- `data/defense-vs-position-tonight-edges.csv` (60 rows, 18 columns)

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

- `data/milestones-near.csv` (100 rows, 33 columns)
- `data/milestones-reached.csv` (12 rows, 15 columns)

Live JSON: https://hoopsnightly.com/api/open?part=milestones

### margin
Margin notes: the unusual statistical facts found each day.

- `data/margin.csv` (300 rows, 54 columns)

Live JSON: https://hoopsnightly.com/api/open?part=margin

### ledger
Ledger: graded NBA reporting claims (our verdict only).

- `data/ledger-claims.csv` (11 rows, 16 columns)
- `data/ledger-tracked.csv` (3 rows, 3 columns)

Live JSON: https://hoopsnightly.com/api/open?part=ledger

## How to cite

> Source: Hoops Nightly, hoopsnightly.com (CC BY 4.0)

You are free to use, share and adapt the data, including commercially, as long as you credit Hoops Nightly with a link to https://hoopsnightly.com.
Full terms: https://hoopsnightly.com/data-license

## Notes

- Metrics are computed by Hoops Nightly from public game data; definitions and methods are on https://hoopsnightly.com/methodology.
- Nested values are flattened to `parent.child` columns; lists are stored as JSON strings.
- Team and league names are used only to identify the teams; this dataset is independent and not affiliated with any league or team.
