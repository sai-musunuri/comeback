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
Latest recap: [2026-12-22](recaps/2026-12-22.md)

| Date | League | Winner | Deficit erased | Final |
|---|---|---|---|---|
| 2026-12-21 | Men's College Basketball | West Georgia Wolves | 17 points | WGA 98, QUC 92 |
| 2026-12-21 | Men's College Basketball | Northern Iowa Panthers | 18 points | UNI 69, BRAD 66 |
| 2026-12-19 | Men's College Basketball | Central Arkansas Bears | 16 points | CARK 96, ORU 93 |
| 2026-12-19 | Men's College Basketball | Drexel Dragons | 15 points | DREX 74, UALB 69 |
| 2026-12-19 | NFL | Buffalo Bills | 14 points | BUF 34, CHI 28 |
| 2026-12-17 | NBA | Atlanta Hawks | 19 points | ATL 122, DEN 115 |
| 2026-12-15 | Men's College Basketball | Dayton Flyers | 17 points | DAY 67, RGV 55 |
| 2026-12-13 | NBA | San Antonio Spurs | 24 points | SA 111, LAC 106 |
| 2026-12-13 | Men's College Basketball | Navy Midshipmen | 15 points | NAVY 76, UWF 73 |
| 2026-12-13 | NFL | Buffalo Bills | 17 points | BUF 40, GB 37 |
| 2026-12-12 | NBA | Charlotte Hornets | 23 points | CHA 96, WSH 90 |
| 2026-12-12 | Men's College Basketball | George Washington Revolutionaries | 15 points | GW 77, BC 74 |
| 2026-12-12 | Men's College Basketball | Southeast Missouri State Redhawks | 17 points | SEMO 67, KC 66 |
| 2026-12-12 | Men's College Basketball | Nebraska Cornhuskers | 17 points | NEB 83, MIZ 75 |
| 2026-12-12 | Men's College Basketball | Temple Owls | 15 points | TEM 72, SBU 68 |
<!-- recent:end -->

## Run locally

```
python -m comeback.recap 2026-11-21   # recap a specific date
python -m comeback.live               # check live games (set NTFY_TOPIC to get push alerts)
python -m unittest                    # tests
```

## Get alerts on your phone

Install the ntfy app, subscribe to the topic stored in the repo's `NTFY_TOPIC` secret, and alerts arrive as push notifications.
