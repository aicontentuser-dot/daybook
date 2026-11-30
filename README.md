# Daybook

Lists, reminders and notes in one simple page. It's a single `index.html` with nothing to build or install.

## 1. Publish the app (GitHub Pages)
1. Create a **public** repo, e.g. `daybook`, and upload `index.html` (and this README).
2. Go to repo **Settings → Pages → Build and deployment**. Set **Source: Deploy from a branch**, **Branch: main / (root)** and save.
3. After a minute or so, your app is live at `https://<your-username>.github.io/daybook/`.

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
| `tomorrow 6pm`, `fri`, `12 dec`, `5/12`, `in 2 hours`, `tonight` | sets a date and time, which makes it a reminder |
| `every day`, `every monday`, `weekdays`, `monthly`, `yearly` | repeats it |
| `!` `!!` `!!!` | sets priority: low / medium / high |
| `note: …` | makes a note instead of a task |

Keyboard: `n` jumps to quick add, `/` searches, `Esc` closes.
