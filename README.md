# MusicLights

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/HTML5_Canvas-Zero_Deps-FBBC04?style=for-the-badge" alt="HTML5 Canvas Zero Dependencies">
  <a href="./LICENSE.md"><img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License"></a>
</p>

**MusicLights** is a lightweight, zero-dependency, tree-shakeable **music visualization library** written in **TypeScript** for web browsers using the Web Audio API and HTML5 Canvas.

Each visualizer is modular so you only bundle the effects you use, keeping your web app fast and lean.

## Visualizers

### `CellBars`
Symmetric frequency bars rendered with square cells whose hue shifts smoothly outward.

![CellBars Music Visualizer](./imgs/cellbars.png)

## Usage

Import the root `MusicLights` factory along with any visualizers you want, attach your `<audio>` (or `<video>`) and `<canvas>` elements, and chain `.addVisualizer(...)`:

```ts
import { MusicLights } from './lib/MusicLights';
import { CellBars } from './lib/visualizers/CellBars';

MusicLights(audioEl, canvasEl, options)
  .addVisualizer(CellBars(options));
```

Check each visualizer's TypeScript definitions under `lib/visualizers/` for available configuration options.

> **Note:** The API is still evolving and subject to breaking changes.

## Local Development

```bash
pnpm install
pnpm dev
```

Build for production with `pnpm build` (runs `tsc && vite build`).

## Styling Tips

Keep layout and background styling in CSS rather than inside the canvas library:

- **Background colors & gradients:** Apply `background-color` or CSS gradients directly to the `<canvas>` element.
- **Fullscreen layout:** Use `position: absolute; inset: 0;` on the canvas container.
- **Background video:** Pass a `<video>` element as the media source to sync visuals directly with video audio.

## Contributing

Contributions and new canvas visualizers are welcome via pull requests!
