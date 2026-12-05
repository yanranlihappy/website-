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

## bedazzled (`/bedazzle/`)

A blank page, no UI, no starter text. Type and the words appear in rhinestones. Draw in the air with a hand, or with the mouse.

- Filters: Stella, Lucky, Noir, Mirror (your camera in full colour), Mono (black-and-white film). Switch with the small dots at the bottom (they fade out when idle) or `Tab`; `?theme=mirror` opens one directly
- Type to write · Enter for a new line
- Only your right index finger is the pen (`?pen=left` for left-handed); the other hand is ignored except for the two-hands gesture
- ☝️ index finger only, or 🤏 pinch thumb + index → draw (pinch reads best from any angle). The pen trails your fingertip on a short string, so small shakes don't wobble the line · ✌️ / open palm → move · 🖐 open palm swiped fast sideways → wipe everything · ✊ fist for 1.5 s → clear
- 🙌 hold both hands open for a moment → stones rain from your fingertips and gather into *in Seattle* (`?spell=...` to change the word; `?debug` shows what each hand is doing)
- `Esc` clear · `⌘/Ctrl+Z` undo the last drawn stroke · `⌘/Ctrl+S` save PNG · `` ` `` show/hide the camera feed
- The camera starts on load and shows you, tinted to the theme; `` ` `` hides it (needs https or localhost). Hand tracking: MediaPipe Hand Landmarker from CDN.
