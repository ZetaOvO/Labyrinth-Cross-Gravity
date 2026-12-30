# Labyrinth-Cross Gravity

A source patch for Adam Chernick’s [Codevember 2026 Day 13 — Labyrinth](https://github.com/acher249/codevember-2026/tree/3607d4d82bc9835a6d5fd9616033255b2b324c56/13-labyrinth). The patch adds Twin Rings, Twin Helix, world transitions, gravity reversal, Jet jumps, and automatic Natural/Tron switching. It also updates mouse look, the HUD, and the opening title.

## Apply the patch

From a clean checkout of upstream commit `3607d4d82bc9835a6d5fd9616033255b2b324c56`, apply the downloaded patch:

```sh
git apply --check /path/to/cross-gravity.patch
git apply /path/to/cross-gravity.patch
npm ci
node --test scripts/test-twin.mjs
npm run dev
```

Open `/13-labyrinth/`. Choose Twin Rings or Twin Helix in Controls. Double-tap Space to cross between the mazes. Hold Shift for a Jet jump, or hold Shift and double-tap Space for a Jet crossing. Press F to toggle the HUD.

## Jet crossing · Auto Style

First-person gameplay in Twin Rings. Hold Shift and double-tap Space to jet from the outer ring to the inner ring. Auto Style switches from Natural to Tron at the gravity midpoint as the camera rolls over, then the player lands on the opposite maze.

![First-person Jet crossing with the Natural-to-Tron switch](demo/jet-crossing.gif)

| Approaching the midpoint | After gravity reverses |
| --- | --- |
| ![Natural during the Jet crossing](demo/jet-natural.jpg) | ![Tron during the Jet crossing](demo/jet-tron.jpg) |

### Twin Helix

![Twin Helix in Tron style](demo/helix.png)

## License and credits

The base source is copyright © 2026 Adam Chernick and is provided under the [MIT License](LICENSE). Keep the original license and copyright notice when distributing the patch or resulting source. The upstream [credits](https://github.com/acher249/codevember-2026/blob/3607d4d82bc9835a6d5fd9616033255b2b324c56/CREDITS.md) identify separately credited assets and techniques. This repository distributes the source delta, gameplay screenshots, and a silent GIF. The patch carries no original model files, embedded Meshy leaf geometry, audio, or compiled site. Any separate distribution of upstream assets requires its own license review.
