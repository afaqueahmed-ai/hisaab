# Hisaab: Expense Tracker and Bill Splitter

Hisaab is a free, private web app for tracking daily spending and splitting shared bills.
It needs no account, no server and no internet connection after the first visit.

## Features

- Add expenses with a category, note and date
- Monthly overview: total spent, average per day and spending by category
- Optional monthly budget with a progress bar and warnings at 80% and 100%
- Bill splitter for friends, roommates and trips: add people and bills, and see the
  smallest set of payments that settles everyone up
- Export to CSV, back up and restore as JSON
- Works offline and can be installed on a phone home screen (PWA)
- Your data stays in your browser's local storage and is never sent anywhere

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy

The app is a static site. Enable GitHub Pages for the `main` branch (root folder) in the
repository settings to host it for free.

## Tech

Plain HTML, CSS and JavaScript with no dependencies.

## Privacy

All data is stored in `localStorage` on your device. Clearing browser data removes it, so use
the backup button in Settings from time to time.
