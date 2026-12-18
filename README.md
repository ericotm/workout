# Workout Tracker

A home-screen web app. All data is stored on the phone (browser storage). Nothing is sent anywhere.

## Install via Home Assistant (recommended)
1. Copy this whole folder to your HA config as `/config/www/workout/`
   (use the File editor, Studio Code Server or Samba add-on).
2. On your phone, open `https://<your-home-assistant>/local/workout/index.html`
   (Nabu Casa URL or your HTTPS address).
3. Add it to your home screen:
   - iPhone (Safari): Share → Add to Home Screen
   - Android (Chrome): ⋮ → Add to Home screen / Install app
4. Open it from the home-screen icon from then on. It works offline when served over HTTPS.

Notes
- Files under `/local/` can be opened by anyone who knows the URL, but they only contain the app, never your data.
- Data lives on the phone that logs it. Use Settings → Download full backup now and then, and Restore to move to a new phone.
- After updating the files, close and reopen the app (twice) to pick up the new version.

## Files
- index.html: the whole app
- manifest.json, sw.js, icons: home-screen install + offline support

## Data model (for the future food tracker / meta coach)
localStorage keys: `wt.sessions`, `wt.activities`, `wt.program`, `wt.settings`, `wt.draft`.
Weights are stored in kg (`weightKg`), distances in km, dates as local `YYYY-MM-DD`.
Each session: `{id, dayId, dayName, date, startedAt, finishedAt, warmupChecklist[], sets[{exId, exName, group, setNo, side, weightKg, reps, warmup, metric}]}`.
Each activity: `{id, type, date, durationMin, distanceKm, elevationM, effort, notes}`.
The JSON backup contains all of it with a `schema` version.
