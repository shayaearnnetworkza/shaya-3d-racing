# SHAYA 3D Racing — GitHub Pages

A responsive Three.js browser racing experience with a real-time 3D scene, a 30-vehicle garage (10 cars, 10 trucks, 10 buses), a workshop panel, touch/keyboard/gamepad controls, graphics settings, and four original procedural synth music loops.

## Publish with GitHub Pages
1. Create a new GitHub repository, for example `shaya-3d-racing`.
2. Upload **all files and folders** from this directory to the repository root (especially `index.html`, `shaya-icon.png`, and `manifest.webmanifest`).
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish and open the URL shown on the Pages settings screen.

## Controls
- Steer: A/D or left/right arrows; touch buttons on mobile.
- Accelerate: W/up arrow or touch ▲.
- Brake: S/down arrow or touch ▼.
- Pause: P or pause button.
- Gamepad: left stick to steer, right trigger accelerate, left trigger brake.

## Notes
- Three.js is loaded from jsDelivr, so the published site needs an internet connection to load the 3D engine.
- The vehicle lineup uses procedural 3D meshes and is a prototype, not licensed manufacturer models or a full commercial-grade driving physics simulation.
- Music is generated in-browser with Web Audio after the user taps Start; it does not include copyrighted recordings.
- The workshop controls tune the prototype's power/handling settings and paint colour.
