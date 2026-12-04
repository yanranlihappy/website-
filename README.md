# Happy Li — portfolio town (v0)

A walkable pixel-art town where each building is a design case study.

- **Views:** *3/4* (storefront perspective, default), *Isometric*, and *Top-down*. Switch with the control in the top-left or the `V` key.
- **Move:** WASD / arrow keys, or click/tap anywhere. Click a building to walk there.
- **Open:** walk up to a door — the Dynamic Island pops up — then press `E` or tap it to open the case study sheet.
- **Dock:** About, Work (all projects), Gallery, Contact, and a link to the classic site.
- **Links:** `?view=iso`, `?open=splunk` and `?at=10,1` deep-link to a view, a case study, or a spot in town.

## Edit content

All text lives in `src/content.js`. Replace the placeholder `sections` with your case study content.

## Run locally

No build step. Serve the folder with any static server:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

Deploys as-is to GitHub Pages, Netlify or Vercel.

## Files

- `src/world.js` — the town: buildings, props, cats, collisions
- `src/main.js` — camera views, pixel/grade post-processing, movement
- `src/ui.js` — Dock, Dynamic Island, bottom sheet
- `vendor/three.module.min.js` — three.js r170 (MIT)

## Bedazzle Air (`/bedazzle/`)

Write in the air with hand gestures and every stroke turns into rhinestones. Uses MediaPipe Hand Landmarker (loaded from CDN) and needs camera permission (https or localhost).

- ☝️ index finger only → draw · ✌️ / open palm → move without drawing · ✊ fist for 1.5 s → clear
- No camera? Draw with a mouse or finger.
- Type text and press 💎 to get it in rhinestone script.
