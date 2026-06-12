# 🪐 Solar System Explorer

A cinematic, interactive 3D solar system in a **single self-contained HTML file**. No build step, no texture downloads, no dependencies to install — just open `index.html` in a browser.

**▶ Live demo:** https://raw.githack.com/tn89z87t2n-del/Solar_system/main/index.html

## Features

- **Real orbital mechanics** — the Sun, all 8 planets and Earth's Moon move on real Keplerian orbits (J2000 elements: semi-major axis, eccentricity, inclination, node, perihelion). On load the simulation syncs to **your current date and time**, so at ×1 speed the planets sit where they actually are in the sky right now (accurate to ~1°; the Moon's phase is approximate).
- **Adjustable time** — from ×1 (real time) up to ×10,000,000, with the simulated date shown live. Watch decades pass in seconds.
- **Realistic ↔ cinematic scale sliders** — both planet sizes and distances can be blended between true proportions and a compressed, beautiful view.
- **100 % procedural materials** — GLSL simplex-noise shaders generate everything: turbulent animated Sun, banded gas giants (Jupiter's Great Red Spot included), rocky terrains with Mars' polar caps, and an Earth with oceans, continents, drifting clouds, ocean sun-glint and **city lights on the night side**.
- **Saturn's rings** — procedurally banded, semi-transparent, with the Cassini division.
- **Asteroid belt** — 2,400 instanced rocks orbiting between Mars and Jupiter (500 on mobile).
- **Cinematic rendering** — Unreal bloom, film grain + vignette, an 11,000-star procedural skybox with a Milky Way band, sun glow, day/night terminators from a single real light source.
- **Smooth camera** — orbit/zoom with inertia; double-click any planet (or use the list / number keys) for an eased fly-to that then tracks the planet as it moves.
- **Info & labels** — hover tooltips, click-to-open info cards with real data and fun facts, distance-fading billboard labels, FPS counter.

## Controls

| Input | Action |
|---|---|
| Drag / scroll (touch: drag / pinch) | Orbit and zoom camera |
| Double-click a planet | Fly to it and follow |
| `1`–`9` | Fly to Sun, Mercury … Neptune |
| `0` | Fly to the Moon |
| `+` / `−` | Time speed up / down |
| `L` / `O` | Toggle labels / orbit lines |
| `H` | Hide or show the UI |
| `Esc` | Release camera (free flight) |

## Running locally

No server needed — just open the file:

```bash
git clone https://github.com/tn89z87t2n-del/Solar_system.git
open Solar_system/index.html        # macOS — or just double-click it
```

The only external requirement is internet access on first load, since Three.js (v0.160) is pulled from the jsDelivr CDN as an ES module.

## Tech notes

- **Three.js 0.160** via ES-module import map — no bundler.
- Kepler's equation solved per-frame with Newton's method; distance compression keeps orbital *directions* real while making the system fit on screen.
- Custom `ShaderMaterial`s with a shared simplex-noise/fbm GLSL chunk; surface type chosen via `#define`.
- `InstancedMesh` asteroid belt, merged static star geometry, device-pixel-ratio capped at 2 — targets 60 fps on mid-range GPUs.
- Code structure inside `index.html`: data tables → shaders → scene setup → bodies & orbits → camera → UI → animation loop. Comments in Slovak, identifiers in English.
