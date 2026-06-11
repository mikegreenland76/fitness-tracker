# Fitness Tracker

A single-file web app for tracking workouts, body composition, and strength goals. No frameworks, no dependencies — just open `index.html` in your browser.

## Features

- **Workout Log** — log exercises with sets, reps, weight, RPE; auto-calculates volume
- **Personal Records** — auto-detected from workout history with PR badges
- **Body Metrics** — track weight, body fat, and measurements with SVG trend charts
- **Goals** — set targets with progress rings and deadline tracking
- **Weekly Planner** — plan workouts across a 7-day grid
- **Dashboard** — at-a-glance stats, streak counter, recent activity, motivational quotes
- **Dark Mode** — toggle between light and dark themes
- **Data Portability** — export/import all data as JSON; everything stored in localStorage

## Getting Started

1. Download `index.html`
2. Open it in any modern browser
3. Fill in your profile on the welcome screen
4. Start logging workouts

No server, no install, no account required. Works offline.

## Tech

- Vanilla HTML/CSS/JS (ES6+)
- SVG charts (no Chart.js or D3)
- CSS custom properties for theming
- Mobile-first responsive layout
- localStorage for persistence
