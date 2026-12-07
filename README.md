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

### Logging
- Quick trade entry — instrument, direction, setup, entry/stop/exit with auto-calculated R-multiple
- Trade form opens in a slide-over panel, so logging never takes you off the page you're on
- Deeper entries when you want them: execution quality (1–5), behavior tags, a plan before the trade, notes, and a review after
- **Before and after screenshots** — click, drag-and-drop, or paste with Ctrl+V; up to 6 per section, automatically shrunk to save space
- **Categories** — tag a trade with as many as you like (for example "Funded challenge" or "Nifty options"), then focus the whole dashboard on one
- Instrument and setup autocomplete from your past trades
- Position size calculator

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
- Results by setup, by weekday, by behavior tag, and by category
- Weekly review of the last 8 weeks (Monday to Sunday) and your rule-following streak

### Notes
- Write rules to follow, observations, and lessons
- Filter by type, edit any time, and pin the important ones to the Overview

### Data
- Export and import full backups as JSON (trades, categories, notes, and screenshots)
- CSV export for spreadsheets
- Reminder when your last backup is more than 14 days old
- Light and dark theme, following your system setting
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
| Trades, categories, notes, settings | `localStorage` |
| Screenshots | `IndexedDB` (too large for `localStorage`) |

This means:

- Your data stays private to you by default
- It's tied to one browser on one device — clearing site data, switching browsers, or moving devices will not carry it over
- Private/incognito windows and some embedded previews block storage, so use a normal browser window
- Use **Export backup** regularly to save a `.json` copy, and **Import backup** to restore it or move it to another device. Backups include screenshots and notes, so they can get large if you add many images

## Tech stack

Vanilla HTML, CSS, and JavaScript. No frameworks, no build tooling, no package.json. Fonts are Bricolage Grotesque and Instrument Sans, loaded from Google Fonts (the page falls back to system fonts if they can't load).

## Roadmap ideas

- [x] CSV export alongside JSON
- [x] Tag-level stats (which setups actually have edge)
- [ ] Multiple named rule sets, tracked separately
- [ ] Tags for market conditions (trending, ranging, news day)
- [ ] Printable weekly review

## License

MIT — do whatever you want with it.
