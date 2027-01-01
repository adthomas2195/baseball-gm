# Baseball GM — starter prototype

This is an early playable web-app prototype for the Baseball GM project.

## Publish free with GitHub Pages
1. Create/sign in to a GitHub account.
2. Create a **public** repository, for example `baseball-gm`.
3. Upload `index.html`, `manifest.json`, and `sw.js` to the repository root.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Open the provided `https://...github.io/...` address in Safari on your iPhone.
7. In Safari tap **Share → Add to Home Screen**. If offered, enable **Open as Web App**, then tap Add.

## Prototype notes
- The game currently includes a 30-team selection, generated fictional roster, basic team dashboard, simple game simulation, division standings, sample transactions, strategy selection, and local save data.
- Progress is stored in the browser's local storage on the device. Clearing Safari website data can erase the save.
- This is a first playable foundation, not yet a complete baseball simulator. Trade negotiations, full MLB schedules, player stats, scouting, draft, contracts, offseason and playoffs are planned for later iterations.
- Team/player data and simulation values are prototype data. No live MLB data connection is included.
