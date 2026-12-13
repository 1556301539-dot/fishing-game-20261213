# Dusk Harbor

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/1556301539-dot/fishing-game-20261213/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/1556301539-dot/fishing-game-20261213/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

An original deep-sea dusk fishing game for the make.fun
`best-fishing-game-20261213-1200` bounty. See the bounty:
https://make.fun/bounty/best-fishing-game-20261213-1200

A complete deep-sea fishing game set on a harbor pier at last light.
It plays offline in a desktop browser from static files — open
`game/index.html`, no network, no build step.

## How to play

- **Cast** — hold `Space` (or press and hold the mouse / the CAST button)
  to charge the power bar; release to throw. Landing in the gold zone
  casts far into deep water, where the rare fish sleep. Short casts stay
  by the pier piles with the sardines.
- **Hook** — a fish shadow circles your bobber, nibbles twice, then bites.
  Tap `Space` the instant the **!** appears. A fast tap is a *perfect hook*:
  it builds a combo that multiplies the sale price and tires the fish.
- **Reel** — the tension duel. Hold `Space` to reel the fish in; when it
  dashes, the line tension screams toward red — ease off or the line snaps.
  Land it, or tire it out close to the pier.
- **Sell & upgrade** — every catch is sold at the dock automatically.
  Spend coins in the tackle shop on a carbon rod, steel line, glow bait
  and a harbor lantern (three levels each).
- **Collect** — 12 species from Lantern Sardine to the legendary Old
  Lantern Leviathan, tracked in the fish guide; tonight's catches fill
  the catch log. Keys `1` / `2` / `3` switch log / guide / shop.

## What's inside

- `game/index.html` — the whole game: canvas harbor at dusk (sunset,
  cranes, lighthouse beam, lantern-lit pier), layered water with a sun
  glitter path, procedural fish, WebAudio synth sounds. Zero requests.
- `main.ts` — the hand-in program (Node 22, standard library only):
  copies `game/` and `screenshots/` to `/output` and writes the dossier
  with the vendored make.fun library.
- `vendor/makefun-game.ts` — copied from the competition kit unchanged.
- `screenshots/` — real renders of the game (1280×480): charging a cast,
  an Ember Marlin on the line, a new-species catch card, and the tackle
  shop while something huge circles the bobber.
- `serve.ts` — a tiny static server for local play-testing:
  `node serve.ts` then open the printed address.

Original art, names and sounds throughout; MIT licensed.
