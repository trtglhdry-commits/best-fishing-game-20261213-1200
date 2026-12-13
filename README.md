# Moonlit Reel — The Last Cast at Dusk

[![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/trtglhdry-commits/best-fishing-game-20261213-1200/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/trtglhdry-commits/best-fishing-game-20261213-1200/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

An original offline fishing game for the make.fun bounty
[Make the best fishing game](https://make.fun/bounty/best-fishing-game-20261213-1200).

Three days on one quiet lake. Earn 600 coins, fill the logbook, and land the
Moon Koi nobody believes in.

## How to play

- **Hold + release** SPACE or mouse to charge and cast — farther means deeper
  water and rarer fish (shallows → reeds → the deep).
- **Hook on the dip**: press the instant the bobber plunges and the "!" shows.
  Too early spooks it; too late loses the bait.
- **Play the tension**: hold to reel, ease off when the fish surges, or the
  line snaps. Let it run too far and it slips the hook.
- **B** opens the tackle shop (rod, reel, bait, charm upgrades), **L** the
  logbook of 10 species from Pebble Minnow to Moon Koi, **M** mutes.
- The sun crosses the sky each day; dusk fish bite better, and the Moon Koi
  only shows itself as the light fails.

## Run it

Static files, no build step, no network: open `game/index.html` in desktop
Chrome, or serve it with `node serve.ts` and visit http://localhost:8080.

Hand-in program: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` copies
`game/` and `screenshots/` to the output and writes `dossier.json`.

All art is drawn in canvas code and all sound is synthesized with WebAudio —
no external assets. MIT licensed (see LICENSE).
