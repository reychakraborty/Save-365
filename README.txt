# Save365 PWA
A free, installable 365-day savings tracker.

## Deploy free with GitHub Pages
1. Sign in to https://github.com/ and create a new **public** repository named `save365`.
2. Choose **Add file → Upload files**.
3. Upload `index.html`, `manifest.json`, `sw.js`, and the `icons` folder (with both PNG files).
4. Commit the files to the `main` branch.
5. Open repository **Settings → Pages**.
6. Under Build and deployment, choose **Deploy from a branch**; branch `main`, folder `/ (root)`, then Save.
7. Wait for GitHub Pages to publish. Your site URL will look like `https://YOUR-USERNAME.github.io/save365/`.

## Install on Android
1. Open the published URL in Google Chrome on your Android phone.
2. Wait for the page to finish loading; open Chrome menu (⋮).
3. Tap **Install app** or **Add to Home screen**, then confirm.
4. Open Save365 from the new home-screen icon.

## Important
- Savings records are stored in this browser/device using local storage. They are not synced to another phone.
- Do not clear Chrome site data unless you have backed up your records.
- Offline use works after the first successful online visit and service-worker installation.
- Daily scheduled notifications are not included in this starter version.
