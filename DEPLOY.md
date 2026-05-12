# How to Host Time Tracker on the Web (Free)

Stack: **Supabase** (database) + **Netlify** (hosting)
Time needed: ~10 minutes total.

---

## Step 1 — Create a Supabase account and project

1. Go to https://supabase.com and sign up for free (GitHub login is fastest)
2. Click **New project**
3. Give it a name like `time-clock` and pick a region closest to you
4. Set a database password (save it somewhere, though you won't need it often)
5. Wait ~1 minute for the project to spin up

---

## Step 2 — Create the sessions table

1. In your Supabase project, click **SQL Editor** in the left sidebar
2. Click **New query**
3. Paste this SQL and click **Run**:

```sql
create table sessions (
  id           text primary key,
  user_name    text not null,
  project_id   text,
  project_name text not null,
  start_time   bigint not null,
  end_time     bigint not null,
  duration     bigint not null,
  created_at   timestamptz default now()
);

-- Allow public read/write (the URL is your "password")
alter table sessions enable row level security;
create policy "open access" on sessions for all using (true) with check (true);
```

You should see "Success. No rows returned." — that means it worked.

---

## Step 3 — Get your Supabase credentials

1. In Supabase, go to **Project Settings** → **API**
2. Copy two things:
   - **Project URL** — looks like `https://abcdefgh.supabase.co`
   - **anon / public key** — a long string starting with `eyJ...`

---

## Step 4 — Add your credentials to the app

1. Open `time_tracker.html` in any text editor
2. Find these two lines near the bottom (inside the `<script>` tag):

```
const SUPABASE_URL = 'PASTE_YOUR_URL_HERE';
const SUPABASE_KEY = 'PASTE_YOUR_KEY_HERE';
```

3. Replace the placeholder text with your actual URL and key:

```
const SUPABASE_URL = 'https://abcdefgh.supabase.co';
const SUPABASE_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...';
```

4. Save the file.

---

## Step 5 — Deploy to Netlify

1. Go to https://netlify.com and sign up for free
2. On your dashboard, look for the box that says **"drag and drop your site folder here"**
3. Drag just the `time_tracker.html` file into that box
4. Netlify will give you a URL like `https://silly-name-123456.netlify.app`

That's your app — live on the internet.

---

## Step 6 — Share with your co-founder

Send them the Netlify URL. That's it. No login, no password.

When either of you opens the app for the first time, it asks for your name.
Type your name (e.g. "Pratham") — use the same name every time.
All sessions are saved to Supabase and both of you see each other's data in real time.

---

## How it works day-to-day

- Open the URL → type your name once → start tracking
- Sessions save to the cloud automatically when you hit Stop
- The "Recent Sessions" panel shows both of your sessions with colored name tags
- The "Team (7d)" chart tab shows combined hours for the week
- The export button now generates a **team report** showing each person's contribution

---

## Optional — rename your Netlify URL

In Netlify → Site settings → Site information → you can change the random name
to something like `mytimeclock` → giving you `https://mytimeclock.netlify.app`

---

## Where everything lives (updated)

| Thing                  | Location                                                          |
|------------------------|-------------------------------------------------------------------|
| App HTML file          | ~/Documents/Claude/Projects/Time Clock/time_tracker.html         |
| Session data           | Supabase → your project → Table editor → sessions table          |
| Hosted app URL         | Your Netlify site URL (e.g. https://mytimeclock.netlify.app)     |
| Local projects/settings| ~/Library/Application Support/time-clock/ (Mac app only)        |

---

## Updating the app later

If you make changes to `time_tracker.html`:
1. Go to Netlify → your site → **Deploys**
2. Drag the updated file into the deploy drop zone
3. It re-deploys in seconds — same URL, no downtime

---

## To see your raw data

Go to Supabase → **Table Editor** → `sessions` table.
You can see every session ever tracked, filter by user, export to CSV, etc.
