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
- World Map opening screen: real Earth map built from Natural Earth coastline data (all countries real, no country names, all land one green), scroll/pinch to zoom up to 40× — click green land to choose where you spawn (a "Kamu di sini" marker shows your spot); the sea can't be selected, and tapping sea names its depth zone
- Real sea inside the game: the 3D terrain is built from the same land/sea mask as the map, so a coastal spawn puts a real blue sea beside you, with sandy beaches on the shoreline; you can wade in, swim out, and walk back to land
- Real bathymetry: 4 depth zones (shallow <20 m → swimmable 20–200 m → deep 200–2,500 m → very deep >2,500 m, max ±5,800 m), shown as a blue gradient on the map with a legend and real scale (1 map cell ≈ 22 km); the seabed is tiered per zone and the water darkens with depth
- Realistic Roblox-style freestyle swimming: alternating full arm strokes, fast flutter kick, body roll, head lifted above water; body truly submerged (only the head shows when treading water); splash droplets and ripple rings follow each stroke
- Breath system: a "Nafas" bar drains while swimming (faster in deep water, fastest when stopped and sinking in deep zones) and refills on land, in shallow water, or floating in the swimmable zone; at 0 breath the avatar drowns and respawns at the map point you clicked
- Infinite procedural green field (no boundaries, seeded chunks, fog for depth)
- Smooth movement: acceleration/deceleration damping, smooth heading turns, blended walk/run/idle/jump animation (4-pose walk cycle, arms swing opposite legs)
- Third-person orbit camera with damping
- Self-contained: Three.js r128 (MIT) vendored locally, zero external requests — ready for CrazyGames

## Status

World map + real sea update (8 Dec 2026): v5 movement demo + Natural Earth World Map (40× zoom, click-to-choose spawn) + real in-game sea with bathymetry depth zones, freestyle swimming, and the breath/drowning/respawn system. Genre to be decided.
