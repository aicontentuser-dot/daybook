# Daybook

Lists, reminders and notes in one simple page. It's a single `index.html` with nothing to build or install.

## 1. Publish the app (GitHub Pages)
1. Create a **public** repo, e.g. `daybook`, and upload **all** of these files together:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `README.md`
2. Go to repo **Settings → Pages → Build and deployment**. Set **Source: Deploy from a branch**, **Branch: main / (root)** and save.
3. After a minute or so, your app is live at `https://<your-username>.github.io/daybook/`.

## Install it on your phone
- **iPhone:** open the link in **Safari**, tap **Share**, then **Add to Home Screen**, then **Add**.
- **Android:** open the link in **Chrome**, tap **⋮**, then **Install app** (or **Add to Home screen**).

The installed app opens full-screen and works offline. On iPhone, it keeps its own storage, separate from Safari, so enter your sync details once more inside the installed app.

## 2. Keep your data private and synced
The app page is public. Your data is not: it lives in a separate private repo.
1. Create a **private** repo, e.g. `daybook-data`. It can be empty.
2. Go to GitHub **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
   - Repository access: **Only select repositories → `daybook-data`**
   - Permissions: **Contents → Read and write**
3. Open Daybook, go to **Settings → Sync across devices**, and enter your username, `daybook-data` and the token. Do the same on every device (and in Instinct's browser).

The token is stored only in that browser's local storage. Because it can access only `daybook-data`, a leaked token can't touch your other repos.

## 3. Using it with Instinct
Text Instinct something like:

> My task app is at https://&lt;you&gt;.github.io/daybook/. To add something, open
> `https://<you>.github.io/daybook/#add=<text>` where `<text>` is URL-encoded,
> e.g. `#add=Buy%20milk%20tomorrow%209am%20%23groceries`.
> Check the Upcoming page each morning and text me what's due today.

Other ways Instinct can add things:
- the **Quick add** box at the top of every page
- `window.daybook.add("…")` if it can run JavaScript on the page
- editing `daybook.json` in the `daybook-data` repo directly (the file's `_about` field describes the format)

## Quick-add phrases
| Type | What it does |
|---|---|
| `#groceries` | puts it in a list (the list is created if it doesn't exist) |
| `tomorrow 6pm`, `fri`, `12 dec`, `5/12`, `on the 5th`, `in 2 hours`, `tonight` | sets a date and time, which makes it a reminder |
| `every day`, `every monday`, `weekdays`, `monthly`, `quarterly` | repeats it |
| `every 3 days`, `every 6 weeks`, `every other week` | custom repeat |
| `!` `!!` `!!!` | sets priority: low / medium / high |
| `note: …` | makes a note instead of a task |
| `checklist: …` | makes a note with tick boxes |
| `table: …` | makes a table (e.g. `table: Contractors #house-repairs`) |

Press and hold a task (right-click on a computer) for quick actions: complete, move to today / tomorrow / next week, edit or delete. In a list, tap **Smart** to switch to **My order** and drag the ⠿ handle to arrange tasks. On a phone: swipe a task right to complete it, left to delete it (with Undo). Tap Lists or Notes again to hide or show the sidebar.

**Cards on Today:** open any table or note and switch on **On Today** to show it as a card on the Today page. A table called “Word of the Day” shows automatically: Daybook picks the row whose date column is today (or the latest earlier one) and shows the word, meaning and example. Tap × to hide a card for the day.

**Pinned lists:** open a list and tap **Pin** to show its open tasks on Today as a small board you can tick off. One pinned list spans the full width, two sit side by side, three share a row (stacked on a phone).

**Calendar:** switch it on under **Settings → Today layout**. Dots mark days with tasks (repeats included). Tap a day to see its tasks and add one straight to that day; with today selected it shows what's coming up.

**Today layout:** in Settings (or the **Customise Today** link at the bottom of Today), reorder the blocks on Today with the arrows and switch the optional ones on or off.

Keyboard: `n` jumps to quick add, `/` searches, `Esc` closes.
