# ⏱ ClockWise

A lightweight, real-time team time tracker built as a single HTML file. Track your work sessions, see your co-founder's activity live, and export reports — no login required beyond a name.

**Stack:** HTML · CSS · JavaScript · [Supabase](https://supabase.com) (database + real-time) · [Netlify](https://netlify.com) (hosting) · [Electron](https://electronjs.org) (optional Mac app)

---

## Features

- **Live timer** with pause/resume and idle auto-detection
- **Real-time sync** — both users see each other's sessions instantly
- **Team presence** — see who's currently tracking and on what project
- **Projects & clients** — colour-coded, rename/delete anytime
- **Session notes** — add a quick note when you stop the timer
- **Manual time entry** — log past sessions you forgot to track
- **Edit & delete sessions** — fix mistakes directly in the table
- **Daily goal bar** — visual progress toward your hours target
- **Momentum strip** — streak, longest session, top project, totals, avg
- **Charts** — daily, by project, and team combined (7-day)
- **Flexible export** — pick any range (7d / 14d / 30d / 90d / all time) and download a self-contained HTML report
- **Keyboard shortcuts** — start, stop, pause, export without touching the mouse
- **Works as a Mac desktop app** via Electron

---

## Live App

Hosted on Netlify + Supabase. Open the URL → enter your name once → start tracking.

> Both users open the same URL. Use the same name every session so your data stays linked.

---

## Setup — Host It Yourself (Free)

### 1. Create a Supabase project

1. Go to [supabase.com](https://supabase.com) and sign up (GitHub login is fastest)
2. Click **New project**, name it `clockwise`, pick a region
3. In the left sidebar → **SQL Editor** → **New query**, paste and run:

```sql
create table sessions (
  id           text primary key,
  user_name    text not null,
  project_id   text,
  project_name text not null,
  start_time   bigint not null,
  end_time     bigint not null,
  duration     bigint not null,
  notes        text default '',
  created_at   timestamptz default now()
);

alter table sessions enable row level security;
create policy "open access" on sessions for all using (true) with check (true);
```

4. Go to **Project Settings → API** and copy:
   - **Project URL** — looks like `https://xxxxxxxx.supabase.co`
   - **Publishable (anon) key** — starts with `eyJ...`

### 2. Add your credentials to the app

Open `time_tracker.html` in any text editor and find these two lines near the bottom:

```js
const SUPABASE_URL = 'PASTE_YOUR_URL_HERE';
const SUPABASE_KEY = 'PASTE_YOUR_KEY_HERE';
```

Replace the placeholders with your actual URL and key. Save the file.

> ⚠️ Do not replace the placeholder text anywhere else in the file — the app uses it to detect whether Supabase has been configured.

### 3. Deploy to Netlify

1. Go to [netlify.com](https://netlify.com) and sign up for free
2. On your dashboard, drag `time_tracker.html` into the deploy drop zone
3. Netlify gives you a URL like `https://random-name.netlify.app` — that's your live app

**To update later:** drag the updated `time_tracker.html` into Netlify → Deploys → deploy drop zone. Same URL, instant redeploy.

---

## Keyboard Shortcuts

| Action | Key |
|---|---|
| Start / Stop timer | `Space` |
| Pause / Resume | `P` |
| Add time manually | `M` |
| Export report | `E` |
| Close any modal | `Esc` |

---

## Exporting Reports

Click **↓ Export** (or press `E`) and choose your time range:

- Last 7, 14, 30, or 60 days
- Last 3 months or year
- All time

Downloads a self-contained `.html` file — open in any browser, no internet needed. Shows team total, active days, daily breakdown with all sessions, and a per-person contribution chart.

---

## Settings

Accessible in the left panel:

| Setting | Default | Description |
|---|---|---|
| Idle detection | On | Auto-pauses the timer when no mouse/keyboard activity is detected |
| Idle threshold | 5 min | How long before the timer pauses itself |
| Daily goal | 8 hours | Sets the progress bar target |

---

## Build as a Mac Desktop App (Electron)

You can wrap the app into a standalone `.app` that lives in your Dock.

### Prerequisites

- [Node.js](https://nodejs.org) installed on your Mac

### Steps

```bash
# 1. Go to the project folder
cd "/Users/prathamnagar/Documents/Claude/Projects/Time Clock"

# 2. Install dependencies
npm install

# 3. Copy the HTML to the Electron entry point
cp time_tracker.html ../TimeClockApp/index.html   # adjust path if needed

# 4. Build the .app
npm run package
```

The built app will be at:
```
dist/Time Clock-darwin-arm64/Time Clock.app
```

Drag it to your `/Applications` folder and open it like any Mac app.

### Rebuilding after changes

```bash
cp time_tracker.html ~/TimeClockApp/index.html
cd ~/TimeClockApp && npm run package
```

---

## Where Everything Lives

| Thing | Location |
|---|---|
| App source | `time_tracker.html` in this repo |
| Session data | Supabase → Table Editor → `sessions` |
| Hosted app | Your Netlify URL |
| Mac app (built) | `~/TimeClockApp/dist/Time Clock-darwin-arm64/` |
| Local settings | `~/Library/Application Support/time-clock/` (Mac app only) |

---

## Raw Data Access

Go to **Supabase → Table Editor → sessions** to see every session ever tracked. You can filter by user, sort by date, or export to CSV directly from there.

---

## Tech Notes

- All session data lives in Supabase (PostgreSQL). The app uses Row Level Security with an open policy — the Supabase URL acts as a shared secret between users.
- Real-time sync uses Supabase's `postgres_changes` subscriptions.
- Team presence (who's currently tracking) uses Supabase Presence channels.
- Projects, settings, and your name are stored in `localStorage` — they stay on your device.
- The entire app is a single `.html` file with no build step required.

---

## License

MIT — use it however you like.
