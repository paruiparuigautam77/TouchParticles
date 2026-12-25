# TouchParticles

▶ **Live:** https://thirteenhere.github.io/TouchParticles/

Magnetic 3D multi-touch particle powers.

Made with ❤️ by Thirtéèn

---

**Magnetic Field 3D — Multi-Touch Particle Powers**

A single-page interactive experiment: thousands of glowing metal particles in real 3D space, controlled by your fingers — or your hand through the webcam.

▶️ **Live demo:** https://thirteenhere.github.io/TouchParticles/

## Controls

| Gesture | Effect |
|---|---|
| Touch / click & move | Your finger becomes a magnetic pole — particles stream and swirl around it |
| Multiple fingers | Each finger is its own pole; field arcs and a particle web form between them |
| Hold | Charge / compress the metal at that pole |
| Release | Fiery 3D explosion, bigger the longer you charged |
| Tap | Pulse ripple |
| Double-tap | Big shockwave |
| Pinch / spread | Field strength |
| Two-finger drag | Orbit the camera |
| Fast drag | Fling the metal |
| Shake (mobile) | Scatter |

## Hand tracking

Tap **Allow camera** and use your hand: open palm forms the metal into your hand shape, a fist charges it, opening your fist explodes it, pointing fires a particle beam, and two hands stretch a field bridge between them. Camera access needs HTTPS (the live demo link works) and your permission — video is processed locally in your browser and never uploaded.

## Tech

- [Three.js](https://threejs.org/) — 7,500 particles (3,500 on mobile) with a custom shader, perspective depth, orbiting camera, starfield and fog
- [MediaPipe Hands](https://developers.google.com/mediapipe) — webcam hand tracking
- One standalone `index.html` — no build step. Just open it in a browser (internet needed on first load for the libraries).

Made with [Muse](https://muse.ai) ✨
