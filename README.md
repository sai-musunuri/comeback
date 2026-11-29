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
Latest recap: [2026-11-28](recaps/2026-11-28.md)

| Date | League | Winner | Deficit erased | Final |
|---|---|---|---|---|
| 2026-11-28 | College Football | Oklahoma Sooners | 20 points | OU 34, MIZ 31 |
| 2026-11-28 | College Football | Penn State Nittany Lions | 20 points | PSU 27, MD 26 |
| 2026-11-28 | Men's College Basketball | Fordham Rams | 15 points | FOR 63, HARV 60 |
| 2026-11-28 | Men's College Basketball | Cal State Fullerton Titans | 17 points | CSUF 102, WEB 92 |
| 2026-11-28 | Men's College Basketball | Princeton Tigers | 20 points | PRIN 77, STMN 76 |
| 2026-11-27 | NBA | Dallas Mavericks | 21 points | DAL 113, PHX 109 |
| 2026-11-27 | NBA | San Antonio Spurs | 20 points | SA 99, LAL 96 |
| 2026-11-27 | College Football | Temple Owls | 17 points | TEM 35, MEM 31 |
| 2026-11-27 | Men's College Basketball | Merrimack Warriors | 18 points | MRMK 75, UVM 57 |
| 2026-11-27 | Men's College Basketball | Penn State Nittany Lions | 16 points | PSU 68, MSST 63 |
| 2026-11-27 | NHL | Colorado Avalanche | 3 goals | COL 4, MIN 3 |
| 2026-11-26 | NFL | Philadelphia Eagles | 21 points | PHI 39, DAL 38 |
| 2026-11-25 | Men's College Basketball | St. Bonaventure Bonnies | 16 points | SBU 71, BEL 68 |
| 2026-11-24 | Men's College Basketball | Colorado Buffaloes | 20 points | COLO 70, STAN 65 |
| 2026-11-24 | Men's College Basketball | Ole Miss Rebels | 18 points | MISS 73, BYU 63 |
<!-- recent:end -->

## Run locally

```
python -m comeback.recap 2026-11-21   # recap a specific date
python -m comeback.live               # check live games (set NTFY_TOPIC to get push alerts)
python -m unittest                    # tests
```

## Get alerts on your phone

Install the ntfy app, subscribe to the topic stored in the repo's `NTFY_TOPIC` secret, and alerts arrive as push notifications.
