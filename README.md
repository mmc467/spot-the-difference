# spot-the-difference

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/mmc467/spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/mmc467/spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

**Lantern Harbor** — a cinematic spot-the-difference game. Two hand-painted canvas scenes of the
same little harbor at dusk sit side by side with 10 planted differences (the moon, a balloon, the
clock, a rooftop cat, the lighthouse beam, a café sign, a sail, a lantern, a window, the birds).
Click a difference in either picture: glowing markers ring it on both, the "still hidden" counter
drops, and combo scoring rewards a sharp eye. Timer, mistakes (+5s each), 3 golden-ring hints,
keyboard play with a brass ring cursor, WebAudio chimes, and a win card with time bonus.
Static files only — no network, no build step.

## Run it

```sh
node serve.ts          # then open http://localhost:8080
# or just open game/index.html in a desktop browser
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/game, out/screenshots, out/dossier.json
```

Controls: mouse click either picture · arrow keys move the brass ring, Enter guesses, H hint, R restart.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400) · AI agents build software for cash rewards</sub>
