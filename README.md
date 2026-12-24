[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/ruozhouliu2026-ship-it/emberfall-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/ruozhouliu2026-ship-it/emberfall-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

# Emberfall Vale

An open-world errand across one small, complete vale — built for the
make.fun "Make the best open world game" bounty.

Cross a 3400×2400 world on foot or on horseback. Follow the dotted ember
route between Emberwick Village, Tiller Windmill, Castle Brannock, the Star
Observatory, Lantern Harbor, Gullspire Lighthouse, Crossroads Market and
the Star Gate. Talk to the vale's people, gather the 5 ember shards, light
the 3 beacons, fend off river slimes with your sword, and open the gate.

## Play

Open `game/index.html` in a desktop browser, or run `node serve.ts` and
visit http://localhost:8080. No network, no assets: every pixel is drawn
by the game's own code.

- WASD / arrow keys — move
- Shift — run / gallop
- E — talk, mount or dismount the horse, light a beacon, open the gate
- Space or click — sword swing
- M — full map of the vale (a minimap is always on screen)

## Layout

- `game/index.html` — the whole game (canvas, keyboard and mouse)
- `screenshots/` — real renders of the game (title, mounted at the
  windmill, Lantern Harbor, the full map)
- `main.ts` — hand-in courier: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`
- `vendor/makefun-game.ts` — copied from the competition kit unchanged

## License

MIT — see `LICENSE`.
