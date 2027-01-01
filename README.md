# Baseball GM — Version 4: Player Profiles & Awards

This release builds on Version 3's hybrid simulation and Statistics Hub.

## New in Version 4
- Click a player in the roster or Statistics Hub to open a full player dossier.
- Persistent, procedurally generated video-game-style player portrait with a stable appearance across visits and saved games. No image API or subscription is used.
- Player bio: age, height, weight, birthplace, position, bats/throws, team, overall and potential.
- Position-specific ratings: hitters have contact, power, discipline, speed, fielding and arm; pitchers have velocity, control, movement and stamina.
- Automatically generated scouting assessment based on ratings.
- Season and career statistical summaries, accolades, contract details, development history and career timeline.
- Weekly AL/NL hitter and pitcher honors, best single-game performance, hottest/coldest team, and a permanent weekly report archive. Awards are attached to player career profiles.
- Weekly awards are based on recorded simulated-game performance; single-game honors use generated individual game-performance records.

## Existing features retained
- 30-team hybrid league, inning-by-inning Game Center, quick simulation and Statistics Hub.
- Local franchise save data in browser storage.

## Publish
Upload these four files to the root of the existing GitHub repository, replacing the prior versions, and commit the changes:
- `index.html`
- `manifest.json`
- `sw.js`
- `README.md`

Keep the same repository and GitHub Pages URL. After GitHub Pages finishes publishing, refresh the site. If the old version remains cached, close the Home Screen app and reopen it, or refresh the site in Safari.

## Prototype limitations
This remains an early playable prototype, not a full MLB simulation. Individual statistics and game performances are generated from player ratings and simulated game results; the game does not yet model every plate appearance, official scoring rules, complete pitching workloads, real schedules, or a full contract/development system. Some profile biography and scouting details are generated deterministically for consistency. Franchise data is stored locally in the browser on the device.
