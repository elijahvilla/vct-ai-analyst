# Data notes

The source is ["Valorant Champion Tour 2021-2026 Data"](https://www.kaggle.com/datasets/ryanluong1/valorant-champion-tour-2021-2023-data) on Kaggle by Ryan Luong, scraped from vlr.gg. It is MIT licensed, which allows redistribution with the license and credit. This repo credits the dataset author and vlr.gg.

It has 134 CSV files, about 1.5 GB, covering the 2021 to 2026 seasons, with one folder per year plus `all_ids/`. 2021 has 142 events because it includes every Challengers qualifier. 2022 has 58. 2023 through 2026 have 10 to 15 each, from the partnered international league era. `dim_event.is_international` marks top-tier events so questions can filter on them.

## Traps found while profiling

1. Side rows triple-count. `overview.csv` has every player-map three times, with `Side` set to `both`, `attack` and `defend`. Summing without `Side = 'both'` triples every number. `fact_player_map` handles this.
2. Rollup rows. Some files include summary rows with `Map = 'All Maps'` or `Agent = 'All Agents'`. The build drops them.
3. Percentages are text. KAST and headshot percentage are stored as strings like `"81%"`. The build converts them to numbers on a 0 to 100 scale.
4. Agent names use different cases. `overview.csv` uses lowercase (`jett`, `kayo`), and the team-comp file uses `Jett`. The database uses lowercase everywhere and stores KAY/O as `kayo`.
5. The team-comp file changed format in 2024. From 2021 to 2023 it has season totals per team and agent. From 2024 on it has one row per game with five agent columns. Instead of stitching both formats, the build creates `fact_team_comp` from the player rows for every year.
6. Names contain commas. One team is called "Stay Small, Stay Second", so the loader always honors quoted fields.
7. Keys repeat. A few series play the same map twice, and a few player names belong to two different people on the same map. Those rows can't be matched safely, so the build drops them. `fact_player_map` keeps 272,714 of 280,032 player-map rows (97.4%).
8. The stats file has no player IDs. `dim_player` is keyed by name, so two people with the same name are merged across matches. This is a known limitation.
9. Some 2021 and 2022 event names show `Reykjav�k` because of the source file's encoding. They are left as they are.

## Row counts after the build

| Table | Rows |
|---|---|
| dim_event | 250 |
| dim_team | 3,998 |
| dim_player | 15,399 |
| dim_agent | 29 |
| dim_map | 13 |
| fact_map_result | 27,394 |
| fact_player_map | 272,714 |
| fact_team_comp | 272,714 |
