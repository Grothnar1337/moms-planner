# Mom's Daily Planner

A simple, mobile-friendly daily planner and checklist app built for independent daily living. Designed to be easy to read and use on a phone, with large text and tap targets.

## Features

- **5 daily sections** — Morning Routine, Medications, Lunch & Midday, To-Do Today, and Evening Routine
- **Pre-loaded tasks** covering medications, meals, dog care, and wellness habits
- **Blood pressure logging** — tapping the "Take blood pressure" task opens a log form before it can be checked off; readings are saved with timestamps
- **Daily auto-reset** — checkboxes clear automatically each morning; one-off to-do tasks are removed, permanent ones stay
- **Progress bar** with encouraging messages as tasks are completed
- **Notes section** for anything on her mind that day
- **Dark mode** toggle
- **Large text and buttons** optimized for readability and easy tapping
- **Fully editable** — tasks can be added, edited, or deleted in any section
- **Offline capable** — no internet required after first load

## Data & Privacy

All data (BP readings, task states, notes) is stored locally in the browser via `localStorage`. Nothing is sent to any server. Clearing browser cache will erase saved data.

## Deploying Updates

1. Download the updated `daily-planner.html` from Claude
2. Rename it `index.html`
3. Drop it into this repo folder, replacing the old file
4. Push to GitHub:

```bash
git add .
git commit -m "update planner"
git push
```

Live at: **https://grothnar1337.github.io/moms-planner**

> Pushing a new version of the file does **not** erase any saved data (BP log, added tasks, etc.) — that lives in the browser's local storage on her phone and is unaffected by file updates.

## Storage Key

The app uses `localStorage` key `moms-planner-v2`. If seed data ever needs a hard reset (e.g. adding new default tasks), bump this to `v3` in the HTML — this forces a fresh load for all users.

## Built With

- Plain HTML, CSS, JavaScript — no frameworks or build tools
- Hosted on GitHub Pages
- Fonts: Lora (serif) + DM Sans + DM Mono via Google Fonts
