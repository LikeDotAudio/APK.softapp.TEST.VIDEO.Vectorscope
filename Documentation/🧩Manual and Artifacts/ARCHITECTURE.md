# Architecture: Chroma Vectorscope

One static page. No build step, no server part, no dependency.

| Part | File | Holds |
|---|---|---|
| Tile | `display.json` | name, group, path, declared topic |
| Page | `index.html` | header, toolbar, canvas, footer, inline CSS |
| Script | `js/app.js` | canvas sizing, frame loop, drawing, play and pause |
| Test | `test/smoke.test.mjs` | manifest and file presence |

## Flow

1. `resize()` sets the canvas to the container size times the device pixel ratio (`js/app.js:14`).
2. `render(time)` runs for each animation frame (`js/app.js:23`). It counts frames, clears the canvas and draws the grid.
3. It then takes the branch at `js/app.js:73`. It draws a circle, cross hairs and a closed curve of 200 points made from sine and cosine.
4. **▶ Generator** clears the `running` flag, and the loop ends at the next frame. A second press starts it again (`js/app.js:168`).

There is no input stage: no `AudioContext`, no `getUserMedia`, no video element, no bus. The earlier page named WebGL, WebAudio and MediaStream; the code has none of them.
