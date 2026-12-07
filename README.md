# Lift Log

Live at https://taylorfreem-creator.github.io/lift-log/ (GitHub Pages from `main`). Install it from Chrome: ⋮ → Add to Home screen.

Phone web app for a two-day (Day A / Day B) lifting program.

- **This week:** each day's exercises with target weight per set. Type actual weight × reps, or tap ✓ to log a set as planned. RPE per exercise, session notes, bodyweight. Smith machine lifts show the plates to load on each side (bar weight and plates are set in Settings; default 25 lb bar).
- **End week:** sends the week plus recent history to Claude, which writes notes on each session and sets next week's weights, which then appear as targets. Without an API key it copies this week's weights forward. "Undo last End week" is in Settings.
- **Trends:** per exercise, top set and estimated 1RM (Epley) by week, plus a table of every session.
- **History:** every week with logged sets, notes and Claude's reviews.
- **Import history:** paste copied spreadsheet text or chat messages; Claude converts them into weeks.

Data lives in the browser's localStorage on the device. Use Settings → Export JSON for backups.
No personal data is stored in this repo: a fresh install starts with the program and no numbers. Load history with Settings → Restore JSON (a backup file) or Import history.

## Android app

`android/` wraps the page in a WebView, like Daily Tally's app. The **Build Lift Log APK** workflow builds it on every push to `main`, signs it with the same key as Daily Tally, and posts `LiftLog.apk` to the `latest` release (once the `KEYSTORE_B64` and `KEYSTORE_PASSWORD` secrets are set). Its data is separate from the browser version: use Export / Restore JSON to move it.
