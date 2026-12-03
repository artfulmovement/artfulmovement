### David Lee

Builder of automated content, trading and learning systems. Las Vegas.

Most of what I build runs on one Mac mini: Python services, scheduled jobs, and Claude in the loop.
The code lives in private repos. The projects below show what each one does, with real numbers.

<img src="assets/stats.svg" alt="GitHub activity card" width="100%">

<!-- stats:start -->
| Metric | Count |
| --- | ---: |
| Contributions, last 12 months | 7,608 |
| Commits, last 12 months | 4,847 |
| Merged pull requests, last 12 months | 2,587 |
| Days with activity, last 12 months | 160 |
| Commits, all time | 4,847 |
| Merged pull requests, all time | 2,587 |
| Repositories | 16 |

<sub>Most work lives in private repos. Numbers refresh daily; last run 2026-12-03.</sub>
<!-- stats:end -->

---

### MLB Highlights

![MLB Highlights](assets/mlb-highlights.jpg)

Daily highlight videos for Japanese and Korean MLB players, written, voiced, rendered and published by a pipeline.
Each video waits for one tap of approval in Telegram, then goes to four platforms.

**Stack:** Python, ffmpeg, headless Chromium, Claude API, ElevenLabs, MLB Stats API, Statcast, YouTube and Meta APIs, launchd.

**Scale:** 786 public uploads across two channels since June 2026. 2,596 commits, 5,109 tests, 21 scheduled jobs.

[Showcase](https://github.com/artfulmovement/mlb-highlights-showcase) · [@mlbjapandaily](https://www.youtube.com/@mlbjapandaily) · [@mlbkoreadaily](https://www.youtube.com/@mlbkoreadaily)

---

### PROPHET content engine

![PROPHET content engine](assets/prophet.jpg)

The pipeline behind a dog mascot brand that posts every day on X and Telegram.
It renders stills, checks every logo against the real file, banks assets, and records each post in a ledger by image hash.

**Stack:** Python, Playwright, Pillow, Google Drive and Sheets APIs, Remotion, launchd.

**Scale:** 382 posts recorded since September 2026, 142 distinct assets, a 516-file library, post watch 4 times a day.

[Showcase](https://github.com/artfulmovement/prophet-content-showcase) · [prophetthedog.xyz](https://prophetthedog.xyz)

---

### Trading desk

![Trading desk](assets/trading-desk.jpg)

An on-chain trading desk for microcap tokens on EVM chains and Solana.
Rules must pass a significance test twice before they can alert, and every trade runs under hard caps and a kill switch.

**Stack:** Python, SQLite, web3.py, FastAPI, Textual, python-telegram-bot, launchd.

**Scale:** 465 numbered releases since September 2026. 17,951 tests, 36 scheduled jobs, 558 tables across 8 databases.

[Showcase](https://github.com/artfulmovement/trading-desk-showcase)

---

### Tutor

![Tutor](assets/tutor.jpg)

A learning app with short lessons, quizzes and practice that tracks mastery per concept.
Models write the content, and a second model plays an average student to fail anything a kid could not read or solve.

**Stack:** Python, FastAPI, SQLite, React, TypeScript, Vite, Tailwind, Claude API.

**Scale:** 37 courses, 346 lessons, about 5,200 reviewed questions, 1,300 tests.

[Showcase](https://github.com/artfulmovement/tutor-showcase) · [Live app](https://tutor.artfulmovementgroup.com)

---

### Vita

<img src="assets/vita.jpg" alt="Vita home screen" width="300">

A phone-first app for logging strength workouts and tracking lab biomarkers in one place.
Logging is one tap to confirm last session's numbers, and it keeps working offline.

**Stack:** TypeScript, React, Vite, Python, FastAPI, Postgres, web push, Claude API.

**Scale:** 626 commits since July 2026, 47 screens, 1,663 API tests, 865 exercise form guides.

[Showcase](https://github.com/artfulmovement/vita-showcase)

---

### Scaleterra

![Scaleterra](assets/scaleterra.jpg)

A multi-tenant platform that finds where small restaurants and shops lose margin.
One codebase serves every customer, with row-level security and per-tenant feature flags. Built with a small founding team.

**Stack:** TypeScript, Next.js, React, Supabase, Postgres, Vercel, Claude API.

**Scale:** 52 app pages, 38 migrations, 115 platform commits, 4 scheduled jobs.

[Showcase](https://github.com/artfulmovement/scaleterra-showcase) · [scaleterra.ai](https://www.scaleterra.ai)
