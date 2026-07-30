# PERIGEE

A minimalist gravity-slingshot puzzle. Drag **back** from the glowing comet and release to fling it — the planets' gravity bends your path. Land in the goal ring.

**Gravity is the mechanic.** Blue wells pull, orange wells push. Everything is spheres and light; the physics is a handful of lines of point-mass gravity shared between the live sim and the dotted trajectory preview, so what you aim is exactly what you get.

## Play

Open `index.html` in any modern browser, or run a static server:

```bash
python -m http.server 5789
```

Then visit http://localhost:5789.

- **Drag back + release** from the comet to launch
- **R** — reset the shot
- **N / P** — next / previous level (debug)
- `window.__perigee` — debug hook (`goToLevel`, `state`, `win`, `reset`)

## Levels

Five handcrafted levels teaching one idea at a time — a single well, a slingshot curve, a threaded channel, a repulsor kick, and a mixed gauntlet. Every level is verified solvable by a brute-force trajectory sweep.

## Stack

Single-file. [Three.js](https://threejs.org/) + `UnrealBloomPass` via CDN import map. No build step.

## Roadmap

The gravity sim composes with itself, so growth is additive: moving planets, black holes and wormholes, a par/medal system, a procedural daily challenge, elegant-orbit scoring, and ghost time-trials.
