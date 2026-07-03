# Countdown Timer

Countdown timer with H:M:S input, pause/resume, auto-reset on alarm, and a Google-style light UI. No dependencies, runs in the browser.

---

## Features

- Set duration using separate Hours, Minutes, and Seconds inputs
- Start, Pause / Resume, and Reset controls
- Alarm beep when timer reaches zero — stops and resets automatically when dismissed
- Activity note area to describe the current session
- Tab title updates with the live countdown so you can track it from other tabs
- Google-style light UI built with Roboto font and Material-inspired card layout

---

## Tech Stack

- Vanilla HTML, CSS, JavaScript — no frameworks or dependencies
- [Roboto](https://fonts.google.com/specimen/Roboto) + [Roboto Mono](https://fonts.google.com/specimen/Roboto+Mono) via Google Fonts

---

## Running Locally

Just open `index.html` in any browser — no server needed since this app makes no external API calls.

```bash
open index.html
```

Or right-click `index.html` → **Open with** → your browser.

---

## Project Structure

```
timer-app/
├── index.html     # All markup, styles, and logic in one file
└── beep.mp3       # Alarm sound played on timer completion
```
