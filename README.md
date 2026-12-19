# BLACKSITE: Operation Dusk

A small, playable browser prototype for a mobile-first tactical stealth game. The environment is an original, procedural 3D scene inspired by the uploaded visual references (industrial military compound, watchtowers, containers, patrols and dusk lighting). The uploaded reference images are not redistributed in this project.

## Current prototype features

- Three.js 3D scene with a fenced industrial compound.
- Third-person and first-person camera toggle (`F` on desktop or the on-screen button).
- Desktop keyboard movement: `W A S D` or arrow keys; `Shift` to run; `Ctrl` to crouch.
- Drag the scene to rotate the camera.
- Mobile virtual joystick and touch action buttons.
- Three simple patrol guards with basic visual detection.
- Mission loop: retrieve the intelligence case, then reach the extraction marker.
- Pause, restart, health and ammunition HUD.

## Run locally

Because this project uses JavaScript ES modules, serve the folder over HTTP rather than opening `index.html` directly.

For example, with Python 3 installed:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in a browser.

## Publish with GitHub Pages

1. Create a new **public** GitHub repository (or use a private repository if your Pages plan supports it).
2. Upload `index.html`, `style.css`, `game.js`, and `README.md` to the repository root.
3. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Open the Pages URL shown by GitHub after deployment.

## Dependencies and network

- Three.js `0.160.0`, loaded as an ES module from jsDelivr.
- Google Fonts (Changa and Rajdhani) loaded from Google Fonts.
- A network connection is required on first load for these CDN resources. No build step is required.

## Known prototype limitations

This is a first playable prototype, not a production-scale Battlefield/IGI game. Character animation, detailed weapon models, sound, collision-aware navigation, advanced enemy AI, save data, multiplayer, and optimized art assets are not implemented yet. The guards and shooting interaction are intentionally simplified gameplay mechanics. The scene uses procedural geometry so it remains lightweight and easy to publish.

## Suggested next milestone

Replace placeholder geometry with optimized character, weapon, vehicle and environment assets; add animation and sound; then profile and optimize on a representative Android phone before expanding the mission.
