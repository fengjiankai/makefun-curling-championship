# Stone & Sweep — Championship Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/fengjiankai/makefun-curling-championship/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/fengjiankai/makefun-curling-championship/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete curling match in one static page, built for a make.fun bounty
(https://make.fun). Open `game/index.html` in a desktop browser — no build
step, no network, no libraries.

## The match

- 4 ends, 4 stones per rink per end, against the house skip (three
  difficulties: Club, Championship, World Class).
- The hammer — last stone of the end — passes to the rink that did not score.
- Only the closest rink scores: one point per stone nearer the button than
  the opponent's best stone. Blank ends keep the hammer where it is.

## How to play

- **Mouse** moves the skip's broom, your aim point in the house.
- **A / D** (or arrow keys) choose the curl: in-turn or out-turn. The dotted
  line previews how the stone will bend as it slows.
- **Hold** the mouse button or Space to charge the weight, **release** to
  deliver. Around 50 on the meter is draw weight to the button; 85+ is
  takeout weight.
- **Sweep** while your stone slides — hold the mouse, hold S, or scrub the
  mouse back and forth. Sweeping polishes the pebble: the stone runs farther
  and curls less. The brush trail shows where your sweepers have worked.
- Stones that stop short of the hog line are hogged and removed; stones past
  the back line are out of play.
- Draw, guard your counter, freeze to a stone, or take the opponent out —
  the house skip does all four back to you.
- **P** pause, **M** mute, **R** restart, **H** help. All sound is
  synthesized with WebAudio; there are no audio or image assets.

## Layout

- `game/index.html` — the whole game (canvas, physics, AI, sound).
- `screenshots/` — real renders of the game: cover, sweeping, title, end card.
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`
  (the make.fun kit library, unchanged).
- Run it locally with `MAKEFUN_OUTPUT_DIR=out node main.ts` (Node 22+).
