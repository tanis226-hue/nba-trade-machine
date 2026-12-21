# NBA Trade Machine

[Build a trade](https://nbatmz.netlify.app/) · [Explore contracts](https://nbatmz.netlify.app/contracts) · [Open Boston–Dallas](https://nbatmz.netlify.app/trade/pa974oWnxs) · [Release notes](docs/RELEASE_READINESS.md)

What changes if Boston and Dallas swap Payton Pritchard and Naji Marshall? Open the saved proposal to compare each team's incoming salary, inspect the assumptions and see why the deal passes the modeled checks. Choose **Open in builder** to try a different return.

![The saved Boston and Dallas proposal shows each player's destination, opposite net salary changes and the modeled result.](docs/boston-dallas.png)

The [December 20 release](docs/RELEASE_READINESS.md#december-20-2026) adds nickname search, adjustable trade dates, previews of suggested fixes and shareable drafts. You can build proposals for two to seven teams. The engine evaluates the supplied inputs. Missing transaction history and conditional pick rights can change the outcome, and only the league can approve a trade.

## Run a demo

Use Node 22 and npm. A database or account is not required.

```bash
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000/). With no database variables, the app reads the bundled snapshot. See `.env.example` for optional Neon and Clerk configuration. Never copy production credentials into a demo or CI environment.

```bash
npm run verify   # lint, TypeScript, rule tests, structural data and transaction checks
npm run build   # production build; Google font downloads require network access
npm start
```

CI runs these checks without database/auth secrets. Passing them does not certify the dataset as current or establish complete CBA coverage.

## Build and review a trade

1. **Add teams.** Search by city, team or abbreviation. On a phone, use the team tabs to switch rosters.
2. **Find a player.** Search the team's roster by surname or nickname, then use **Send to**. Desktop users can drag with the grip. Open a pick to inspect its original team, rights and conditions before choosing a destination. You can also include cash.
3. **Try a date.** Open **Change trade date** and choose **Update date** to recheck timing rules with the same roster and salaries. Switch roster years separately to start a new board with that season's data.
4. **Check the result.** Inspect salary and estimated tax changes. Read any blocking rule and the amount at issue. When a suggested fix is available, review which assets it would remove or reroute before applying it. **Undo** reverses the most recent supported change.
5. **Share a snapshot.** Choose **Review & Share** to inspect the proposal. **Save & Share** creates a link that preserves the reviewed inputs. Two or more teams can share an unfinished board. A draft with no assets changing teams has no trade verdict.

The working board stays in the same browser. Editing it after sharing leaves the saved link unchanged. Production links require durable database storage. Local development can use the filesystem fallback.

## Contracts portal

Try [SGA](https://nbatmz.netlify.app/contracts?q=SGA) to find Shai Gilgeous-Alexander. Filter by team, position or contract feature, sort annual cap hits, and inspect option and guarantee notes. Filters and expanded players have shareable URLs. Desktop has a comparison table. Phones use expandable player cards. Contracts navigation preserves a working trade, including historical roster years.

Listed commitments include options and are not guaranteed-money totals. Unlisted future figures remain unknown. Two-way $0 figures are NBA team cap charges, not player earnings. Coverage excludes waived-player dead money, cap holds and unrostered free agents. See [the fan experience design record](docs/FAN_EXPERIENCE.md) for interaction decisions and validation.

## How it works

- **Next.js 16 / React 19 / TypeScript:** server components load rosters and picks; client components handle the board.
- **Zustand and dnd-kit:** asset routing, browser persistence, keyboard/touch interaction, and drag-and-drop.
- **Pure CBA engine (`lib/cba`):** deterministic rules return findings with severity, citations, and suggested fixes. Salary matching is separate from additive restrictions.
- **Data layer (`lib/data`):** current-season rosters, payroll, exceptions and draft rights use one immutable, versioned snapshot, atomically published to Neon with a bundled fallback. Historical data uses the archived seed.
- **Optional Clerk accounts:** disabled when unconfigured. Public exploration does not require sign-in.

## Rules and data provenance

The active roster season is 2026–27. Changing roster year starts a new board and loads that year's contract data and rules. The 2025–26 archive is a contract snapshot, with incomplete point-in-time roster counts and history. Official current-season landmarks were reconciled on November 2, 2026. Salary-matching allowances and luxury-tax bands are indexed using the 2023 CBA. Regression fixtures cover matching boundaries and the CBA's tax examples.

- [2023 CBA, NBPA](https://nbpa.com/cba): Article VII §§2(d), 6(j)(1)(iv), and 8(a).
- [Official 2026–27 cap announcement](https://www.nba.com/news/nba-salary-cap-2026-27-season).
- [NBA key dates](https://www.nba.com/news/key-dates).
- Current contracts, payroll, two-way status, exceptions and draft rights: [SalarySwish public team cap sheets](https://www.salaryswish.com/teams/celtics). Bios: public ESPN roster feeds. Historical contracts and statistical values: Basketball-Reference / NBA Stats and curated reporting.

`data/seed/roster_snapshot_2026_27.json` records the actual source retrieval time, content version and per-team source links. The UI distinguishes a successful database import from the bundled fallback. The launch snapshot contains 523 players (434 standard, 89 two-way), separate active cap hits and dead-money-inclusive team payroll, and reported future draft rights. Conflicting hard-cap labels, temporary roster exceptions and complex pick chains produce review findings. Future-year cap sheets show player contract commitments, not complete projected team payroll.

The demo baseline is versioned in `data/seed/{players,contracts}.json`, with hashes and cache timestamps in `data/seed/snapshot.json`. It was promoted from the existing June 2026 scraper cache; July overrides apply afterward. To deliberately replace that baseline after a reviewed scrape, run `npm run snapshot:build`, inspect the diff, and run `npm run verify`. This operation does not fetch data, write the database, or advance the freshness date.

The current refresh pipeline fetches ESPN biographies and throttled SalarySwish cap sheets, builds and audits a complete snapshot, then publishes it in one database write. It never replaces trades, comments or votes. A failed fetch/audit leaves the last published snapshot intact. The [launch refresh](https://github.com/tanis226-hue/nba-trade-machine/actions/runs/41503480755) succeeded on November 2 with 30 teams, 523 players and 449 reported draft rights. Repository Actions reads the configured NBA database URL secret.

For Actions verification, manual `refresh-data` dispatch defaults to the isolated database (`NBA_LAUNCH_DATABASE_URL`), with no fallback to production credentials. Select `production` explicitly from `main` for a production refresh; schedules on `main` use the production database secret. Each successful audit uploads the exact public snapshot as a short-lived artifact.

To review fresh data locally:

```bash
pip install -r scripts/scraper/requirements.txt
python scripts/rosters/pull.py
python scripts/rosters/pull_capsheets.py
npm run rosters:build
```

`out/` caches are ignored; remove the task's cache before fetching a new snapshot. Curated `txns:apply` updates the legacy overrides/feed only; it does not replace the current structured snapshot. Review data before publication:

```bash
npm run data:check                 # active season, structural checks only
npm run data:check -- 2025-26      # historical season
```

Database scripts write to the configured database and read process environment variables, not Next.js env loading. For an explicitly selected development database:

```bash
npx tsx --env-file=.env.local scripts/migrate.ts
npx tsx --env-file=.env.local scripts/rosters/publish.ts
```

Test migrations and publication on an isolated database branch first. Acquisition/Bird history, cash already used, repeater status, and conditional conveyance chains remain limits of the model; a passing modeled check is not league approval. See the readiness document for release evidence and follow-up work.
