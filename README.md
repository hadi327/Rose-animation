# Rose-animation
# Glowing Blue 3D Particle Rose Garden

An interactive, zero-dependency 3D particle rose garden rendered on an HTML5 `<canvas>` using custom 3D projection math, Fibonacci petal spirals, glowing electric sapphire and cyan shading, attached stems, and branching energy tendrils.

## Features

- **Multi-Petal 3D Rose Head:** 44 layered, cupped petals arranged along a golden-angle ($137.508^\circ$) spiral with glowing cyan petal rims and deeper royal-sapphire interior shading.
- **Anchored Stems & Foliage:** Ribbed particle stems, five-part sepals (calyx), thorns, and veined leaves locked directly to the base of the blooms.
- **Companion Rose Garden:** Surrounding smaller roses with attached stems positioned across varied 3D depths and angles.
- **Branching Tendrils & Ambient Motes:** Organic energy tendrils radiating near the lower stem alongside rising light streaks and floating bokeh particles.
- **Interactive Camera & Bloom:**
  - **Drag** to orbit/rotate in 3D.
  - **Click** (without dragging) to replay the bloom animation from the start.

## Getting Started

No build tools, package managers, or external libraries are required.

1. Save the code as `index.html` (or `rose.html`).
2. Open the file directly in any modern web browser (Chrome, Edge, Firefox, Brave, etc.).

## Customization

Inside the `<script>` tag, you can tweak a few key parameters:

- `HEAD_OFFSET_Y` — Adjusts the vertical placement of the centerpiece rose and stem.
- `createRoseHead(petalCount, ptsPerPetal, ...)` — Controls petal count, particle density per petal, and bloom scale.
- `nearbyRoses` — Add, remove, or reposition surrounding companion flowers in 3D space `(x, y, z)`.
- `scaleFactor` — Scales the overall projection relative to viewport size.

## Tech Stack

- **HTML5 & CSS3** (full-viewport dark canvas styling)
- **Vanilla Java
