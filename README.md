# Fitdle

[![verify](https://github.com/TheRealArron/Fitdle/actions/workflows/verify.yml/badge.svg)](https://github.com/TheRealArron/Fitdle/actions/workflows/verify.yml)

**A daily guessing game for gym-goers.** Guess the exercise in six tries. Each guess gets two kinds of feedback: the letters, scored like a word game, and an anatomy figure that lights up the muscles your guess shares with the answer.

![Fitdle game board with the muscle map](docs/screenshots/app-full.png)

## How it plays

- **Letters**: green means right letter, right spot. Yellow means the letter is in the word somewhere else. Grey means it isn't in the word.
- **Muscles**: 🟩 your guess and the answer both work this muscle · 🟥 your guess works it and the answer doesn't · ▪ dark means none of your guesses has tested it yet.
  Guess `SQUAT` against a hidden `DEADLIFT` and the glutes go green while the abs go red: you learn it's a posterior-chain lift without a single matching letter.
- **Hints** unlock as you go: the muscle group at guess 3, the equipment at guess 5.
- **99 exercises** in the catalogue, written as letters only (`PULLUP`, `FARMERS`), all browsable from the list icon.

When the round is over you also get:

- **Today's challenge**: the answer as a workout (`4 × 8 Burpee`), with its own streak. For the 26 exercises that need equipment, there's a home version using a backpack, towel or chair.
- **A form video** for the exercise.
- **Practice mode**: unlimited random puzzles that never touch your streak.
- **Anatomy drill**: a 30-second warm-up where you tap the muscle each exercise works.
- **AI form coach and rules guide** (optional, powered by Claude).

There are five themes, including a true light mode, plus a colourblind mode. Every dialog and the board work fully with a keyboard and screen reader.

| Board | Muscle map | Mobile |
|---|---|---|
| ![Board](docs/screenshots/board.png) | ![Muscle map](docs/screenshots/muscle-map.png) | ![Mobile](docs/screenshots/mobile.png) |

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Zustand 5 · Tailwind CSS 4 · Framer Motion. Optional services: Supabase (accounts and sync), Anthropic (AI), Upstash Redis (rate limits shared across servers).

## Quick start

```bash
npm install
npx playwright install        # one-time; needed by the browser tests
cp .env.example .env.local    # then set FITDLE_SESSION_SECRET (see below)
npm run dev                   # http://localhost:3000
```

The only required variable is `FITDLE_SESSION_SECRET`. The API refuses to start without it:

```bash
openssl rand -base64 48
```

Everything else is optional and turns on extra features. [`.env.example`](.env.example) documents every variable in detail.

| Variable | Turns on |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | Accounts, streaks that sync across devices, the leaderboard. See [docs/supabase-setup.md](docs/supabase-setup.md) |
| `ANTHROPIC_API_KEY` | The AI form coach and rules guide. Capped by `AI_DAILY_BUDGET` (default 500 calls per day) |
| `FITDLE_SCHEDULE_SECRET`, `FITDLE_SCHEDULE_FROM` | A secret answer order. **Set these on any public deployment**, or anyone reading this repo can work out future answers |
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | Rate limits that are shared across server instances |
| `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_LAUNCH_DATE` | The link in shared results, and the date of puzzle #1 |

Without any of these, the game still plays fully and saves progress in the browser.

## How it's built

```
src/app/        pages and six API routes (today, guess, leaderboard, coach, guide, call)
src/server/     server-only: answers, scoring, sessions, quotas, AI calls
src/lib/        client logic, plus contracts.ts (the response types client and server share)
src/components/ UI
src/data/       the exercise and muscle catalogue
extension/      Chrome extension manifest
```

**The answer never reaches the browser.** The server holds the schedule and scores every guess. Game state travels in signed tokens, so a result can't be forged. `npm run check:bundle` scans the built JavaScript to confirm the answer list isn't in it. [SECURITY.md](SECURITY.md) lists what is enforced and what isn't.

## Testing

```bash
npm run verify    # everything CI runs, in order
```

`verify` runs, in order: typecheck, lint, dependency audit, 288 unit tests, the extension build, the web build, the answer-leak scan, a bundle-size budget, a WCAG contrast check across all themes, and Playwright browser checks against **both** dev and production builds plus the built extension. Stop any running `next dev` first, because the smoke test starts its own.

Individual steps:

```bash
npm test                # unit tests
npm run smoke           # browser checks (add `-- dev` for one mode only)
npm run cloud:check     # check your Supabase keys, schema and row-level security
npm run coach:probe     # adversarial test of the AI coach's safety rules
```

## Chrome extension

```bash
npm run build:extension   # outputs extension-dist/
```

Load `extension-dist/` as an unpacked extension at `chrome://extensions`. The extension has no server of its own, so set `NEXT_PUBLIC_API_URL` to your deployment before building. The daily puzzle needs a connection; practice mode works offline.

## Further reading

- [docs/engineering.md](docs/engineering.md): detailed notes on game design, security, AI costs, accessibility and every bug the tests were built to catch
- [DECISIONS.md](DECISIONS.md): the main design trade-offs and the measurements behind them
- [SECURITY.md](SECURITY.md): security posture
- [docs/supabase-setup.md](docs/supabase-setup.md): setting up cloud sync
