# Balance & Stack

A mobile-friendly balance/stacking game. Ready to host on GitHub Pages.

## Files
- `index.html` — the game
- `manifest.json` — makes it installable as a PWA
- `service-worker.js` — lets it work offline
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` — app icons
- `privacy.html` — privacy policy page (you'll need this URL later for the Play Store listing)

## How to host on GitHub Pages (no command line needed)

1. Go to github.com, sign in (or create a free account).
2. Click the **+** in the top right → **New repository**.
   - Name it whatever you like, e.g. `balance-stack`.
   - Set it to **Public**.
   - Click **Create repository**.
3. On the new repo page, click **uploading an existing file** (or drag files onto the page).
4. Drag in all the files from this folder (`index.html`, `manifest.json`, `service-worker.js`, the three icon PNGs, `privacy.html`) and commit them.
5. Go to **Settings → Pages** (left sidebar).
6. Under "Build and deployment", set **Source** to **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
7. Wait a minute, then your site is live at:
   `https://YOUR-USERNAME.github.io/REPO-NAME/`

That URL is what you'll plug into PWABuilder.com for the Play Store packaging step, and `https://YOUR-USERNAME.github.io/REPO-NAME/privacy.html` is your privacy policy URL for the Play Console listing.
