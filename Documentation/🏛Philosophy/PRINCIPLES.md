# Principles: Chroma Vectorscope

## Kept by the code

- **Autonomous.** One page and one script, no framework, no dependency, no request to another host (`index.html`, `js/app.js`).
- **The house dark look.** Colours are CSS variables in the page (`index.html`, `:root`).
- **Declared, not discovered.** `display.json` is the launcher tile.

## Stated before, not kept yet

The earlier page said "All measurements derive from true frame pixels and audio PCM buffers". This repository has no measurement: the trace comes from `Math.sin` of the frame time (`js/app.js:51` onwards).

The house rule in the APK.audio monorepo is that an unproven value must look unproven. This page does not mark its animation as simulated (`index.html:108`, `:123`).
