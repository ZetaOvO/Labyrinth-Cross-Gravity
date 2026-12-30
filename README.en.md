# Labyrinth-Cross Gravity

[简体中文](README.md) · English

In Twin Helix, the maze overhead is your next route. Hold **Shift** and double-tap **Space** to jet from one maze to the other. The view rolls as you cross the gravity midpoint. With **Auto Style** enabled, the scene also switches between Natural and Tron.

![First-person Jet crossing in Twin Helix](demo/jet-crossing.gif)

| Before the crossing · Natural | After gravity reverses · Tron |
| --- | --- |
| ![First-person view of the intertwined mazes](demo/jet-natural.jpg) | ![The two mazes in Tron during a Jet crossing](demo/jet-tron.jpg) |

## Controls

- In **Controls → World**, choose **Twin Helix** or **Twin Rings**. The original single-track **Twist** is also available.
- In **Walk**, click the scene to capture the mouse and press **Esc** to release it. Move with **WASD** or the arrow keys.
- Tap **Space** to hop or double-tap it to cross. Hold **Shift** for a Jet hop or crossing.
- **Auto Style** changes the look every five seconds. Crossing the gravity midpoint changes it immediately and resets the timer. Press **F** to hide or restore the HUD.

## Run locally

This repository contains a source patch for Adam Chernick’s [Codevember 2026 Day 13](https://github.com/acher249/codevember-2026/tree/3607d4d82bc9835a6d5fd9616033255b2b324c56/13-labyrinth). Use Node.js 24 and a clean upstream checkout. Download the [patch](cross-gravity.patch) and substitute its local path below.

```sh
git checkout 3607d4d82bc9835a6d5fd9616033255b2b324c56
git apply --check /path/to/cross-gravity.patch
git apply /path/to/cross-gravity.patch
npm ci
node --test scripts/test-twin.mjs
npm run dev
```

Open `http://localhost:3000/13-labyrinth/`.

## License and credits

The original source is copyright © 2026 Adam Chernick and is available under the [MIT License](LICENSE). Retain the original copyright and license notice when distributing the patch or the resulting source. The [upstream credits](https://github.com/acher249/codevember-2026/blob/3607d4d82bc9835a6d5fd9616033255b2b324c56/CREDITS.md) document separately credited assets and techniques. This repository contains the source patch, gameplay stills, and a silent GIF. Check the applicable terms before distributing any upstream asset separately.
