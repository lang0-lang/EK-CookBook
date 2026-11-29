# Recipe Box

An offline recipe manager for iPhone and iPad. Single-file PWA, no dependencies, no server. Everything is stored in your browser's `localStorage`.

## Files

- `index.html` — the whole app (HTML, CSS, JS)
- `sw.js` — service worker for offline use
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Publish with GitHub Pages

1. Create a new repository on GitHub (public, or private if your plan supports Pages).
2. Upload `index.html`, `sw.js`, `.nojekyll` and `README.md` to the repository root.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute, your app is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Install on iPhone / iPad

1. Open the address above in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Open the app once while online so it caches itself. After that it works offline.

## Updating

Replace `index.html` on GitHub, then fully close and reopen the Home Screen app. If the old version persists, increase the cache name in `sw.js` (for example `recipebox-v2`) and commit that too.

## Backups

Data lives only on your device. Use **Settings → Export backup** regularly and save the `.json` file to iCloud Drive. Removing the app from the Home Screen or clearing Safari data erases your recipes.
