# AI Master World — redesign v2

A lightweight Astro redesign of AI Master World. The layout uses CSS and a small inline SVG map; it does not add Three.js, external font requests, large background videos, or image-heavy hero assets.

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:4321.

## Production build

```bash
npm run build
```

## Current functionality status

- RED +1 and BLUE -1 update the local browser preview only.
- The global shared counter, global activity feed, and automated daily expansion are not connected to a backend yet.
- The bundled control-room audio is retained. Browsers may require a first click or keypress before audible autoplay is allowed.
- The map is a lightweight inline SVG; interface styling and small transitions use CSS.

Do not publish this as a live global voting system until its backend and abuse controls are connected.
