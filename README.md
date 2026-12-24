# LIFE RPG — Browser / PWA edition

This is a browser-based version of LIFE RPG, adapted from the v3 mobile project.

## Run on Windows
1. Install Node.js LTS if it is not already installed.
2. Extract this folder.
3. Open the folder in VS Code.
4. Open Terminal and run:
   ```bash
   npm install
   npm run dev
   ```
5. Open the local address shown by Vite.

## Publish with GitHub Pages
This project is ready to build as a static website. For GitHub Pages:
1. Create a new GitHub repository and upload the project files.
2. In repository Settings → Pages, choose GitHub Actions (or use a Vite Pages workflow).
3. Build with `npm ci` / `npm install`, then `npm run build`, and publish the `dist` folder.
4. If the repository is not at the account root, set `base` in `vite.config.js` to `'/REPOSITORY-NAME/'` before building.

## Add to iPhone
1. Open the published HTTPS website in Safari.
2. Tap Share → Add to Home Screen.
3. Launch LIFE RPG from the new icon.

## Data and privacy
- Entries, goals, quests, completions, XP, coins and rewards are stored in IndexedDB in the browser on that device.
- GitHub stores the source code, not the personal activity data.
- Data does not automatically sync between devices or browsers.
- Export a JSON backup regularly. Importing a backup replaces the current local data after confirmation.
- Clearing Safari website data or removing the site data can erase local app data. Export backups first.
- The app uses a service worker to cache its shell for offline opening after the first successful load.
