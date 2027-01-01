# Process Log — Trading Journal

A single-file, browser-based trading journal built around one idea: **track whether you followed your rule separately from whether the trade won.**

No backend. No account. No dependencies. Your data never leaves your browser.

## Why this exists

Most trading journals only track P&L. That makes it easy to reinforce the wrong lessons — a lucky win (broke the rule, got away with it) looks identical to a good trade, and a disciplined loss (followed the rule, it just didn't work out) looks like a failure. Neither is true.

This journal splits every trade across two axes instead of one:

|                   | **Win**               | **Loss**                        |
|-------------------|-----------------------|---------------------------------|
| **Followed rule** | Disciplined win       | Disciplined loss (good process) |
| **Broke rule**    | Lucky win (flag this) | Undisciplined loss              |

The goal is to make it obvious, over time, whether the problem is your strategy or your discipline — because they need completely different fixes.

## Features

### Discipline system
- **Rule checklist** — attach a rule set to a trade and tick the rules you followed. "Followed it" or "Broke it" fills in for you, and the exact rules you broke are saved with the trade
- **Named rule sets** — keep a separate list of rules per strategy, track adherence for each, and focus the dashboard on one
- **Review queue** — trades you haven't judged yet (for example imported ones) stay out of your discipline score until you mark each one, one tap at a time
- **Goals** — a monthly R target, a rule-adherence target, and a cap on trades per day, with progress bars and a warning when you go over your cap
- **Streaks and milestones** — trades in a row following your rule, perfect days in a row, and badges such as "10 in a row" and "Disciplined month"

### Logging
- Quick trade entry — instrument, direction, setup, time, entry/stop/exit with auto-calculated R-multiple
- Trade form opens in a slide-over panel, so logging never takes you off the page you're on
- Deeper entries when you want them: execution quality (1–5), behavior tags, a plan before the trade, notes, and a review after
- **Before and after screenshots** — click, drag-and-drop, or paste with Ctrl+V; up to 6 per section, automatically shrunk to save space
- **Categories** — tag a trade with as many as you like (for example "Funded challenge" or "Nifty options"), then focus the whole dashboard on one
- **Market conditions** — tag trades as trending, ranging, news day or your own labels
- Instrument and setup autocomplete from your past trades
- Position size calculator
- **Broker CSV import** — pick your broker's export, match the columns once, and R is worked out from your prices or your risk amount. Duplicates are skipped

### Overview
- Rule-adherence % as the headline number, with a bar for each of your last 40 trades (height = result in R, colour = process)
- Total R, average per trade, win rate, and today's result
- Optional daily loss limit with a warning as you approach it
- Equity curve (cumulative R, ordered by trade date) — click a dot to open that trade
- Monthly calendar of daily R — click a day to see its trades
- Pinned notes, shown where you'll see them every time you open the journal

### Trades
- Search, sort, outcome filter, and date range
- Click any trade to see everything: prices, plan, notes, review, and full-size screenshots
- Edit or delete from the trade's detail view

### Insights
- Profit factor, max drawdown, average win and loss, payoff ratio, best and worst trade
- What breaking your rule cost you, in R
- Results by setup, weekday, behavior tag, category, rule set, and market condition
- Weekly review of the last 8 weeks (Monday to Sunday) with a **Print** button for a one-page review you can save as a PDF or fill in by hand

### Lab
- **Is your edge real?** — a 95% range for your average result per trade, and a plain-language verdict on whether it looks like an edge or luck
- **Projection** — 1,000 simulated futures built from your own results show the likely range of your equity over the next 50 to 500 trades, plus typical and bad-case drawdowns
- Distribution of your results in R
- Results by hour of the day
- Whether your results get worse as the number of trades in a day goes up
- The rules you break most, and what each one cost you

### Day
A daily time tracker that sits beside the journal and never touches your trades. Use it for study, gym, coding, reading, or anything you want to put hours into.

- **Activities with daily targets** — add your own or start from a preset (Study, Gym, Coding, Reading and more). Set a daily target in hours and minutes, the days of the week it applies to, a colour, and an optional planned start time
- **One-tap timer** — press play and the clock rolls. Pause and resume as many times as you like through the day. There is no reset, so the time you log stays honest
- **One at a time** — starting a second activity pauses the first, so an hour is never counted twice
- **Survives closing the tab** — the timer is saved as a start time, so it keeps counting after a reload or a closed tab. If you've been away for more than 5 minutes, it asks whether to count the whole gap, skip it, or stop at the last moment you were here
- **Midnight-safe** — a session that runs past midnight is split between the two days
- **Focus mode** — a full-screen clock for the activity you're running. `Space` pauses and resumes, `Esc` leaves
- **Live everywhere** — a pill in the toolbar and the browser tab title (`▶ 01:00:00 Study`) show the running timer on every page
- **Today at a glance** — a hero with a progress ring, today's score across all targets, and a recap of yesterday
- **Timeline** — 24-hour lanes per activity with your tracked sessions as solid bars and your planned slots as dashed outlines
- **Week chart** — stacked hours per day with your target marked, the percentage of targets hit, and arrows to browse earlier weeks
- **Consistency heatmap** — the last 17 weeks, for all activities or one. Full colour means the target was met
- **Streaks and totals** — per-activity streak and best streak, daily average, hit rate, perfect days, strongest weekday, and longest single session
- **Add missed time** — forgot to press play? Add up to 4 hours after the fact. These entries are marked so you can tell them from timed ones
- **Archive, don't delete** — retire an activity and keep all its history. Changing a target also re-scores earlier days, and the editor says so
- A toast and a small celebration when you reach a target

### Notes
- Write rules to follow, observations, and lessons
- Filter by type, edit any time, and pin the important ones to the Overview

### Data
- Export and import full backups as JSON (trades, categories, notes, rule sets, goals, Day tracker activities and logged time, and screenshots). A timer that's running right now isn't part of a backup
- **Auto-backup** — choose a file once (ideally in a Google Drive or OneDrive folder) and the journal saves a full backup there after every change. Works in Chrome, Edge and other Chromium browsers on a computer
- CSV export for spreadsheets
- Reminder when your last backup is more than 14 days old

### Everywhere
- Keyboard shortcuts: `N` log a trade, `/` search, `1` to `7` switch tabs, `Space` pause or resume the Day timer, `Esc` close a panel, `Ctrl+Enter` save a note
- Sidebar navigation on desktop and a bottom bar on phones, with a floating Log trade button
- Light and dark theme: follows your system by default, with a toggle in the top right
- Works on phones and runs offline once loaded

## Live site

`https://jayesh2505.github.io/Trading-Journal/`

## Getting started

### Use it online
Open the live site above. That's it.

### Run it locally
No build step, no install:
```bash
git clone https://github.com/JAYESH2505/Trading-Journal.git
cd Trading-Journal
```
Then open the HTML file (`index.html`, or `trading-journal.html` if you haven't renamed it) in a browser.

## How your data is stored

Everything stays in your browser. Nothing is sent to a server.

| What | Where |
|------|-------|
| Trades, categories, notes, rule sets, goals, settings | `localStorage` |
| Day tracker activities, logged time, and the running timer | `localStorage` (`tj_day_v1`) |
| Screenshots, and the auto-backup file link | `IndexedDB` (too large for `localStorage`) |

This means:

- Your data stays private to you by default
- It's tied to one browser on one device — clearing site data, switching browsers, or moving devices will not carry it over
- Private/incognito windows and some embedded previews block storage, so use a normal browser window
- Updating the page file never touches your saved data, because the data lives in the browser, not in the file. Older trades load as before, and trades saved before rule review existed keep their answers
- Use **Export backup** regularly to save a `.json` copy, and **Import backup** to restore it or move it to another device. Turn on **Auto-backup** to have this done for you. Backups include screenshots, so they can get large if you add many images

## Tech stack

Vanilla HTML, CSS, and JavaScript. No frameworks, no build tooling, no package.json. Fonts are Unbounded (headline numbers) and Hanken Grotesk (everything else), loaded from Google Fonts. The page falls back to system fonts if they can't load.

## Roadmap ideas

- [x] CSV export alongside JSON
- [x] Tag-level stats (which setups actually have edge)
- [x] Multiple named rule sets, tracked separately
- [x] Tags for market conditions (trending, ranging, news day)
- [x] Printable weekly review
- [x] Pre-trade rule checklist, goals, streaks and milestones
- [x] Broker CSV import and auto-backup
- [x] Lab: edge confidence, projections, time-of-day analysis
- [x] Day tracker with targets, a no-reset timer, timeline, week chart, heatmap and streaks
- [ ] Open-source broker presets (Zerodha, Upstox, Angel One) so column matching is automatic
- [ ] Optional sync between devices through the auto-backup file
- [ ] Link Day tracker hours to trading results (does a full study day change how you trade?)

## License

MIT — do whatever you want with it.
