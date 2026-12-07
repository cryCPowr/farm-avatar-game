# Farm Avatar Game

A 3D Roblox-style farm avatar game by **CEY Studio** — walk, run and jump freely on an infinite green field.

## Play

Open `index.html` in any modern browser (or enable GitHub Pages on this repo). No build step, no internet needed — Three.js is bundled inside the file.

## Controls

**Desktop**
- **WASD / Arrow keys** — move (camera-relative)
- **Shift** — run
- **Space** — jump
- Drag mouse — orbit the third-person camera

**Mobile**
- Virtual joystick (left) — move
- **LARI** / **LOMPAT** buttons (right) — run / jump
- Drag on screen — orbit the camera

## Features

- Blocky R6-style 3D avatars (two characters: farm boy in blue denim overalls, farm girl in blue gingham top + pink skirt) — switchable in game
- Infinite procedural green field (no boundaries, seeded chunks, fog for depth)
- Smooth movement: acceleration/deceleration damping, smooth heading turns, blended walk/run/idle/jump animation (4-pose walk cycle, arms swing opposite legs)
- Third-person orbit camera with damping
- Self-contained: Three.js r128 (MIT) vendored locally, zero external requests — ready for CrazyGames

## Status

Movement demo (v5): plain green infinite map, walk/run/jump only. Genre to be decided.
