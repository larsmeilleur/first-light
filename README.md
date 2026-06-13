# First Light Tracker — put it on your iPhone

This folder is a complete, installable web app. Host it on GitHub Pages once,
then add it to your iPhone home screen and it behaves like a native app —
full-screen, offline, with your logs saved on the device.

## 1. Host it (one time, ~2 minutes)

1. Go to **github.com** → **New repository**. Name it anything (e.g. `first-light`).
   Make it **Public**. Create.
2. On the new repo page, click **Add file → Upload files**.
3. Drag in **all the files from this folder**:
   `index.html`, `manifest.webmanifest`, `sw.js`,
   `icon-180.png`, `icon-192.png`, `icon-512.png`.
   (You don't need `README.md` or `icon-source-1024.png`, but they do no harm.)
4. **Commit changes.**
5. Go to **Settings → Pages**. Under *Build and deployment → Source*,
   pick **Deploy from a branch**, branch **main**, folder **/ (root)**. **Save.**
6. Wait ~1 minute, refresh. Pages shows your live URL:
   `https://YOURNAME.github.io/first-light/`

## 2. Install it on the iPhone

1. Open that URL in **Safari** (not Chrome — only Safari can install to the home screen).
2. Tap **Share** → **Add to Home Screen** → **Add.**
3. Open it from the new icon. It runs full-screen, works without signal,
   and saves every session.

## 3. Don't lose your data

- Your logs live on whichever device you opened the app on.
- In the app: **Setup → Export** saves a backup file. Do this every week or two.
- New phone? Install the app there, then **Setup → Import** the backup.

## Updating later

If I send you a new `index.html`, upload it to replace the old one, **and**
open `sw.js` and bump the version line (`firstlight-v1` → `firstlight-v2`) so
your phone pulls the new build instead of the cached one.
