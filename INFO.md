# Time Clock — Quick Reference

---

## Where the app files are

All the source files for the app live here:

    /Users/prathamnagar/Documents/Claude/Projects/Time Clock/

The important files inside are:

- **time_tracker.html** — the actual app UI and all its logic
- **main.js** — tells Electron (the Mac wrapper) how to open the app
- **package.json** — the project config that lists dependencies and build commands
- **INFO.md** — this file

---

## Where the built Mac app is

After you run `npm run package`, the standalone Mac app ends up here:

    ~/TimeClockApp/dist/Time Clock-darwin-arm64/Time Clock.app

Drag that .app file into your Applications folder and you can open it like any other Mac app.

---

## Where your time tracking data is saved

Your sessions, projects, and settings are stored automatically inside macOS's app support folder:

    ~/Library/Application Support/time-clock/Local Storage/

You never need to touch this folder — the app reads and writes it on its own. But if you ever want to **back up your data**, copy that folder somewhere safe.

To open that folder in Finder, open Terminal and type:

    open ~/Library/Application\ Support/time-clock/

---

## How to rebuild the app after making changes

If you edit time_tracker.html and want to update the Mac .app:

1. Copy the updated file into the project folder:
       cp "/Users/prathamnagar/Documents/Claude/Projects/Time Clock/time_tracker.html" ~/TimeClockApp/index.html

2. Rebuild:
       cd ~/TimeClockApp && npm run package

3. The new .app will be at the same location as before. Drag it to Applications again to replace the old one.

---

## How to export your 5-day report

Open the app, click the **"↓ Export 5-Day Report"** button in the top-right corner. It downloads a self-contained HTML file to your Downloads folder. Open it in any browser — no internet needed — and it shows:

- Total hours and daily average
- Your best day
- Day-by-day breakdown with every session listed
- Time split by project

---

## Quick recap

| Thing                  | Location                                                              |
|------------------------|-----------------------------------------------------------------------|
| App source files       | ~/Documents/Claude/Projects/Time Clock/                              |
| Built Mac app          | ~/TimeClockApp/dist/Time Clock-darwin-arm64/Time Clock.app           |
| Your tracking data     | ~/Library/Application Support/time-clock/Local Storage/              |
| Exported reports       | ~/Downloads/ (wherever your browser saves downloads)                 |
