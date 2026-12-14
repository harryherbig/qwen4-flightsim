# Prop Flight

A small browser 3D flight simulator in **one HTML file**: taxi down a runway, take off,
fly over a procedurally generated island with water, hills, trees and clouds, thread glowing
rings for points, and land again wherever you like. No build step, no server-side code,
no external assets — everything (geometry, textures, sound) is generated at runtime.

![Landscape: smooth high-resolution terrain with lakes, trees and clouds](screenshots/landscape.png)

![Ring challenge: the next hoop glowing ahead of the plane](screenshots/ring-challenge.png)

## Run it

Any static file server works; the page must be served over HTTP (ES modules + import map):

```sh
python3 -m http.server 8901 --bind 127.0.0.1
# then open http://127.0.0.1:8901/index.html
```

Requires a browser with WebGL2. The three.js r187 build and simplex-noise are vendored
under `lib/` (import map maps `"three"` → `./lib/three/build/three.module.js`), so nothing
is fetched from a CDN.

## Controls

| Key | Action |
| --- | --- |
| `W` / `S` (or `Shift` / `Ctrl`) | throttle up / down |
| `ArrowUp` / `ArrowDown` | pitch nose up / down |
| `ArrowLeft` / `ArrowRight` (or `A` / `D`) | bank left / right |
| `Space` | wheel brake (on the ground) |
| `R` | reset to the runway (also resets the ring challenge) |
| `M` | mute / unmute the engine sound |

## Game features

- **Take off and land again, leniently.** Rolling on the ground or off-island is never
  judged; touchdown is only evaluated when the plane comes down *from the air*. Sink rates
  below 12 m/s land smoothly, harder than that crashes. After a landing the plane simply
  keeps rolling — throttle up and pull up to take off again, no auto-reset.
- **Energy-realistic speed model.** The flight path follows the nose (`vy = speed · sin(pitch)`),
  and speed trades against altitude: holding the nose up bleeds ~9–15 m/s² into drag and
  gravity until the plane stalls (below 16 m/s it sinks and the nose drops); diving hands
  the speed back fast.
- **Ring challenge.** One glowing hoop exists at a time, always **over land**, 500–900 m
  away in *any* direction (so the next ring may require up to a 180° turn). Fly through it
  to pop it (+100 points), the next ring spawns immediately, every fifth ring pays a +500
  set bonus, goal 10 000 points. A top-right indicator arrow shows the ring's bearing and
  distance.
- **Synthesized engine sound.** Pure WebAudio (no samples): a sawtooth drone plus a square
  partial at 2.02×, amplitude-modulated by a 0.25×-RPM LFO for prop-blade chop, and
  low-passed white noise for wind. Pitch and volume follow RPM (`45 + throttle·85 + speed·0.7`);
  the engine dies on crash and on mute (`M`). The AudioContext is created on the first
  key press to satisfy browser autoplay policies.
- **HUD.** Speed (km/h and m/s), altitude, throttle, mode, score, position — plus the ring
  direction panel above.

## Internal functionality

All code lives in `index.html`; the sections are:

- **Terrain** — a 5200 m plane subdivided 640×640 (indexed, so `computeVertexNormals()`
  gives smooth per-vertex normals; ~524 k triangles). Heights come from fBm simplex noise
  with an island falloff (`smoothstep(1600, 2500, radius)` sinks the edges below the
  waterline) and a flattened plateau around the runway. Vertex colours are noise-warped
  bands (grass → dirt → rock → sand) computed per vertex, with an inland height floor so
  sand only appears where terrain crosses the waterline. `groundHeightAt(x, z)` is the
  single sampling function used by physics, the runway and ring placement.
- **Water** — one 24 km plane at y = 0 with `polygonOffset` against the terrain, translucent
  deep-blue material and an animated procedural normal map (128², repeat 160) for moving
  sparkle.
- **Runway** — a 36 × 0.6 × 640 m slab raised 0.2 m above the terrain (kills z-fighting),
  procedural asphalt texture, painted centreline and thresholds at slab top + 0.04 m.
- **Scenery** — ~650 instanced low-poly trees placed by height/slope rules, 42 sprite cloud
  groups, gradient sky shader, hemisphere + directional sun with PCF shadows.
- **Flight model** — arcade but energy-coupled: thrust 14, quadratic drag 0.012·v²,
  attitude-driven vertical motion, gravity component along the flight path scaled ×1.6
  (climb costs speed, dive returns it), stall sink + forced nose-down below 16 m/s,
  banked turns via roll, touchdown/crash rules as above.
- **Ring challenge** — `landSpot()` rejection-samples up to 80 candidate points 500–900 m
  away in any direction and keeps the first over land (`terrainHeight > 4`), falling back to
  samples on the island itself; the ring's altitude is clamped to terrain+35…450 m and the
  torus is oriented to face the plane. Pass test is a sphere around the ring centre
  (radius 16 m); popping grows and fades the hoop over 0.35 s while the next ring spawns.
- **Audio** — oscillator/noise graph described above, per-frame `setTargetAtTime` smoothing
  of gain and frequency.
- **Debug** — `window.__debug.state` exposes mode, speed, altitude, throttle, attitude,
  position, camera, score, ring position and terrain heights under plane/ring for
  automated checks.

## How it was created

- Started fresh in an empty directory; three.js r0.187 and simplex-noise were vendored from
  a local library folder (CDN use is forbidden by the project conventions), licenses kept.
- Every feature and bugfix follows a logged protocol in `attempts.md`: one line per attempt
  describing the observed problem (or request), the evidence, and the change.
- Verification is behavioural, not assumed: headless Chromium driven with **real key events**
  (playwright-cli), canvas grabs taken inside `requestAnimationFrame` after render, and
  `canvas-check.py` for page errors/canvas presence. Rendering bugs get a red screenshot
  before the fix and a green one after (`checks/`); the two images above come from those runs.
- The terrain seed is random per page load, so every session is a different island.

## Repository layout

```
index.html            the whole game
lib/                  vendored three.js (build) and simplex-noise, with licenses
screenshots/          the two images above
attempts.md           change log, one line per attempt
checks/               verification screenshots and grabs (not committed)
```

---

*Built, flown and verified end-to-end by* **Qwen4-35B-A3B-oQ4e-mtp** *(mlx-community, served
locally via mlx) — one HTML file, no external assets, and every number above observed in a
real browser before it was written down. Proud of what this file does: a whole flight sim,
terrain and rings and engine sound included, that a model wrote, flew with real key presses
and landed.*