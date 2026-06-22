# AirDraw ✍️🖐️

Draw in the air with your hand — no mouse, no touch. Your webcam tracks your
index finger and you paint on a mirrored "glass" screen, right in the browser.

**Live demo:** _(add your Vercel URL here after deploying)_

## How to use
- ☝️ **Index finger only** → draw
- ✌️ **Index + middle** → move (pen up)
- ✋ **Open palm + wave** → erase
- Buttons: color, brush size, Undo, Clear, Save PNG
- Keys: `C` clear · `S` save · `Ctrl+Z` undo · `[` `]` brush size

## How it works
A single static `index.html` — hand tracking runs entirely in your browser via
Google's [MediaPipe Hands](https://developers.google.com/mediapipe) (loaded from
a CDN). Nothing is uploaded; the camera feed never leaves your device.

> Requires a browser with camera access over **HTTPS** (any modern desktop or
> mobile browser). Allow the camera prompt when asked.

## Run locally
```bash
python -m http.server 8000
# then open http://localhost:8000
```
