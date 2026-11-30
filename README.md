# Pocket Bard

Reads PDFs and pasted text aloud using the device's own voices. Books stay on the device.

## Put it on GitHub Pages
1. Make a new public repo (e.g. `pocket-bard`) and upload every file in this folder to the top level.
2. Repo Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)` → Save.
3. After a minute it's live at `https://<your-username>.github.io/pocket-bard/`.

## Install on a phone
Open the link in Chrome → menu (⋮) → "Add to Home screen" / "Install app". Open it once while online; after that it works offline.

## Updating
Replace `index.html` and push. The app picks up the new page next time it opens online.
If you change any other file (icons, sw.js), also bump `C = 'pocket-bard-v1'` in `sw.js` to `v2`, `v3`, …
