# Comeback

Comeback finds the games worth watching: the ones where a team climbs out of a big hole. It watches the NFL, NBA, MLB, NHL, MLS, college football, and men's college basketball, sends a push alert while a comeback is happening, and keeps a daily record of every completed one.

## How it works

- **Live alerts** (`comeback/live.py`): every 15 minutes during game hours, a GitHub Action checks every game in progress. When a team that trailed by a league's comeback threshold pulls within striking distance, it sends a push notification through [ntfy](https://ntfy.sh) and logs it to `alerts/log.csv`.
- **Daily recap** (`comeback/recap.py`): each morning it checks every final from the day before, measures the largest deficit the winner erased using play-by-play scoring, and writes `recaps/YYYY-MM-DD.md` and `data/comebacks.csv`.
- **Data**: ESPN's public scoreboard and game summary feeds. Python standard library only.

| League | Comeback threshold | Live alert when within |
|---|---|---|
| NFL | 14 points | 3 points |
| NBA | 18 points | 3 points |
| MLB | 4 runs | 1 run |
| NHL | 3 goals | tied |
| MLS | 2 goals | tied |
| College Football | 17 points | 3 points |
| Men's College Basketball | 15 points | 3 points |

## Recent comebacks

<!-- recent:start -->
Latest recap: [2026-12-31](recaps/2026-12-31.md)

| Date | League | Winner | Deficit erased | Final |
|---|---|---|---|---|
| 2026-12-30 | Men's College Basketball | Akron Zips | 15 points | AKR 81, MASS 70 |
| 2026-12-30 | Men's College Basketball | Oakland Golden Grizzlies | 18 points | OAK 72, GB 57 |
| 2026-12-30 | Men's College Basketball | William Carey Crusaders | 17 points | WILC 78, AAMU 75 |
| 2026-12-29 | NBA | Indiana Pacers | 23 points | IND 120, LAC 118 |
| 2026-12-29 | Men's College Basketball | Mount St. Mary's Mountaineers | 17 points | MSM 71, MRST 66 |
| 2026-12-29 | NHL | Nashville Predators | 3 goals | NSH 5, TB 4 |
| 2026-12-27 | NBA | Charlotte Hornets | 22 points | CHA 129, MIA 123 |
| 2026-12-23 | NBA | Indiana Pacers | 19 points | IND 111, PHX 82 |
| 2026-12-21 | Men's College Basketball | West Georgia Wolves | 17 points | WGA 98, QUC 92 |
| 2026-12-21 | Men's College Basketball | Northern Iowa Panthers | 18 points | UNI 69, BRAD 66 |
| 2026-12-19 | Men's College Basketball | Central Arkansas Bears | 16 points | CARK 96, ORU 93 |
| 2026-12-19 | Men's College Basketball | Drexel Dragons | 15 points | DREX 74, UALB 69 |
| 2026-12-19 | NFL | Buffalo Bills | 14 points | BUF 34, CHI 28 |
| 2026-12-17 | NBA | Atlanta Hawks | 19 points | ATL 122, DEN 115 |
| 2026-12-15 | Men's College Basketball | Dayton Flyers | 17 points | DAY 67, RGV 55 |
<!-- recent:end -->

## Run locally

```
python -m comeback.recap 2026-11-21   # recap a specific date
python -m comeback.live               # check live games (set NTFY_TOPIC to get push alerts)
python -m unittest                    # tests
```

## Get alerts on your phone

Install the ntfy app, subscribe to the topic stored in the repo's `NTFY_TOPIC` secret, and alerts arrive as push notifications.
