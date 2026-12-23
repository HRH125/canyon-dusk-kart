[![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/HRH125/canyon-dusk-kart/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/HRH125/canyon-dusk-kart/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

# Canyon Dusk Kart

An original top-down kart racer set at sunset in a desert canyon, built for the
[make.fun kart racer bounty](https://make.fun/bounty/best-kart-racer-game-20261222-1600).

Eight racers, three laps, one dirt track winding between mesas and cacti.
Grab the rainbow item boxes for a rocket boost, a shield, a banana peel or
star power, drift through the bends, and beat seven AI rivals to the
chequered line under the start gantry.

## Play

Open `game/index.html` in a desktop browser — it is a single self-contained
file, works offline, and makes no network requests. Everything (canyon,
karts, dust, engine sound) is drawn and synthesized in code.

- **WASD / Arrow keys** — drive
- **Shift** — drift
- **Space** — use item
- **Enter** — start / race again
- **R** — restart race

## Features

- Hand-shaped canyon circuit with red-and-cream edge stones, wheel-worn
  racing lines, mesas, cacti and long dusk shadows
- 8 distinct racers with name tags, rubber-banded AI that dodges peels,
  drifts corners and uses items
- Item system: boost, shield, banana peel, star (position-weighted odds)
- HUD: live position, lap counter, race clock, standings, item slot,
  speedometer and minimap
- Dust and boost particles, camera look-ahead and shake, synthesized
  engine audio
- Countdown start lights, final-lap banner, full results table

## Submission

`main.ts` (Node 22) copies `game/` and `screenshots/` to the output directory
and writes `dossier.json` using the vendored make.fun library:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
