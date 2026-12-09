# Sigil

Hand-gesture spellcasting in the browser. One HTML file tracks your hands through the webcam and draws shields, portals and sparks over the camera image. No build step and no assets.

## Run it

Open `index.html` in Chrome or Edge, or serve the folder and open it from localhost:

```bash
python -m http.server 8000
```

The page starts on a self-running demo that needs no camera. **Use my camera** switches to the webcam. On first use it downloads the MediaPipe hand tracker (about 8 MB) from a CDN. Video is processed in the tab and is never uploaded. Phones need the page served over https.

## Gestures

| Gesture | Effect |
|---|---|
| Open palm | A sigil shield that follows and tilts with the hand. A quick push toward the camera fires a pulse. |
| Point and draw about two circles | A ring of sparks that opens a portal. There are three destinations, in rotation. |
| Pinch with both hands | A crackling tether between them. |
| Fists together, then pull apart | The room folds and shatters into mirrored shards. |
| Fist | Shatters that hand's shield. One fist held over a portal closes it. |

## Keys and options

| Key | Action |
|---|---|
| D | Tracking overlay: skeleton, pose, finger curl, frame rate |
| C | Cycle the color theme (Amber, Emerald, Arcane, Frost) |
| F | Fullscreen |
| 1 2 3 4 0 T | Demo only: palm, point, pinch, fist, auto, second hand |

URL parameters: `?theme=0..3`, `?scene=0..2` (first portal destination), `?delegate=CPU` (if GPU tracking misbehaves), `?ldr` (force 8-bit render targets), `?bg=bright` (preview the demo in a bright room).

Every threshold and look constant is in `CFG` at the top of the script. In the browser console, `sigil.CFG` is live.

## How it works

- **Effects are drawn by shaders at runtime.** The sigils are signed-distance line art in four layers at different depths, so they show parallax as the hand tilts. Sparks are stateless GPU particles. The portal destinations and the mirror shards are procedural too.
- **Light is rendered on its own, then composited.** Effects go to a float buffer with a multi-level bloom. The camera image is exposed down using its own average brightness, so effects hold up in a bright room, and the glow relights dark areas.
- **Effects ride the hand on filters and springs.** Landmarks pass through a 1-euro filter, poses need a short hold with hysteresis, and hands keep their identity by continuity, not by the tracker's left/right label.
- **Each stage has a fallback.** 8-bit targets when float ones are missing, CPU tracking when GPU tracking fails, a second CDN, lower resolution on slow machines, and the demo when there is no camera.

The only external dependency is the hand tracker (`@mediapipe/tasks-vision`, Apache-2.0), loaded on demand. Place `hand_landmarker.task` next to `index.html` to skip the model download.

## Status

- Camera mode has been run with the real tracker against a drawn hand through a simulated webcam, not yet against real hands. Gesture thresholds may need tuning. The tracking overlay shows the numbers to tune from.
- No sound yet.
