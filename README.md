# Dungeon Generator

Procedural D&D 5e dungeon and adventure generator, in the browser:
<https://agamemnon140.github.io/dungeon-generator/>

From a few inputs (environment, party level and size, dungeon size, difficulty, seed, tone,
objective, topology) it generates:

- a **map**, drawn as a node-link diagram in SVG;
- a **room and encounter list**, with encounters built on the DMG XP budget, plus traps,
  treasure and puzzles;
- a **connecting story**: premise, antagonist (the boss monster), clue chain and resolution.

Everything is deterministic from the seed, so the same inputs give the same dungeon. A single
room can be re-rolled, dungeons can be saved and loaded in the browser, and there is a printable
adventure sheet. The page installs as an app (Share → Add to Home Screen on iOS).

## Development

React + TypeScript + Vite. Node 22 was used for the last checks.

```sh
npm ci
npm run dev        # dev server at http://localhost:5173
npm run test       # Vitest, pure generation logic
npm run build      # tsc -b && vite build → dist/
npm run vendor:srd # re-vendor the monster and item JSON (needs network)
```

`CLAUDE.md` has the architecture (model ↔ renderer, generation ↔ narrative, the seeded-RNG
boundary) and the notes on working from the Google Drive folder. `docs/ROADMAP.md` has the
backlog.

## Deployment

GitHub Pages serves the `gh-pages` branch. `.github/workflows/deploy.yml` builds on every push
to `main` and publishes `dist/` there; it can also be run by hand from the Actions tab.

Vite's `base` is `/dungeon-generator/` in build mode. Keep it in sync with the repository name.

## Data and licenses

Monster, item and rules data come from the SRD 5.1 and from Open5e, under open licenses.
See `ATTRIBUTION.md`.
