# SubRotato

A free planner to rotate your streaming services: pay for one at a time.

**Live:** https://subrotato.vercel.app ([en español](https://subrotato.vercel.app/es.html))

Tell SubRotato what you pay for and what you want to watch or play. It plans your rotation: which subscription to pay for each month. It keeps a service until a show's last episode or a game is done, and shows your year month by month. Free, no account, in English and Spanish, with prices for the US, Canada, the UK, Australia and Mexico.

It is a static site: one HTML file for the app, two landing pages, and a release list that a GitHub Actions job checks every week. There is no build step and no backend.

## Features

- **A month-by-month plan.** For each of the next 12 months: which services to keep, start, cancel, upgrade or step down, why, and what you pay compared with your bill today.
- **It knows the dates.** A show that comes out in March is not paid for until March, and a service is kept until the season's last episode.
- **It knows your time.** Tell it your free hours (or answer a few questions about your week) and it plans months you can actually finish.
- **New releases.** Upcoming shows, movies, games (including indie games), anime, K-dramas, world TV and US sports seasons, with dates checked weekly. Title search uses [TVMaze](https://www.tvmaze.com).
- **16 services in the US**, plus local services in Canada, the UK and Australia (Crave, NOW, ITVX, Stan, Binge, Kayo), each with its price options. You can add your own service too.
- **Ways to pay less.** Points out a yearly price, a bundle or a free trial when it beats the months the plan pays.
- **Scan a bank file.** Reads a bank or card statement (CSV) in your browser to find what you pay for now. The file never leaves your device.
- **Monthly check-in.** Come back next month, tick what you did, and the plan updates.
- **Yours to keep.** Save the plan as one HTML file (to read, print or open again later), add a monthly calendar reminder (.ics), or make a share image. All of it is made on your device.
- **Cost per hour** for each service: Worth it, Fair or Pricey.

SubRotato gives advice only. It does not sign in to, cancel or start any service for you.

## Privacy

There is no server-side data. Your plan lives in your own browser (localStorage) and can be saved as a file you keep. A bank file you scan is read on your device and never sent. The only outside requests are the release list (`upcoming.json`, from this site) and TVMaze, which gets only what you type in the search box, or a show's TVMaze number to look up its air dates. Fonts are served from this site, so opening a page sends nothing to Google. A Content-Security-Policy lets the page talk only to itself and api.tvmaze.com.

The pages load no analytics or ad scripts, and there are no accounts.

## Run it locally

Requires Node.js 22.22.2 or later on the 22 line, 24.15.0 or later on the 24 line, or 26 and later (see `engines` in `package.json`).

```bash
npm ci         # installs jsdom from package-lock.json, used only by the tests (npm install works too)
npm start      # serves public/ at http://localhost:5173 with the production headers (CSP included)
npm test       # runs every test (about two minutes; most of it is the e2e suite)
```

`npm start` runs `scripts/serve.mjs`, a zero-dependency static server bound to 127.0.0.1. It sends the same headers as `vercel.json`, so the Content-Security-Policy blocks locally whatever production would block. Set `PORT` to use another port.

After editing the inline script in `public/app.html`, run `node tools/csp-hash.mjs` so the CSP in `vercel.json` allows it (`node tools/csp-hash.mjs --check` only reports). `npm test` fails until you do.

## Tests

| Command | What it covers |
| --- | --- |
| `npm test` | All of the below |
| `npm run test:pure` | `tests/pure.test.js`: extracts the planner, statement import, time estimator and TVMaze helper blocks from `public/app.html` and tests them in Node |
| `npm run test:e2e` | `tests/e2e.test.js`: loads the app in jsdom and drives the real UI; also checks the landing pages, the CSP and the local server |
| `npm run test:upcoming` | `tests/upcoming.test.js`: the weekly refresh script, offline against a local fake TVMaze, plus the workflow's safety rules |

The pure and refresh tests use only what Node ships; the e2e tests need `jsdom` from `npm ci`. GitHub Actions runs `npm test` on Node 22 and 24 for every pull request and every push to `main` (`.github/workflows/test.yml`).

## Release data and the weekly refresh

`public/upcoming.json` is a hand-kept list of upcoming shows, movies, games and sports seasons. It feeds the app's New releases page and title search.

`scripts/refresh-upcoming.mjs` (logic in `scripts/lib/upcoming.mjs`, no dependencies) checks it:

- TV entries with a TVMaze id are re-checked against TVMaze (date, confidence, channel, hours).
- With `--discover`, it adds popular season premieres from TVMaze and suggests films from Wikipedia's per-service film lists (suggestions only, never added on their own).
- Movies and games cannot be checked by a script; it flags them when a date has passed or has not been checked for a while.
- Anything that came out more than 30 days ago is dropped (a TV show is looked up once more first, in case it was delayed).
- To stop a title from coming back, put its title (or `tvmaze:<id>`) in the top-level `skip` list.

Run it by hand:

```bash
npm run refresh:dry   # writes the report (scripts/.report.md) but leaves public/upcoming.json unchanged
npm run refresh       # updates public/upcoming.json and writes the report
```

Both need to reach `api.tvmaze.com` and `en.wikipedia.org`. Without that, the TV checks and film lists are listed under "Could not check" in the report, the run stops after 3 failures in a row, leaves `public/upcoming.json` alone and exits with code 1. To check the script itself with no network, run `npm run test:upcoming`, which runs it against a local fake TVMaze.

`.github/workflows/refresh-upcoming.yml` runs it every Monday at 14:17 UTC:

- Real changes open or update one pull request from the `bot/upcoming` branch for a person to review, with a comment each week it stays open, because GitHub tells nobody about the update itself. The site keeps the old list until it is merged. A change that only moves the `checked` date is committed straight to `main`.
- Items that need a person (movie and game dates, suggested films, anything it could not reach) go in one issue labeled `upcoming-recheck`, updated each week and closed when nothing is left.
- It runs only while the repository variable `UPCOMING_REFRESH` is `on` (Settings > Secrets and variables > Actions > Variables), and needs Settings > Actions > General > Workflow permissions > "Allow GitHub Actions to create and approve pull requests". It never overwrites a person's commits on `bot/upcoming`.

## Deployment

The site is deployed on Vercel from the `main` branch. `vercel.json` serves `public/` with no build or install step and adds the security headers (CSP, `X-Frame-Options`, `Referrer-Policy` and others). The pages name `https://subrotato.vercel.app` in their canonical links, Open Graph tags, `robots.txt` and `sitemap.xml`; `node tools/set-domain.mjs https://<new-domain>` changes them all if the site moves.

`.env.example` lists `RAWG_API_KEY` and `TMDB_API_KEY` for possible future serverless functions in `api/`. Nothing uses them today, and the site needs no keys to run.

## Project structure

```
public/
  index.html          landing page (es.html is the Spanish one)
  app.html            the whole app: HTML, CSS and JavaScript in one file, no build step
  upcoming.json       release list, checked weekly
  fonts/              Anybody and Figtree, served from this site (SIL OFL 1.1)
  og.png, og-es.png   link preview images
  logo.svg, apple-touch-icon.png, robots.txt, sitemap.xml
scripts/
  serve.mjs           local server with the production headers (npm start)
  refresh-upcoming.mjs, lib/upcoming.mjs   the weekly release-data check
tests/                pure, e2e and refresh tests (npm test)
tools/
  csp-hash.mjs        keeps the CSP hash in vercel.json in step with app.html
  set-domain.mjs      changes the site address everywhere the pages name it
  og-card.html, icon-180.html, shot-og.mjs, shot.mjs
                      draw the link previews and the phone icon (need Microsoft Edge; set EDGE to its path)
api/                  reserved for Vercel serverless functions (empty)
.github/
  workflows/test.yml               tests on every pull request and push to main
  workflows/refresh-upcoming.yml   the weekly release-data check
  dependabot.yml                   monthly updates for the pinned actions
vercel.json           static hosting config and security headers
CLAUDE.md, HANDOFF.md working notes: code conventions, design decisions and history
```

## Contributing

Issues and pull requests are welcome. Before opening a pull request:

1. Run `npm test` and keep it green.
2. Add a test with every change in behavior.
3. If you edited the script in `public/app.html`, run `node tools/csp-hash.mjs`.
4. Keep the privacy promises above true: no new outside requests, scripts, fonts or images, and nothing from a bank file ever sent anywhere.

`CLAUDE.md` describes the code conventions (Spanish text beside every English string, escaping, the CSP rules, mobile-first layout) and `HANDOFF.md` records the design decisions behind them.

## License and credits

SubRotato's own code is released under the [MIT License](LICENSE).

Third-party material keeps its own license, and the MIT License does not cover it:

- TV data from [TVMaze](https://www.tvmaze.com), licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). This covers the TVMaze data the app fetches and the TVMaze-derived entries in `public/upcoming.json`.
- Film suggestions in the weekly report come from Wikipedia, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- The Anybody and Figtree fonts are licensed under the SIL Open Font License 1.1 (`public/fonts/OFL-Anybody.txt`, `public/fonts/OFL-Figtree.txt`).

Game hours are estimates from [HowLongToBeat](https://howlongtobeat.com), game makers and reviews. Not tied to any streaming service.
