# Baseball GM — Version 6

A free, mobile-first baseball franchise simulator for iPhone Home Screen and browser use. It uses local browser storage and requires no paid APIs or external AI services.

## Version 6 highlights
- New franchise landing screen with Continue Career, five independent save slots, and load/delete controls. Existing Version 5 local franchise data is migrated into the first save slot when available.
- Detailed team-colored player headshots, player personality archetypes and compatibility notes, player development history, contracts and negotiation, accolades, career transactions, and WAR estimates.
- Trade market with full player lists, individual trade-value gauges, multi-player offers, and locked career trade difficulty.
- Manager pool with distinct tactical styles, hiring/firing, manager contract information, and a custom batting-lineup editor.
- Persistent inbox notifications for game results, weekly awards, injuries, trades, contract decisions, draft selections, and postseason events.
- Year-organized weekly award archive, separate team and league history, World Series champion/opponent/series-score records, and a separate postseason page with game-by-game, round, and full-postseason simulation controls.
- Division-organized standings with the user's division first, team status, upcoming opponent and record, single-game and multi-game simulation summaries, and inning-by-inning game commentary.
- Expanded draft board with player scouting details and a reduced frequency of elite-potential prospects.
- Improved modal scrolling and app-contained scroll behavior.

## Simulation notes
- WAR is an in-game estimate, not an official MLB calculation. The game engine, player statistics, trade valuation, injuries, and CPU decisions remain simplified simulation models.
- Player portraits are locally generated vector headshots; no image service or paid API is used.
- The postseason bracket simulates series game-by-game, but its matchups and league schedule remain generated approximations rather than an official MLB schedule.
- Save data is stored locally in the browser on this device. Keep the same browser/Home Screen app and do not clear website data if you want to preserve your careers. The five slots are local to this device and do not sync between devices.

## Deploy
Upload `index.html`, `manifest.json`, `sw.js`, and `README.md` directly to the GitHub repository root and commit to `main`. Keep GitHub Pages set to the `main` branch and root directory.
