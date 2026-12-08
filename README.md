# Pink Christmas 2026

A static, original Three.js particle experience. Source lives in `index.html`; the build bundles Three.js and its post-processing locally into `dist/index.html`. `pink-christmas-2026.html` is the independent, directly deployable single-file build.

## Run locally

```sh
npm ci
npm run dev
```

Then visit the local URL Vite prints. For a fresh production build run `npm run build`; publish the contents of `dist/`. A secure context (HTTPS or localhost) is required for camera permission. Camera access is opt in. If declined, tree/nebula buttons, pointer drag, wheel, touch, photo upload, music and fullscreen remain available. Photos are rendered locally and are never uploaded. An original Christmas bell instrumental is synthesized locally with Web Audio and loops continuously. No music service or audio file is required.

## Controls

- Drag to rotate, scroll or pinch to zoom.
- Tree / Nebula buttons or double click to switch particle formations.
- Heart and sparkle buttons trigger the heart and celebration effects.
- Click the tree topper three times for the hidden heart.
- Enable gesture starts the camera only after an explicit click. A closed fist gathers the tree; an open hand disperses it. A finger heart triggers a heart, a V sign launches fireworks behind the tree, and hand movement rotates the scene. Gestures require three consecutive matching detections. Hand landmarks are processed on device.
- Add a memory loads an image locally as a floating ornament.
- The original bell music attempts playback when the page opens. Browser autoplay rules may block it; click the Merry Christmas title once to start. Use the ♫ button to pause or resume. The melody loops continuously.

## Dependencies and attribution

The site code, shader, and visual design in this repository were written for Pink Christmas 2026. No source code, images, or music were copied from the repositories reviewed during research. The four references were: timotechnology/christmas-tree (GPL-3.0), fundbay/christmas-tree (no license shown in the repository page), dongkui555/christmas-tree (no license shown), and HairuFan/interactive-xmas-tree (MIT). Their repositories informed feature research only.

Three.js 0.170.0 is bundled into the single-file build. MediaPipe Tasks Vision 0.10.18 loads from jsDelivr only after camera opt-in, and its hand landmark model loads from Google hosting. Gesture mode therefore needs access to those services; the tree, buttons, and original music do not. Refer to the corresponding upstream license files: [Three.js MIT](https://github.com/mrdoob/three.js/blob/dev/LICENSE), [MediaPipe Apache-2.0](https://github.com/google/mediapipe/blob/master/LICENSE).

Personalized display copy is grouped in the `COPY` object in `index.html`.
