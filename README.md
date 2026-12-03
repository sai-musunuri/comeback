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
Latest recap: [2026-12-02](recaps/2026-12-02.md)

| Date | League | Winner | Deficit erased | Final |
|---|---|---|---|---|
| 2026-12-02 | NBA | Minnesota Timberwolves | 24 points | MIN 124, LAC 122 |
| 2026-12-02 | Men's College Basketball | Kentucky Wildcats | 15 points | UK 76, UVA 73 |
| 2026-12-02 | Men's College Basketball | UNC Asheville Bulldogs | 17 points | UNCA 75, LIP 60 |
| 2026-12-02 | Men's College Basketball | UIC Flames | 16 points | UIC 79, VAL 70 |
| 2026-12-02 | Men's College Basketball | Winthrop Eagles | 20 points | WIN 81, SCST 80 |
| 2026-12-01 | NBA | Utah Jazz | 21 points | UTAH 114, GS 110 |
| 2026-12-01 | Men's College Basketball | Western Kentucky Hilltoppers | 17 points | WKU 74, BEL 62 |
| 2026-11-30 | NBA | Oklahoma City Thunder | 20 points | OKC 109, BKN 101 |
| 2026-11-29 | NFL | Houston Texans | 14 points | HOU 26, BAL 23 |
| 2026-11-29 | NFL | San Francisco 49ers | 14 points | SF 20, SEA 17 |
| 2026-11-28 | College Football | Oklahoma Sooners | 20 points | OU 34, MIZ 31 |
| 2026-11-28 | College Football | Penn State Nittany Lions | 20 points | PSU 27, MD 26 |
| 2026-11-28 | Men's College Basketball | Fordham Rams | 15 points | FOR 63, HARV 60 |
| 2026-11-28 | Men's College Basketball | Cal State Fullerton Titans | 17 points | CSUF 102, WEB 92 |
| 2026-11-28 | Men's College Basketball | Princeton Tigers | 20 points | PRIN 77, STMN 76 |
<!-- recent:end -->

## Run locally

```
python -m comeback.recap 2026-11-21   # recap a specific date
python -m comeback.live               # check live games (set NTFY_TOPIC to get push alerts)
python -m unittest                    # tests
```

## Get alerts on your phone

Install the ntfy app, subscribe to the topic stored in the repo's `NTFY_TOPIC` secret, and alerts arrive as push notifications.
