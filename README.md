# Training Log

A personal workout tracker that runs in your browser. Log lifts set by set, cardio, calories, protein, steps, waist and body weight. It's built around a 4-day upper/lower plan with phase-based nutrition targets.

It's one HTML file: no build step, no server, no account. Your data stays in your browser's local storage on your device.

## Features

- **Plan days:** Upper A, Lower A, Upper B, Lower B and an optional Delts & Arms day. Each loads its exercises with target sets × reps and a coaching note. Today's scheduled day is highlighted (Mon/Tue/Thu/Fri/Sat).
- **Set logging:** weight × reps for every set. Each exercise shows what you did last time, and the boxes show last session's numbers as faint hints.
- **Cardio:** type, minutes, miles and calories burned.
- **Fuel & body:** calories, protein, steps, body weight and waist, checked live against your current phase's targets.
- **Phases:** set automatically from your latest weigh-in.

  | Phase | Weight | Calories/day | Steps/day |
  | --- | --- | --- | --- |
  | 1 | above 300 lb | 2,800–3,000 | 8,000–10,000 |
  | 2 | 300 down to 270 lb | 2,600–2,800 | 9,000–11,000 |
  | 3 | under 270 lb | 2,400–2,600 | 10,000–12,000 |

  Protein target is 220–240 g in every phase. The goal weight is 250 lb.
- **Rest timer:** 1:00 / 1:30 / 2:00 / 3:00, and it vibrates when time's up on phones that support it.
- **History:** every logged day, with tap to edit and "Repeat today" to reuse a past workout.
- **Progress:** phase card with a progress bar to the goal, weekly stats, a body-weight chart, an estimated 1-rep max chart per lift (Epley formula), a personal records table and weekly totals.
- **Backup:** download a JSON backup, import it on another device, or export a CSV for spreadsheets.
- **Works fully offline:** fonts, icons and the app are all bundled, with nothing loaded from other sites. After the first visit it opens with no internet, and the header says "works offline" once it's ready.

## Put it online with GitHub Pages (free)

1. Create a new repository on GitHub, for example `training-log`.
2. Upload every file in this folder to it, keeping the `icons` folder: **Add file → Upload files**, drag them in, then **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, then pick branch `main` and folder `/ (root)`, and click **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/training-log/`.

Or from a terminal:

```bash
git init
git add .
git commit -m "Training Log"
git branch -M main
git remote add origin https://github.com/<your-username>/training-log.git
git push -u origin main
```

Then turn on Pages as in step 3.

## Add it to your phone's home screen

- **iPhone (Safari):** open the site, tap **Share → Add to Home Screen**.
- **Android (Chrome):** open the site, tap **⋮ → Install app** or **Add to Home screen**.

It opens full screen like an app and works without signal in the gym.

**Getting offline-ready:** open the site once while you're online and wait for the header to say *works offline*. Then add it to your home screen and open it from there once while still online. After that it works in airplane mode. Each new update downloads the next time you open it with signal.

> Opening `index.html` straight from your phone's Files app won't work offline reliably, because browsers limit storage and offline features for local files. Host it on GitHub Pages and install it from there.

## Your data

- Everything is saved in your browser's local storage on that one device and browser. Nothing is sent anywhere, and GitHub never sees it.
- Clearing your browser's site data deletes your log. **Download a backup** from the History tab every week or two.
- To move to a new phone, download a backup on the old one and use **Import backup** on the new one. Importing merges days, and a day in the file replaces the same date on the device.
- On iPhone, Safari can clear storage for sites you haven't opened in a few weeks. Installing to the home screen and opening it regularly avoids that, and backups are the safety net.

## Customize

Everything is in `index.html`, in the `<script>` near the bottom:

- `PLAN`: the workout days. Each exercise is `[name, sets, reps, note]`.
- `SCHED`: which plan day falls on which weekday (0 = Sunday … 6 = Saturday).
- `phase()`: the weight breakpoints and calorie/step targets for each phase.
- `PRO`: the protein range in grams.
- `GOAL`: the goal weight in lb.

If you change files after installing, bump `CACHE` in `sw.js` (for example `training-log-v3`) so phones pick up the new version.

## Files

```
index.html              the whole app
manifest.webmanifest    install-to-home-screen settings
sw.js                   offline support
icons/                  app icons
fonts/                  bundled Barlow fonts (SIL Open Font License, see fonts/OFL.txt)
```

## License

MIT. See [LICENSE](LICENSE).
