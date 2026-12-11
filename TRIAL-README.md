# Planit trial build (R0 + R1 + LOCK IN)

## How to try it

1. In your GitHub repo `Planitt-`, create a folder named `trial`.
2. Upload every file from this zip into `trial/`. Leave your current root files untouched.
3. After GitHub Pages redeploys (about 1 minute), open https://sciencefly.github.io/Planitt-/trial/

The trial copies your existing planner and drawings once, the first time you open it on a device. After that it keeps its own storage (`pl26-trial`, `orbt:`), so nothing you do in the trial changes the live app. The trial shows "· trial copy" next to the date.

## Going live later

When you're happy with the trial, copy `index.html` and `sw.js` from `trial/` to the repo root. Keep the root `manifest.webmanifest`, which uses the name "Planit". At the root, the same code automatically uses your real data. Before upgrading, it makes an automatic backup and migrates the data to schema v2. Export a backup first anyway.

## What changed

**Data safety**
- The saved data now carries a schema version (`v: 2`). Old data is migrated additively, and the original fields are kept.
- An automatic backup is made before the migration, an import or a restore (the last 3 are kept). They are listed in Setup → Your data with a Restore button.
- Setup → Your data has Export and Import, covering planner data plus drawings in one JSON file, along with storage used and the last export date.
- A visible warning appears if the device storage is full. Before, Planit failed silently.

**Day to-do list (requirement)**
- Up to 10 to-dos per date: add, tick, edit, reorder, delete, and "Move unfinished to next day".
- The old Task 1–3 entries are moved into the list automatically.
- Synced views: to-dos appear in the Week day cards (tickable) and as ☑ done/total chips in Month cells.

**Bug fixes**
- Ticking a "(part)" segment now logs only those hours, and the rest is rescheduled. Before, it completed the whole block. Statistics, month hours and chapter progress all count partial progress.
- "Load example" can't create duplicate ids anymore.
- Deleting a subject or chapter also removes its leftover progress and unlinks its study sessions. A chapter with progress asks before it is deleted.
- Colour swatches no longer sway. They had shared a CSS class with the Garden flowers.
- Timer notifications say "Planit" instead of "ORBITE".
- Past weekly reviews can be paged with ‹ ›.
- Month days and Week day headers work with the keyboard, and checkboxes have labels.
- Removed dead CSS and a stray meta tag. The service worker cache was bumped to `planner-v5`.

**Not in this build:** storing past daily plans, categories, task breakdown, Habits, Learn, and AI. Those are R2 and later in the roadmap.

## LOCK IN 2027 upgrade (new in this build)

- **Themes:** LOCK IN (black, orange, condensed type; the default in the trial), COSMIC, LIGHT, and your existing GARDEN with Newton. Themes are CSS tokens, so a new one is one block of variables.
- **Profile replaces Setup:** Profile, Appearance, Preferences, Data and About. Every old setting is still there: subjects and chapters are under Preferences, backup and restore under Data, the daily hour limit under Profile.
- **Slide to activate:** pick a theme, then drag the handle to the end. It needs about 96% of the travel, so accidental touches do nothing, and it springs back otherwise. Keyboard: focus the handle and press Enter. There is also an "Activate without sliding" button. Vibration feedback is used where the device supports it.
- **Appearance is stored separately** from planner data (`pl26-ui`, or `pl26-ui-trial` in the trial). Resetting appearance never touches your planner.
- **Accent colour** for LOCK IN (orange, amber, red, bone), plus "Reduce animations" and haptics toggles.
- The service worker cache is now `planner-v6`. If you still see the old design, fully close and reopen the app.
- The Google font Barlow Condensed is used for headings when online. Offline, devices fall back to a system condensed font.
