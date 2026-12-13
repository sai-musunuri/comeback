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
Latest recap: [2026-12-12](recaps/2026-12-12.md)

| Date | League | Winner | Deficit erased | Final |
|---|---|---|---|---|
| 2026-12-12 | NBA | Charlotte Hornets | 23 points | CHA 96, WSH 90 |
| 2026-12-12 | Men's College Basketball | George Washington Revolutionaries | 15 points | GW 77, BC 74 |
| 2026-12-12 | Men's College Basketball | Southeast Missouri State Redhawks | 17 points | SEMO 67, KC 66 |
| 2026-12-12 | Men's College Basketball | Nebraska Cornhuskers | 17 points | NEB 83, MIZ 75 |
| 2026-12-12 | Men's College Basketball | Temple Owls | 15 points | TEM 72, SBU 68 |
| 2026-12-10 | NBA | Utah Jazz | 18 points | UTAH 120, LAL 119 |
| 2026-12-08 | NHL | San Jose Sharks | 3 goals | SJ 5, SEA 4 |
| 2026-12-06 | NFL | Arizona Cardinals | 15 points | ARI 39, PHI 38 |
| 2026-12-05 | Men's College Basketball | Tennessee Tech Golden Eagles | 17 points | TNTC 108, SAM 101 |
| 2026-12-05 | Men's College Basketball | IU Indianapolis Jaguars | 15 points | IUIN 104, OAK 101 |
| 2026-12-05 | Men's College Basketball | Oregon State Beavers | 17 points | ORST 99, USM 85 |
| 2026-12-04 | College Football | Utah Utes | 19 points | UTAH 34, TTU 33 |
| 2026-12-04 | Men's College Basketball | Rice Owls | 16 points | RICE 79, SHSU 71 |
| 2026-12-03 | NBA | Portland Trail Blazers | 18 points | POR 118, UTAH 109 |
| 2026-12-03 | Men's College Basketball | Northern Colorado Bears | 15 points | UNCO 76, IDHO 74 |
<!-- recent:end -->

## Run locally

```
python -m comeback.recap 2026-11-21   # recap a specific date
python -m comeback.live               # check live games (set NTFY_TOPIC to get push alerts)
python -m unittest                    # tests
```

## Get alerts on your phone

Install the ntfy app, subscribe to the topic stored in the repo's `NTFY_TOPIC` secret, and alerts arrive as push notifications.
