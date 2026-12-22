# GestureForge 3D

A browser-based 3D creation studio you control with your hands. GestureForge tracks your hands through the webcam, overlays a 3D scene on the camera feed, and turns gestures into actions: pinch to place an object, spread both hands to scale it, thumbs down to undo.

## Features

- **Hand tracking** for up to two hands, using MediaPipe Hands
- **24 object types**, including primitives, architecture, nature, smart objects, and a free curve
- **7 material styles**: matte, metallic, glass, emissive, toon, wireframe, and holographic
- **Physics** powered by cannon-es, which can be switched on or off
- **5 starter scenes**: Empty, City Block, Nature, Room Interior, and Space Station
- **Undo and redo** with a history of up to 50 steps
- **Export** the scene as GLB, or capture it as PNG
- **Synthesized sound effects** generated with Web Audio
- **Saved locally**: the scene is kept in your browser between visits

## Getting started

You need a recent version of Node.js, a webcam, and an internet connection. The MediaPipe model files are loaded from the jsDelivr CDN.

```bash
git clone https://github.com/IAMROCKDEBA/GestureForge-3D.git
cd GestureForge-3D
npm install
npm run dev
```

Open <http://127.0.0.1:5173>, start the camera from the top bar, and allow camera access. To skip the tutorial, open <http://127.0.0.1:5173/?tutorial=0>.

Browsers only allow camera access on `localhost`, `127.0.0.1`, or HTTPS, so a deployed copy must be served over HTTPS.

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Builds for production into `dist/` |
| `npm run preview` | Serves the production build on port 4173 |

## Gestures

Hold a gesture for about 0.3 seconds to confirm it.

| Gesture | Action |
| --- | --- |
| Pinch (thumb and index) | Place an object, or move the selected one |
| Pinch (thumb and middle) | Color mode |
| Open palm | Open the radial menu |
| Two fingers | Line mode |
| Three fingers | Surface mode |
| Four fingers | Solid mode |
| Thumb up / thumb down | Redo / undo |
| Point and swipe | Delete the selected object |
| Both hands pinched, moving apart / together | Scale the selected object up / down |
| Both hands pinched, twisting | Rotate the selected object |

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `G` / `R` / `S` / `C` | Grab / rotate / scale / color mode |
| `P` | Toggle physics |
| `F` | Freeze or unfreeze the camera |
| `E` | Export GLB |
| `Ctrl`/`Cmd` + `Z` / `Y` | Undo / redo |
| `Delete` or `Backspace` | Delete the selected object |
| `Esc` | Clear the selection and close the radial menu |
| `Shift` + `D` | Toggle the performance HUD |

## Project structure

```text
src/
  core/        Gesture recognition, Three.js scene, physics, and sound
  hooks/       Camera, tracking, gesture, and keyboard hooks
  store/       Zustand stores for scene, camera, and UI state
  components/  Canvas, panels, gallery, tutorial, and shared UI
  utils/       Constants, math, and export helpers
```

## Built with

React, Three.js, MediaPipe Hands, cannon-es, Zustand, Framer Motion, Tailwind CSS, and Vite.
