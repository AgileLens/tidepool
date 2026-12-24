# Tidepool v2 — a WebGPU compute study

262,144 particles + 1,024 fish + bioluminescence, all simulated on the GPU
with three.js r185 WebGPURenderer + TSL compute. Zero CPU physics.

## Quickstart

Open **https://agilelens.github.io/tidepool/** in a current desktop browser, or open `index.html` from a checkout. It is one static page with no build step; three.js loads from a CDN, so it needs a network connection.

## Things to Try

1. **Open the page and move the pointer across the water** — the readout fills in (`backend`, `particles`, `fish`, `fps`) and the pointer stirs a glowing wake; a click sets off a burst. In a browser without WebGPU the backend reads `WebGL2` and the simulation still runs.
2. **Press `1` to `4`, or click Drift, Kelp, School or Pulse** — the tide switches mode and the highlighted button follows. `Space` pauses and resumes the simulation.
3. **Drag the slider between `calm` and `vivid`** — the glow changes strength, because the slider scales bloom, the speed-to-brightness gain and the bioluminescence gain and decay together. The setting is kept in `localStorage` as `tidepool-calm` for the next visit. *Known quirk: the labels are currently swapped, so dragging toward `vivid` gives the dimmer, calmer look.*
4. **Click the `density` button** — the page reloads at the next particle count in the cycle 65,536 → 262,144 → 524,288, and the `particles` readout shows it. Adding `?n=65536` to the URL jumps straight to a count.
5. **In a WebXR headset browser, press the XR button and stand inside the pool** — a right-hand pinch cycles the four modes and a left-hand pinch steps through the brightness levels. `?xrscale=` (default `0.09`) and `?xrboost=` (default `1.5`) tune the pool size and brightness.

## Systems
- **Tide particles** — curl-noise currents, 4 modes (Drift/Kelp/School/Pulse)
- **Bioluminescence** — per-particle excitement buffer; stirring, bursts, and
  turbulence make the water glow, then it fades back to dark
- **Fish school** — 2nd compute system; instanced darts oriented along velocity
  with speed-paced tail wiggle; they school, flee your cursor, scatter on Pulse
- **Caustic sand floor** — procedural ridged-noise caustics
- **Post** — RenderPipeline bloom + vignette (flat screens only)
- **WebXR** — stand inside the pool; WebGL fallback for browsers without
  WebXR+WebGPU (`setupWebGLXRFallback`)

## Gotchas applied (from the Unbuilt Theater / easteregg session)
- Billboard quads, never gl_Points (no ~64px Apple GPU size cap)
- All animation dt-based (90 Hz headset safe)
- Angular size clamp `min(size, camDist*0.14)` — fill-rate/white-out guard
  when standing inside the cloud
- No bloom in XR + `uBoost` compensation; left-pinch brightness ladder
  (×0.5/0.75/1/1.5/2.25); right pinch cycles modes
- Meters-scale via `uWorldScale` uniform (0.09 → ~4.7 m pool), not group scale
- `requiredLimits: { maxStorageBuffersInVertexStage: 3 }` — 3 storage buffers
  read in the vertex stage exceeds some default device limits

## URL params
`?n=65536|262144|524288` · `?xrscale=0.09` · `?xrboost=1.5`

## Deploy
Static, no build step. Hosted on **GitHub Pages** from this repo
(`main` branch, root). Live at https://agilelens.github.io/tidepool/
To point a subdomain at it later: CNAME `tidepool.agilelens.com` ->
`agilelens.github.io` and set the custom domain in repo Settings > Pages.
