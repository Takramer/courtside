# Courtside

A fantasy basketball dashboard for ESPN leagues. It tells you who to start tonight, who to pick up, whether a trade is fair, and what the latest injury news means for your roster.

**Try it:** https://courtside-rose.vercel.app. It opens on a sample roster, so you can look around before you connect a league.

![Courtside Today page: 876 points left this week, a list of suggested roster moves with their point gain, and injury alerts for rostered players](docs/images/today.png)

## Who it is for

Fantasy players who want one page with the answer, not ten tabs of stats. It handles points leagues and category leagues (you can punt categories). All data comes from free public feeds (ESPN, RotoWire, Google News), so there are no API keys to set up. A private ESPN league needs your own `espn_s2` and `SWID` cookies, which stay in your browser.

## Pages

| Page | What it does |
|---|---|
| Today | Points left this week, the moves worth making (start, add, swap, IR) and injury alerts |
| Roster | Your players night by night, with the worst hole flagged and the bench swap that fixes it |
| Matchup | This week's head-to-head, live, with odds to win |
| Waivers | Free agents ranked by season value, this week's games, hot form or most added |
| Trade | Weighs both sides of a trade and says take it or say no |
| Setup | League id, scoring, league size and lineup; sends your setup to your phone with a six-digit code |

![Courtside Waivers page: a table of free agents with games left this week, value, points per game, form and ownership](docs/images/waivers.png)

## Run it locally

```sh
npm install
npm run dev       # front end at http://localhost:5173
npm run check     # model self-checks
npm run build
```

The `api/` folder holds Vercel serverless functions. `npm run dev` serves only the front end; `vercel dev` serves both.

## How it works

```mermaid
flowchart LR
  ESPN[ESPN fantasy API] --> API[api/ on Vercel]
  News[RotoWire, ESPN injuries, Google News] --> API
  API --> App[React app in the browser]
  NBA[NBA game logs] --> Worker[worker/ Python ingest]
  Worker --> JSON[public/data/*.json]
  JSON --> App
```

- **Projections** (`src/lib/predict.js`). Each player-night is the chance he plays times what he scores when he does. A week adds forty-odd of those up, so the odds to win come from two bell curves, not a random simulation. The same inputs always give the same answer.
- **Decisions** (`src/lib/decide.js`). Every move is priced in one unit, expected wins, so a swap that helps this week can be weighed against one that helps next week.
- **Grading** (`src/lib/grade.js`). The app records what it predicted before each week and checks it against the result. `npm run backtest` replays last season through the same engine.
- **Phone setup** (`src/lib/link.js`). Your laptop encrypts the ESPN cookies with a six-digit code and puts them in the link's `#` fragment, which browsers never send to a server. The phone decrypts it.

The worker is optional. Without it the app still runs on ESPN data, with staler numbers. See [`worker/README.md`](worker/README.md).

## Layout

| Path | What it holds |
|---|---|
| `src/` | React app: pages, components, and the model in `src/lib/` |
| `api/` | Serverless functions for league, players, matchup and news |
| `worker/` | Python ingest of NBA game logs into `public/data/` |
| `docs/` | Design and engine notes |

Stack: React 18, Vite, Vercel.

## License

MIT. See [LICENSE](LICENSE).
