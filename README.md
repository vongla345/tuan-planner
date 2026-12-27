# tuần. — weekly planner

A minimal weekly planner in a single HTML file: projects that span weeks or months, one-time and repeating tasks with daily targets and per-day notes, deadline reminders, Reminders-style smart lists, drag & drop, and daily / weekly / monthly reviews.

**Live:** https://vongla345.github.io/tuan-planner/

## Main views
- **Week plan:** each task gets a day and a rough part of day (morning / afternoon / evening); a week calendar shows what to do each day with its deadline, daily habits hidden. Drag to re-plan.
- **Sessions:** a one-time task can be split into any number of sessions — several days and several parts of the same day — each with its own note and checkbox; the task is done when all sessions are ticked.
- **Today:** the selected day grouped by morning / afternoon / evening, with deadlines due soon.
- **Motivation (Review → Progress):** points, levels, day streaks, checkpoints, your own XP rewards, daily quotes.

## Your data
- Saved in your browser (`localStorage`) under this URL, so **new deploys never erase it**.
- Before each new version and once a day, a restore point is kept (last 10) — ⚙ Settings → *Restore points*.
- Data does **not** sync between devices/browsers — use ⚙ Settings → *Download backup* / *Import file*. The app nudges you if your last backup is older than 7 days.
- Safari on iPhone may clear site data after 7 days without a visit; adding the site to the Home Screen avoids this.

## Deadline reminders (Deadlines tab)
- In-app: “Coming up” box + badge on the Deadlines tab.
- Telegram: daily digest of today’s tasks and deadlines via your own bot (token stays in your browser).
- Phone calendar: download `.ics` (deadlines + repeating tasks with alerts) or add any deadline to Google Calendar.
- Telegram can pin the digest and keep it updated as you tick tasks off.
- Lock screen image of today’s plan.
- Browser notifications while a tab is open.
- On iPhone: open the site in Safari → Share → *Add to Home Screen* to use it like an app.
