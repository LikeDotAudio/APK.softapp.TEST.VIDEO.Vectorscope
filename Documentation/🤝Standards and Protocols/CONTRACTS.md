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
