
# NBA Analytics Open Data (Hoops Nightly)

Weekly NBA on/off, injury impact, rest, travel and season simulation metrics. Updated every week from the live data on [hoopsnightly.com](https://hoopsnightly.com/data-license?utm_source=github).

Last update: **2026-12-28** · 44 tables · License: **CC BY 4.0**

## Quick start

Python with pandas, reading straight from GitHub:

```python
import pandas as pd
base = "https://raw.githubusercontent.com/nightlydata-official/nba-analytics-open-data/main/data/"
df = pd.read_csv(base + "injury-wave-teams.csv")
```

Hugging Face `datasets` (each table is a config):

```python
from datasets import load_dataset
ds = load_dataset("nightlydata/nba-analytics-open-data", "injury-wave-teams")
```

## Where to get it

- GitHub: https://github.com/nightlydata-official/nba-analytics-open-data
- Hugging Face: https://huggingface.co/datasets/nightlydata/nba-analytics-open-data
- Kaggle: https://www.kaggle.com/datasets/nightlydata/nba-analytics-open-data
- Zenodo (monthly versions with a DOI): https://doi.org/10.5281/zenodo.24786127
- Live JSON API: https://hoopsnightly.com/api/open
- Column types and descriptions: `datapackage.json`

## Tables

### injury-wave
Injury wave: players out per team per day over the last weeks.

- `data/injury-wave-teams.csv` (30 rows, 7 columns)

Live JSON: https://hoopsnightly.com/api/open?part=injury-wave

### defense-vs-position
Defense vs position: what each team allows by position, and tonight's edges.

- `data/defense-vs-position-teams.csv` (30 rows, 70 columns)
- `data/defense-vs-position-tonight-edges.csv` (24 rows, 17 columns)

Live JSON: https://hoopsnightly.com/api/open?part=defense-vs-position

### on-off
On/off: team net rating with each player on and off the floor this season.

- `data/on-off-players.csv` (235 rows, 14 columns)

Live JSON: https://hoopsnightly.com/api/open?part=on-off

### margin
Margin notes: the unusual statistical facts found each day.

- `data/margin.csv` (300 rows, 65 columns)

Live JSON: https://hoopsnightly.com/api/open?part=margin

### rest-and-travel
Rest and travel: back-to-backs, 3-in-4, 5-in-7, miles and time-zone changes per team.

- `data/rest-and-travel-teams.csv` (30 rows, 16 columns)

Live JSON: https://hoopsnightly.com/api/open?part=rest-and-travel

### injury-impact
Injury impact: expected wins with and without each injured or key player.

- `data/injury-impact-injured.csv` (91 rows, 21 columns)
- `data/injury-impact-mostValuable.csv` (60 rows, 21 columns)

Live JSON: https://hoopsnightly.com/api/open?part=injury-impact

### ledger
Ledger: graded NBA reporting claims (our verdict only).

- `data/ledger-claims.csv` (16 rows, 16 columns)
- `data/ledger-tracked.csv` (4 rows, 3 columns)

Live JSON: https://hoopsnightly.com/api/open?part=ledger

### milestones
Milestones: career marks players are close to, and the ones reached.

- `data/milestones-near.csv` (87 rows, 34 columns)
- `data/milestones-reached.csv` (12 rows, 15 columns)

Live JSON: https://hoopsnightly.com/api/open?part=milestones

### simulator
Season simulator: rating, expected wins, 10th-90th percentile and playoff odds per team.

- `data/simulator-teams.csv` (30 rows, 40 columns)

Live JSON: https://hoopsnightly.com/api/open?part=simulator

### shot-dna
Shot DNA: field-goal attempts, FG% against the league average, share and league rank in five zones (restricted area, paint, mid-range, corner 3, above the break) per player and team, plus shot-diet twins.

- `data/shot-dna-league.csv` (5 rows, 4 columns)
- `data/shot-dna-teams.csv` (30 rows, 20 columns)
- `data/shot-dna-players.csv` (338 rows, 30 columns)
- `data/shot-dna-twins.csv` (23 rows, 4 columns)

Live JSON: https://hoopsnightly.com/api/open?part=shot-dna

### schedule-difficulty
Schedule Difficulty: every regular-season game scored 0-100 from back-to-backs, rest, road trips, miles, time zones and opponent strength; team ranks for the rest of the season and the next 14 days.

- `data/schedule-difficulty-tiers.csv` (5 rows, 3 columns)
- `data/schedule-difficulty-teams.csv` (30 rows, 18 columns)
- `data/schedule-difficulty-games.csv` (2460 rows, 17 columns)

Live JSON: https://hoopsnightly.com/api/open?part=schedule-difficulty

### coaches
One row per head coach (30) this season: timeout and ATO play results, challenges, rotation depth and closing lineups, clutch record and net rating, wins above talent-and-schedule expectation and the 0-100 hot seat estimate (our estimate, not odds); column glossary at /methodology#coaches.

- `data/coaches-coaches.csv` (30 rows, 91 columns)

Live JSON: https://hoopsnightly.com/api/open?part=coaches

### power-rankings-history
One row per team per day since September 2026: our power ranking (rank and score), with the record and last-ten form it was built on.

- `data/power-rankings-history.csv` (3150 rows, 8 columns)

Live JSON: https://hoopsnightly.com/api/open?part=power-rankings-history

### simulator-history
Every morning's run of our 2026-27 season simulator, one row per team per day: our team rating, expected wins, 10th-90th percentile wins and the chance of each playoff outcome.

- `data/simulator-history.csv` (3270 rows, 21 columns)

Live JSON: https://hoopsnightly.com/api/open?part=simulator-history

### injury-impact-history
Every morning's Injury Impact run, one row per rotation player per day: share of minutes, on/off strength, injury status and his team's expected wins and top-6 odds with and without him.

- `data/injury-impact-history.csv` (27521 rows, 15 columns)

Live JSON: https://hoopsnightly.com/api/open?part=injury-impact-history

### awards-ladder-history
Our weekly awards ladder: the top candidates for MVP, Rookie, Defensive Player, Sixth Man, Most Improved and Coach of the Year, with our index score, every week since November 2026.

- `data/awards-ladder-history.csv` (180 rows, 8 columns)

Live JSON: https://hoopsnightly.com/api/open?part=awards-ladder-history

### game-flow
One row per game since October 2025 (regular season, NBA Cup final and playoffs): biggest leads, lead changes, ties, best run, the winner's lowest win probability and the home margin at the end of every minute, rebuilt from the play-by-play.

- `data/game-flow.csv` (1792 rows, 22 columns)

Live JSON: https://hoopsnightly.com/api/open?part=game-flow

### team-game-ratings
One row per team per 2026-27 game: possessions counted from our play-by-play, pace, offensive, defensive and net rating, and net rating without garbage time.

- `data/team-game-ratings.csv` (922 rows, 19 columns)

Live JSON: https://hoopsnightly.com/api/open?part=team-game-ratings

### team-quarter-ratings
How every team plays in the first, second, third and fourth quarter and in overtime this 2026-27 regular season: possessions, offensive, defensive and net rating, garbage time excluded.

- `data/team-quarter-ratings.csv` (143 rows, 10 columns)

Live JSON: https://hoopsnightly.com/api/open?part=team-quarter-ratings

### comeback-teams
For all 30 teams, current and previous regular season: games after trailing by 10 and how many they won, games after leading by 10 and how many they lost, and their record and last-five-minute margin in close games.

- `data/comeback-teams.csv` (30 rows, 13 columns)

Live JSON: https://hoopsnightly.com/api/open?part=comeback-teams

### lead-safety
How often a team ahead by at least 5, 10, 15, 20 or 25 points at the end of the first quarter, at halftime, after three quarters, with 6 and with 2 minutes left went on to win, from every regular-season game we have.

- `data/lead-safety.csv` (25 rows, 6 columns)

Live JSON: https://hoopsnightly.com/api/open?part=lead-safety

### back-to-back-teams
Every team's record on the second night of a back-to-back against its record with rest, over the current and previous regular season, with this season's back-to-backs apart.

- `data/back-to-back-teams.csv` (30 rows, 10 columns)

Live JSON: https://hoopsnightly.com/api/open?part=back-to-back-teams

### back-to-back-players
Every rotation player with 10 or more back-to-backs: how often he missed the second night against other games, and for regular shooters his true shooting on the second night against with rest.

- `data/back-to-back-players.csv` (244 rows, 15 columns)

Live JSON: https://hoopsnightly.com/api/open?part=back-to-back-players

### wins-lost
Every player absence of the 2026-27 season with what it has already cost his team: games missed, his value per game in wins and the wins lost so far.

- `data/wins-lost.csv` (135 rows, 8 columns)

Live JSON: https://hoopsnightly.com/api/open?part=wins-lost

### injury-notice-teams
Every team's injury-report grade: of its rotation players' absences, how many were listed out a day ahead, on game day or never, with a 0-100 notice score and a letter grade.

- `data/injury-notice-teams.csv` (30 rows, 10 columns)

Live JSON: https://hoopsnightly.com/api/open?part=injury-notice-teams

### injury-notice-absences
Every game a rotation player missed this season, with how long before tip-off our injury log saw him ruled out: a day ahead, on game day (with the hours) or never.

- `data/injury-notice-absences.csv` (1813 rows, 14 columns)

Live JSON: https://hoopsnightly.com/api/open?part=injury-notice-absences

### five-man-units
Every five-man unit with 200 or more possessions this 2026-27 regular season, from our own play-by-play reconstruction: net rating, net rating without garbage time and in close games.

- `data/five-man-units.csv` (94 rows, 18 columns)

Live JSON: https://hoopsnightly.com/api/open?part=five-man-units

### real-net-teams
All 30 teams' net rating with and without garbage time, the share of their possessions played in garbage time and how they did in it.

- `data/real-net-teams.csv` (30 rows, 7 columns)

Live JSON: https://hoopsnightly.com/api/open?part=real-net-teams

### duos
Every pair of teammates with 100 or more minutes together this 2026-27 regular season, garbage time excluded: possessions, points, offensive, defensive and net rating, from our own play-by-play reconstruction.

- `data/duos.csv` (1325 rows, 14 columns)

Live JSON: https://hoopsnightly.com/api/open?part=duos

### starting-fives
Every starting five each team has used this 2026-27 regular season, with how many games it started and its record, plus each team's number of different fives and changes from one game to the next.

- `data/starting-fives.csv` (327 rows, 15 columns)

Live JSON: https://hoopsnightly.com/api/open?part=starting-fives

### clutch-players
Every player with 40 or more clutch field-goal attempts over the current and previous regular season: makes, threes, free throws, turnovers, points and effective field-goal % in the clutch against the rest of the game.

- `data/clutch-players.csv` (78 rows, 17 columns)

Live JSON: https://hoopsnightly.com/api/open?part=clutch-players

### clutch-go-ahead-shots
Every player who has taken a shot to tie or take the lead in the last 24 seconds, over the current and previous regular season: attempts, makes and threes.

- `data/clutch-go-ahead-shots.csv` (197 rows, 11 columns)

Live JSON: https://hoopsnightly.com/api/open?part=clutch-go-ahead-shots

### shot-distance-curve
League field-goal percentage and share of attempts for every foot of distance from the basket (40 feet and beyond pooled), twos and threes apart, for the current and previous regular season.

- `data/shot-distance-curve.csv` (90 rows, 7 columns)

Live JSON: https://hoopsnightly.com/api/open?part=shot-distance-curve

### player-percentiles
Every qualified player's percentile among guards, forwards or centers, and among all qualified players, in points, rebounds, assists, threes, steals, blocks, true shooting and usage, the same ranks the player pages cite.

- `data/player-percentiles.csv` (382 rows, 25 columns)

Live JSON: https://hoopsnightly.com/api/open?part=player-percentiles

### player-game-impact
One row per player per game: possessions on the floor counted by us, his team's net rating with him on and off the floor that night, the on/off swing, the same without garbage time, and the A+ to F grade our desk gave him in the recap. Every number is a Hoops Nightly output under CC BY 4.0; official box-score statistics are deliberately not included.

- `data/player-game-impact.csv` (10858 rows, 23 columns)

Live JSON: https://hoopsnightly.com/api/open?part=player-game-impact

## Point-in-time and versions

- Data as of: **2026-12-28T06:02:45Z** (time of this export, UTC). Each table reflects Hoops Nightly's live data at that moment; the most recent data refresh behind these tables was 2026-12-28T06:02:54.362Z (per table: `datapackage.json`, field `data_as_of`).
- Model version: `method versions per table, latest change 2026-12-21 (point_in_time.model_versions in datapackage.json); code 75d13aa` (model identifiers published by the site's open API and the short hash of the site code in production when the export ran). The same value is in `datapackage.json` (`model_version`).
- This GitHub / Hugging Face / Kaggle copy is **overwritten every week** and current-season tables are recomputed, so figures can change between weeks (late corrections, model retraining). For point-in-time research (backtests, reproducible papers) use the **monthly Zenodo versions**: each one is frozen, never edited, and has its own DOI (all versions: https://doi.org/10.5281/zenodo.24786127).
- Game, match and fight times: `start_utc` and `end_utc` are ISO 8601 UTC. `end_utc` is filled only from a recorded time (never estimated) and is empty when unknown or when the game has not finished.
  - end_utc: end_utc available from 2026-06-08: 478 of 481 completed games since then (99.4%), preseason excluded from the count; 0 earlier games have it; otherwise null (unknown, never estimated). start_utc (scheduled tip-off) available from 2026-06-13. end_utc_source says which record gave the time: pbp_game_end (the game-end event of the play-by-play), pbp_final_period_end (the end of the last period played), final_status_seen (when our scoreboard log recorded the final status, typically about 10 minutes after the final buzzer).
  - `schedule-difficulty-games`: end_utc filled in 948 of 2460 rows (earliest 2026-10-20)
  - `game-flow`: end_utc filled in 477 of 1792 rows (earliest 2026-06-09)
  - `team-game-ratings`: end_utc filled in 916 of 922 rows (earliest 2026-10-20)
  - `injury-notice-absences`: end_utc filled in 1800 of 1813 rows (earliest 2026-10-21)
  - `player-game-impact`: end_utc filled in 10773 of 10858 rows (earliest 2026-06-14)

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
