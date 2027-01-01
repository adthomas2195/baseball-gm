# Baseball GM — Version 5

A free, local-save baseball franchise-management prototype hosted on GitHub Pages. No paid APIs or external AI services are used.

## Version 5
- Choose an MLB club before Opening Day; the franchise locks to that club once the first game begins. A quit-and-start-new option replaces the current local franchise save.
- MLB team color themes; mobile-first interaction settings and standalone-app behavior.
- Player profiles with team-card portraits, birthplace-informed appearance palettes, real college names, six potential tiers, color-coded attributes, contract term/AAV/total value/signing and expiry years, grouped accolades, and career transaction history.
- Trade market with multi-player proposals, valuation based on age, potential, performance, contract and team need, four difficulty settings, counteroffer feedback, no hard untouchable restriction, and CPU-to-CPU trades.
- Regular-season completion, 12-team postseason, best-of series, World Series, re-signing window, free agency, generated prospect draft with scouting ranges, player development/aging/retirement, Hall of Fame eligibility, career records, historical regular-season standings and champions. Historical playoff brackets are not stored.
- IndexedDB-backed franchise persistence with localStorage fallback/compatibility for longer saves; supports a 100-season career target.

## Prototype limitations
- This is still an evolving simulation. Game/player stat generation and CPU roster logic are lightweight approximations, not a full official MLB schedule, complete play-by-play engine, or fully modeled minor-league ecosystem.
- Re-signing and free agency are simplified; promotion/demotion workflows and complete minor-league operations are not yet implemented.
- Portraits are locally generated SVG baseball-card illustrations, not external image assets or 3D renders.
- Saves are stored on this device/browser. Do not clear website data if you want to keep your franchise.

## Deploy
Upload `index.html`, `manifest.json`, `sw.js`, and `README.md` directly to the repository root and commit. Keep GitHub Pages pointed at `main` / root.
