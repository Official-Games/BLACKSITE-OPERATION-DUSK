# BLACKSITE: Operation Dusk — v0.2

A mobile-first browser prototype for a fictional tactical stealth game.

## v0.2 changes
- Landscape-first gameplay layout. On portrait phones the game surface rotates to landscape; supported browsers are also asked to lock orientation.
- Icon-only touch controls for fire, aim, jump, crouch, prone, stand, camera switch, reload, weapon switch and interact.
- Expanded HUD with weapon name, magazine and reserve ammunition.
- Improved procedural player silhouette with helmet, tactical vest, pouches, backpack, limbs and a low-poly rifle, plus pistol and knife display models.
- Added basic posture and jump controls, reload, and weapon cycling.

## Controls
- Mobile: left virtual joystick; right-side icon controls.
- Desktop: WASD/arrows move, Shift run, F switch camera, E interact, R reload, Space jump, C crouch, Z prone, Escape pause; drag to rotate view; left mouse fires.

## Run locally
Serve this folder over HTTP, for example:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Publish
Upload the files in the project root to the repository root and enable GitHub Pages from `main` / `/(root)`.

## Dependencies
- Three.js 0.160.0 via jsDelivr ES module CDN.
- Google Fonts (Changa and Rajdhani).
- Network access is required for CDN assets.

## Known limitations
This remains a prototype. Character animation is procedural and limited; the weapon models are simple geometric placeholders, not production assets. The jump is a basic vertical motion; posture changes are visual/gameplay approximations. No multiplayer, advanced pathfinding, collision system, or production-quality sound is included. Mobile orientation locking is browser-dependent; the CSS rotation fallback is provided.
