# Focus Sprint Coach

Guided focus timer that pairs Pomodoro-style sessions with quick emotional and energy check-ins. Capture how each block felt, watch your daily energy line chart update in real time, and tweak presets or reminders without leaving the dashboard.

## Features
- Pomodoro-style session queue with keyboard shortcuts (`Space` to play/pause, `Enter` to end/skip).
- Feedback modal after every block for emotion (1-5 scale), energy slider, and optional notes.
- Daily log with adherence stats, editable entries, and day reset.
- Energy trajectory chart (Recharts) for today’s focus sessions plus qualitative insights.
- Preset picker and auto-start/sound/vibration toggles persisted in localStorage.

## Getting Started

```bash
npm install --cache .npm-cache
npm run dev
```

Open `http://localhost:5173` and keep the console open for keyboard shortcut hints.

### Local dev tips
- If macOS quarantines native binaries, clear it once: `xattr -dr com.apple.quarantine node_modules`.
- If port `5173` is blocked, run `npm run dev -- --host 127.0.0.1 --port 5174`.

## Scripts
- `npm run dev` – start Vite in development mode.
- `npm run build` – type check (`tsc -b`) and produce a production bundle.
- `npm test` – run Vitest + Testing Library hook specs.
- `npm run preview` – serve the production bundle locally.

## Keyboard Cheatsheet
- `Space` - toggle play / pause (or acknowledge feedback prompt).
- `Enter` - mark the current block complete / skip.
- `Esc` - dismiss feedback modal without logging.

## Tech Stack
- Vite + React 19 + TypeScript
- Tailwind CSS 3.4, Zustand, Day.js
- Recharts for sparkline visualisation
- Vitest + Testing Library for hooks and store behaviour

## Publish to GitHub
1. Initialize and commit locally:
   ```bash
   git init
   git add .
   git commit -m "chore: initial commit"
   ```
2. Create a GitHub repo (empty, no README/license).
3. Point to the remote and push:
   ```bash
   git remote add origin https://github.com/<your-username>/<repo>.git
   git push -u origin main
   ```
