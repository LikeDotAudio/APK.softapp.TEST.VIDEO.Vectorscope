# Contracts: TEST.VIDEO.Vectorscope

Line numbers refer to the files of this repository.

## Launcher manifest (`display.json`)

| Field | Value |
|---|---|
| `name` | `Chroma Vectorscope` |
| `group` / `subGroup` | `Test & Measurement` / `Video Scopes` |
| `app` | `APK:Softapps/TEST/TEST.VIDEO.Vectorscope/index.html` |
| `topic` | `APK.audio/Test/Vectorscope` |
| `autostart` | `false` |
| `icon`, `description` | tile icon and text. The description states intent; see [MANUAL](../%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) |

The monorepo's WEB.OsApi reads this file (`PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:83` `read_app_manifest`, `:118` `place_app`).

The `topic` is a declaration only. The code holds no MQTT client, so nothing publishes or subscribes. The page shows the string in its footer (`index.html:124`).

## Page elements the script needs

| Element id | Use | Kept by |
|---|---|---|
| `viewCanvas` | the drawing | `js/app.js:4` |
| `btnPlay` | stop and start | `js/app.js:6`, `:168` |
| `status` | `PAUSED` / `STREAMING` | `js/app.js:7` |
| `fps` | redraws per second | `js/app.js:8` |

`btnMedia`, `btnReset` and `statInfo` exist in `index.html` (lines 113, 114, 123) and no code reads them.

## Scaffold selector

`const kind = "vectorscope"` (`js/app.js:54`) leads to the branch at `js/app.js:73`. The other branches in the file cannot run.

## Files and commands

- `package.json`: `npm test` runs `node --test test/*.test.mjs`. No dependencies.
- `test/smoke.test.mjs`: keeps `display.json` (`name`, `group`, `app` contains `index.html`) and the presence of `index.html` and `js/app.js`. It does not test behaviour.

## What is not here

No HTTP route, port, environment variable, storage key, `postMessage`, export, shared contract from `/contracts`, or `describe()` call of the softapp SDK.

## External standards

The code implements none. Names in `display.json` and the title are intent, not conformance.

## Runtime behaviour

| Rule | Value | Line |
|---|---|---|
| Canvas size | parent size times `devicePixelRatio`, not less than 200 x 150; again on window `resize` | `js/app.js:14-21` |
| Loop | `requestAnimationFrame`; runs from page load, no click needed | `js/app.js:23-24`, `:163-166` |
| Input of the drawing | the frame time only (`t = time * 0.002`); no signal | `js/app.js:53` |
| Branch that runs | `kind = "vectorscope"`: polar (`js/app.js:73-105`) | `js/app.js:54-56` |
| `#fps` | frames counted over each second or more; reads 60 until the first count | `js/app.js:26-30`, `index.html:122` |
| `#status` | `INIT · STANDBY` until the first press of `#btnPlay` | `index.html:108`, `js/app.js:171` |
| Keys, pointer on the canvas | none | |

`package.json`: `test-video-vectorscope`, `type: module`, MIT, no dependencies.

## Audit coverage

Line-by-line audit, 2026-12-24.

Files read: `index.html`, `js/app.js`, `display.json`, `package.json`, `test/smoke.test.mjs`, `README.md`. TEST.VIDEO.CieGamut was read in full. These files were compared with it line by line (`diff`), and every differing line was read (for `README.md`, the differing lines only).

First-party files not read: none. The repository holds no vendored code. Other `Documentation/` pages are not part of this audit.
