# COMELEC Live Vote Tracker: Frontend

A live voter turnout dashboard for the De La Salle Lipa Student Government Elections 2025–2026, made for the Commission on Elections (COMELEC). It shows how many students have voted, ranks the colleges by participation, and points viewers to the voting form.

It works on a large shared screen or a phone, and updates itself every minute. It shows turnout only, never candidate results or individual votes.

![Desktop dashboard with overall turnout, college ranking, voting QR code and a facts card](docs/dashboard-desktop.png)

*Screenshots use sample data. The figures are not real election results.*

This repo is the React app. The API it reads from is in [live-vote-count-backend-2526](https://github.com/KRMeeag/live-vote-count-backend-2526).

## Features

- **Overall turnout:** total votes, eligible voters, percentage, and a chart split by college.
- **College leaderboard:** cards slide into their new positions when one college overtakes another.
- **Live updates:** a countdown to the next refresh and a status badge (`CONNECTING`, `LIVE` or `DATA STALE`).
- **Under review mode:** COMELEC can pause one college's figures from the spreadsheet, with no code change.
- **Ways to vote:** a QR code on large screens and a "Vote now" button on smaller ones.
- **Did you know?:** rotating facts about the elections.

| Under review | Mobile |
| --- | --- |
| <img src="docs/dashboard-under-review.png" alt="Dashboard with one college under verification and the overall percentage pending" width="560"> | <img src="docs/dashboard-mobile.png" alt="Dashboard on a phone, with a floating Vote now button" width="220"> |

## How it works

```mermaid
flowchart LR
  A["Google Sheet<br/>College_Summary tab"] -->|"Sheets API, read-only"| B["Backend<br/>Express"]
  B -->|"GET /api/tally"| C["Frontend<br/>React dashboard"]
```

COMELEC maintains the numbers in a Google Sheet, so there is no separate database or admin panel to run. The backend turns the sheet into JSON, and this app fetches it.

Some design choices worth knowing:

- **Ranking uses percentage, not vote count**, so a small college can compete with a large one.
- **Refreshes follow the clock.** The app fetches on load, then at the start of every minute, so screens with synchronized clocks update together and the countdown stays accurate.
- **A failed refresh keeps the last good data.** Each response is checked before it is shown. If a refresh fails, the numbers stay up and the badge changes to `DATA STALE` until the next successful one.
- **A college under review is not ranked.** It moves to the bottom without a percentage, and the overall turnout shows `PENDING`, so an unverified population count never produces a misleading total.

## Tech stack

React 19 with the React Compiler, TypeScript, Vite 8, Tailwind CSS 4, Framer Motion, Axios and Lucide icons.

## Getting started

You need Node.js 20.19+ or 22.12+, and the [backend](https://github.com/KRMeeag/live-vote-count-backend-2526) running.

1. Install the dependencies:

   ```bash
   git clone https://github.com/KRMeeag/live-vote-count-frontend-2526.git
   cd live-vote-count-frontend-2526
   npm install
   ```

2. Create a `.env` file with the backend URL. Include `/api`, with no slash at the end:

   ```env
   VITE_API_URL=http://localhost:5000/api
   ```

3. Start the app and open http://localhost:5173:

   ```bash
   npm run dev
   ```

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Type-checks and builds to `dist/` |
| `npm run preview` | Serves the built app locally |
| `npm run lint` | Runs ESLint |

## Project structure

```text
src/
├── App.tsx                      Renders the dashboard
├── index.css                    Tailwind theme and fonts
├── lib/utils.ts                 Class name helper
└── features/tracker/
    ├── routes/TrackerDashboard  Page layout, status badge, countdown
    ├── hooks/useTrackerData     Fetching, validation, refresh timing
    ├── components/              Turnout card, leaderboard, QR code, facts, background
    ├── utils/config.ts          College colors and logos
    └── types/                   API response types
public/                          Logos, QR code, favicon
```

## Preparing for the next election

| Update | Where |
| --- | --- |
| Election year in the heading | [`OverallTurnoutCard.tsx`](src/features/tracker/components/OverallTurnoutCard.tsx) |
| "Vote now" form link | [`TrackerDashboard.tsx`](src/features/tracker/routes/TrackerDashboard.tsx) |
| Voting QR code | Replace [`public/QR_Code_Forms.png`](public/QR_Code_Forms.png) |
| "Did you know?" facts | [`DidYouKnowWidget.tsx`](src/features/tracker/components/DidYouKnowWidget.tsx) |
| Colleges, colors and logos | [`config.ts`](src/features/tracker/utils/config.ts), with logo files in `public/` |
| Spreadsheet and credentials | [Backend README](https://github.com/KRMeeag/live-vote-count-backend-2526#setting-up-the-google-sheet) |

Two things to watch for:

- **The QR code and the form link are separate.** Update both, then scan the code and click the button to confirm they open the same form.
- **College names must match the sheet exactly.** Each key in `config.ts` (such as `CEAS/CCJE`) must be identical to the name in column A. The desktop layout is designed for five cards, so if the number changes, adjust the grid rows in [`LeaderboardList.tsx`](src/features/tracker/components/LeaderboardList.tsx).

## Deployment

Run `npm run build` and host the `dist/` folder on any static host, such as Vercel.

- Set `VITE_API_URL` to the deployed backend's URL **before building**. Vite writes it into the build, so changing it later means rebuilding.
- Set `CORS_ORIGIN` on the backend to this app's URL, or the browser will block its requests.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| "Fatal Connection Error" on load | The backend is running, `VITE_API_URL` is correct, `CORS_ORIGIN` matches this app's URL, and the sheet has a row for each college |
| `DATA STALE` badge | The latest refresh failed. Check the backend logs. The app tries again every minute |
| A college is gray with no logo | Its name in the sheet does not match a key in `config.ts` |
| Overall turnout says `PENDING` | At least one college is marked `TRUE` in the sheet's under review column |

---

Built by [KRMeeag](https://github.com/KRMeeag).
