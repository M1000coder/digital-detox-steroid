# 🌿 Digital Detox Steroid

**Screen time translated into days of your life.**

Built for anyone who wants their evenings back: twelve calculators that answer in seconds, plus a local **Detox plan** board for the real follow-through — in one file, entirely in your browser, with no account and nothing uploaded.

![Digital Detox Steroid](assets/hero.svg)

## Why it helps

Big platforms bury simple questions behind sign-ups and subscriptions. Here the number you need is one tap away, your inputs never leave your device, and the board remembers what you decided to do next.

## How it works (the proof)

Every tool shows its inputs with editable assumptions — factors, rates and prices are fields, not hidden constants — and recomputes live from standard formulas. Favourites, copyable summaries and JSON import/export are built in; the board persists in localStorage on this device only. The same formulas are exercised by automated tests (`node tests/test.js`), including that each result actually reacts when its first input changes.

## Try it in 60 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/digital-detox-steroid/

Pick a tool, replace the example numbers with yours, read the result, then add one entry to the Detox plan board (for example: Phone outside bedroom / tonight).

## The 12 tools

- **Screen hours per week** (h/week) — fields: Screen hours per day, Days
- **Phone pickups per day** (pickups/day) — fields: Pickups per hour, Awake hours
- **Social media per year** (days/year) — fields: Minutes per day
- **Notifications per day** (per day) — fields: Apps notifying, Notifications per app/day
- **Focus time recovered** (h/week) — fields: Minutes saved per day, Days
- **Bedtime screen cut** (minutes saved) — fields: Bedtime screen (minutes), Cut (%)
- **App limit remaining** (minutes) — fields: Daily limit (minutes), Used (minutes)
- **Reading instead of scrolling** (pages/year) — fields: Minutes per day, Reading speed (words/min), Words per page
- **Weekend offline hours** (h) — fields: Waking hours, Offline share (%)
- **Mobile data per month** (GB/month) — fields: GB per day, Days
- **Subscriptions per year** (€/year) — fields: Subscriptions, Average monthly price (€)
- **Streak completion** (%) — fields: Days done, Goal days

## Honest limits

- Wellbeing effects vary by person; this counts time, it does not diagnose anything. Persistent distress deserves human support.
- Local-first means no shared multi-user sync, no payments and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load. Avoid storing sensitive personal details in the board.

## Run the tests

```bash
node tests/test.js
```
