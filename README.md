# Kibble

A running calorie balance that never resets. Not a food diary — a glorified calculator with memory.

- **The number is "calories left to eat today."** It rolls over forever; a surplus or a deficit carries into tomorrow.
- **Your BMR is credited once a day**, in a lump, at whatever hour you set the day to start (default 3am).
- **Eat** subtracts, **burned** adds. Everything lands in a history you can scroll.
- Works offline, installs to your home screen, stores everything on the device.

## The balance can't drift

Nothing stores a running total. The balance is recomputed as the sum of every entry in the ledger, every time it's shown. A bad write can lose an entry, but it can never leave the number quietly wrong.

## The daily credit needs no background job

Phones kill scheduled tasks, so nothing is scheduled. The app records the last day it credited; on every open it counts how many day-boundaries have passed since then and posts one BMR entry for each, backdated to that day's start. Open it after four days away and you get four credits, timestamped correctly. Open it five times in one day and you get one.

## Install

Open the page on your phone, then:

- **iOS Safari** — Share → Add to Home Screen
- **Android Chrome** — menu → Add to Home screen / Install app

Installing matters. iOS evicts storage for ordinary Safari tabs after about seven days of not visiting the site; installed home-screen apps are exempt. Use the installed icon, not a bookmark.

## Backups

Settings → Export backup writes a JSON file of every entry. Do it occasionally. Restoring replaces everything on the device.

Clearing your browser data, or "Erase everything" in settings, wipes the ledger. There is no server and no account, so a lost or wiped phone means a lost history unless you have an export.

## Files

| File | |
|---|---|
| `index.html` | The whole app — markup, styles, logic |
| `sw.js` | Service worker, offline cache |
| `manifest.webmanifest` | Install metadata |
| `icon-*.png` | Home-screen icons |

No build step, no dependencies. Edit `index.html` and reload.

## Running locally

```bash
python -m http.server 8765
```

Then open `http://localhost:8765`. A plain `file://` open works too, but service workers are disabled there, so there's no offline mode.
