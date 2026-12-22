# Trading Trainer

A free Android training app for landing (and levelling up in) a buy-side
trading seat. Five minutes a day, plus one deep-dive mission a week.

## What it is

- **Daily drill (5 min)** — one concept, one scenario question, with an
  explanation. Topics rotate across algo selection, TCA, ETF trading,
  fixed income, block negotiation, market microstructure, commodities,
  risk, and compliance.
- **Adaptive engine** — the first week samples every topic evenly to learn
  where you're strong vs struggling. After that, drills weight toward your
  weak and under-sampled areas (strong topics get maintenance reps), missed
  questions resurface via spaced repetition (+3 days, then +7), and
  difficulty ramps with your per-topic mastery.
- **1-hour missions** — structured deep dives: how a mid-size buy-side desk
  runs, fixed-income workflow end-to-end, ETF trading, TCA storytelling,
  commodities transfer, and head-of-trading interview prep.
- **Interview sparring** — likely questions with answer frameworks. Answer
  out loud first, then check.
- **Networking tracker** — a simple editable list for informational
  conversations (starts with one example placeholder; make it yours).
- **Progress** — streak, accuracy, per-topic mastery bars, focus areas, and
  a one-tap weekly stats export you can paste to a coach or AI assistant.

Progress is stored only on your phone. Nothing is uploaded.

## Install (Android sideload)

1. Download `trading-trainer-public.apk` to your phone. Make sure the file
   name ends in `.apk` — if your browser saves it without the extension,
   rename it to add `.apk` or Android won't know how to open it.
2. Tap the file. When prompted, allow "Install unknown apps" for your
   browser or Files app.
3. Play Protect may warn the app is from an unknown developer (it is
   debug-signed, not distributed via the Play Store). Tap
   "More details" → "Install anyway" if you're comfortable proceeding.
4. Requires Android 8.0 (API 26) or newer.

Updates install over the top and keep your progress.

## Content updates

The app ships with a full embedded question bank and works offline. On
open it also checks this repo for a newer content pack
(`content-public.json`) and merges any new drills, missions, and interview
questions automatically — no reinstall needed. If you're offline, it uses
the last downloaded pack.

## Disclaimer

Training and interview-preparation material only — not financial advice,
not investment research, and not a recommendation to buy or sell any
security. Market-structure details change; verify anything you plan to
rely on professionally.
