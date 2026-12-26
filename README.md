# Fantasy Football Research

Research tools for The Undrafted Benchwarmers (Sleeper league `1389329271972954112`).

## Points Allowed Board

`dashboard/index.html` shows fantasy points each NFL defense allowed to QB, RB, WR, TE, K and DEF, scored with the league's own settings, plus this week's matchups and flags for my roster.

From 2026 on, every drilldown (Points allowed, Matchups, SOS and My team) can show a **Box score** for each player (carries, yards, targets, catches, TDs, kicks, defensive stats). Tapping a player's points shows which league scoring categories they came from. Stat lines live in `dashboard/stats/{season}.js` and load only when a drilldown needs them.

## Stats allowed

The **Stats allowed** tab shows the raw stats each defense gave up, one position at a time (passing, rushing, receiving, kicking and DST stats). Every column sorts by itself, raw or schedule-adjusted, per game or total. Tap a number for the games and players behind it. A DEF row is what opposing defenses did against that team. It covers 2026 onward, the seasons with stat lines.

The **Stat matchups** tab uses the same grids for an upcoming week: each row is an offense and shows what its opponent gives up in every stat, per game, with the opponent's rank.

## Scripts

| Script | What it does |
|---|---|
| `scripts/update.py` | Refresh the current season and rebuild `dashboard/data.js` |
| `scripts/points_allowed.py [season]` | Build `data/points_allowed/{season}.json` |
| `scripts/build_dashboard_data.py` | Pack seasons, next week's schedule and my roster into `dashboard/data.js`, plus stat lines into `dashboard/stats/{season}.js` |
| `scripts/validate_scoring.py` | Check our scoring against the league's matchup scores |

Settings live in `config.json`. Python 3.10+ with no extra packages.

The GitHub Action in `.github/workflows/update.yml` runs Monday night at 10:05pm Arizona time (11:35pm backup), daily at 5am and on demand and commits refreshed data when anything changed.
