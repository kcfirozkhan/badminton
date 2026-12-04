# 🏸 Badminton Live – your installable app

These files turn the Google Apps Script link into a phone app with its own icon,
full screen, and one link that never changes. Hosting is free on GitHub Pages.

## Files
| File | What it is |
|---|---|
| index.html | The app's front page – opens your Google app full screen |
| manifest.webmanifest | App name, colours and icons (makes it installable) |
| sw.js | Keeps the front page on the phone so it opens instantly |
| icon-*.png, apple-touch-icon.png, favicon-32.png | App icons |
| icon.svg | Icon source (not needed by the app) |

## One-time setup (about 10 minutes, on a computer is easiest)
1. Go to **github.com** → **Sign up** (free). Pick a short username, e.g. `jawharabadminton`.
2. Top right **+** → **New repository** → name it `badminton` → **Public** → **Create repository**.
3. Click **uploading an existing file** → drag in **all files from this folder** (not the folder itself) → **Commit changes**.
4. **Settings** → **Pages** (left menu) → under *Branch* choose **main** and **/ (root)** → **Save**.
5. Wait 1–2 minutes and refresh. Your app link appears at the top:
   **https://YOUR-USERNAME.github.io/badminton/**
6. Open that link on your phone → tap **📲 Install app** (bottom right) and follow the steps.
7. Share the link in the groups. Players install it the same way.

## When the Google link changes
Only if you ever make a **New deployment** in Apps Script:
1. On github.com open the repository → click **index.html** → ✏️ (pencil).
2. Replace the link in the line starting with `var APP_URL =` (keep the quotes).
3. **Commit changes**. Everyone's installed app uses the new link automatically – nothing to reinstall.

Updating the code with **Manage deployments → ✏️ → New version** keeps the same Google link,
so you don't need to touch GitHub at all.

## Notes
- Scores, tables and payments always come live from Google – nothing is stored on GitHub.
- iPhone: installing works from **Safari** (Share □↑ → Add to Home Screen).
- Android: Chrome shows **Install app** directly.
- On iPhone the installed app keeps its own memory, so players choose their group once more the first time they open it.
