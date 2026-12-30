# Aurora House — Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/tsiry-niaina/aurora-house-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/tsiry-niaina/aurora-house-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete, original curling game that plays **offline in a desktop browser**
from its own static files. No network requests, no external assets, no build
step. Built for the make.fun bounty “Make the best curling game”.

## Play

Open `game/index.html` in desktop Chrome (double-click works).

- **Mouse** — aim (the dotted line predicts where the stone rests)
- **↑ / ↓** — power · **← / →** — curl (spin)
- **SPACE / click** — throw
- **Hold mouse / SPACE** while the stone slides — **sweep**: the brush trail
  melts the ice, so the stone travels farther and curls less
- **M** — mute

Modes: **vs AI** (you are AURORA, gold) or **local 2 players**. A built-in
60-second tutorial explains everything.

## The game

Top-down sheet with the house, stones from both teams, a visible brush trail,
and the end, hammer and score always on screen. Six ends, six stones per team
per end, hammer throws last and passes to the team that did not score (a blank
end keeps it). Only the team closest to the button scores, one point per stone
closer than the rival's best — real curling scoring.

Physics: launch speed from power, ice friction, curl that grows as the stone
slows, elastic stone-on-stone collisions (takeouts work), hog-line removal,
out-of-play side lines. The AI reads the house: it draws, guards, freezes and
calls takeouts, with human-like error, and its sweepers work its stones.

Art and sound are generated in code: aurora ribbons over a night arena,
pebbled ice, shaded stones with rotating handles, brooms, ice spray, screen
shake on hits, and WebAudio stone clicks, sweeping noise and score chimes.

## Files

- `game/index.html` — the whole game (HTML/CSS/JS, canvas)
- `main.ts` — Node 22+ entrypoint: validates the bundle (offline, required
  elements present) and writes `out/`
- `screenshots/` — real renders of the game running
- `dossier.md` — design notes

## Run the checks

```sh
node main.ts
```

Requires Node.js 22.18 or later (TypeScript runs as-is) and a desktop browser
such as Chrome to play.

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
