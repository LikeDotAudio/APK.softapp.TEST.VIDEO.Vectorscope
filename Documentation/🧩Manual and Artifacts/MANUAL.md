# Manual: Chroma Vectorscope

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

WARNING: This page is a scaffold. It does not measure a signal. Do not use it for a decision about a signal.

The launcher text says that the page will plot Cb and Cr against 75% and 100% SMPTE colour targets and the I and Q axes.
The code does not do this yet. It draws an animation from the clock.
It reads no picture and computes no Cb or Cr. It draws no target box, no I or Q axis and no skin line.

## Before you start

- Use a current browser.
- No microphone, camera, file or message broker is necessary.

## Start

1. Serve the folder with a web server.
2. Open `index.html` from that server.
3. On a portal, open `/APK:Softapps/TEST/TEST.VIDEO.Vectorscope/index.html` instead.

The page starts the animation immediately.

## The screen

![The page as it opens](../%F0%9F%93%B8Shots/page.png)

The picture shows the real page in headless Chrome. The trace is the animation, not a measurement.

| Part | What you see |
|---|---|
| Title bar | Icon, name, group badge and the words `INIT · STANDBY` |
| **▶ Generator** | Stops and starts the animation |
| **⧉ Media Capture** | Does nothing. No code is connected to it |
| **↺ Reset** | Does nothing. No code is connected to it |
| Drawing area | A grid of five rows and a looping curve inside a circle with cross hairs |
| RATE | Screen redraws for each second |
| STATUS | Always `ACTIVE`, also when the animation is stopped |
| TOPIC | A topic name. The page does not publish to it |

## Operate

1. Press **▶ Generator** to stop the animation.
2. Read `PAUSED` at the top right.
3. Press **▶ Generator** again to start the animation.
4. Read `STREAMING` at the top right. No data streams to any place.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The trace does not follow your signal | The page reads no signal | Use a tool that reads the signal |
| **Media Capture** does not ask for permission | The button has no handler | None. This is the present state of the code |
| `STATUS` stays `ACTIVE` | The code never changes this field | Read the words at the top right |
| `RATE` shows a very low value after a pause | The first count includes the pause time | Wait one second |
| The drawing area is empty | The script did not run | Serve the folder over HTTP, then load the page again |

## Limits

- No measurement of any kind.
- No data goes to the message bus or to a server.
- The page keeps no setting.
