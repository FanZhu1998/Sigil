# Sigil

Hand-gesture spellcasting in the browser. One HTML file tracks your hands through the webcam and draws shields, portals, bolts, a whip of light and a time stop over the camera image. No build step and no assets.

## Run it

Open `index.html` in Chrome or Edge, or serve the folder and open it from localhost:

```bash
python -m http.server 8000
```

The page starts on a self-running demo that needs no camera and shows every spell in about a minute. **Use my camera** switches to the webcam. On first use it downloads the MediaPipe hand tracker (about 8 MB) from a CDN. Phones need the page served over https.

## Spells

The chips at the bottom of the screen always show what you can cast from where you are, and **Spellbook** (or `B`) lists everything.

### One hand

| Gesture | Spell |
|---|---|
| Open palm | **Shield.** A sigil that follows and tilts with the hand. A quick push toward the camera fires a pulse. A fist shatters it. |
| Point, circle about twice | **Portal.** Three destinations, in rotation. A fist held over it closes it. |
| Point, one fast straight stroke | **Rift.** Cuts the picture open for a moment. Across an open portal, it cuts the portal shut. |
| Hold a fist for a bit over half a second, then open the hand | **Blast.** The longer the hold, the bigger. Open the hand mid-throw and it flies off as a **Bolt** instead. |
| Index and little finger up | **Time Stop.** Sparks hang in the air and the picture holds. Turn that hand like a dial to wind time back, up to four seconds. Relax the hand and time runs on. |

### Two hands

| Gesture | Spell |
|---|---|
| Two shields, brought together | **Great Seal.** Pull your hands apart to grow it, turn them like a wheel to turn it, push for a shockwave. A fist shatters it. |
| Pinch with both hands | **Tether.** Let one hand go and it stays with the other as a **Whip**. Flick to crack it. |
| Palms facing each other | **Orb.** Clap for a **Nova**, or sweep both hands one way to throw it as a comet. |
| Fists together, then pull apart | **Mirror.** The room folds and shatters into shards. |

### Combos

- Shatter a shield and keep the fist closed: it charges straight into a blast.
- Bolts bounce off a lit shield or the Great Seal. An open portal swallows them.
- Shatter a shield, stop time, wind back: the sparks fly home and the shield pulls itself together. Let go and it shatters again.
- Stop time, throw a bolt, let time go: the bolt hangs in the air until then.

## Keys and options

| Key | Action |
|---|---|
| B | Spellbook |
| D | Tracking overlay: skeleton, pose, finger curl, hand roll, which spell holds each hand, frame rate |
| C | Cycle the color theme (Amber, Emerald, Arcane, Frost) |
| F | Fullscreen |
| 1 2 3 4 5 6 | Demo only: steer a hand with the pointer as palm, point, pinch, fist, horns (index and little finger), cup (palm turned inward) |
| 0, T, Q / E / wheel | Demo only: back to the self-running demo, add the second hand, turn the hand |

URL parameters: `?theme=0..3`, `?scene=0..2` (first portal destination), `?delegate=CPU` (if GPU tracking misbehaves), `?ldr` (force 8-bit render targets), `?nohist` (run without the stored camera frames the time spell uses), `?bg=bright` (preview the demo in a bright room).

Every threshold and look constant is in `CFG` at the top of the script. In the browser console, `sigil.CFG` is live and `sigil.casts` lists what has been cast.

## How it works

- **Effects are drawn by shaders at runtime.** Sigils are signed-distance line art in layers at different depths, so they show parallax as the hand tilts. Sparks are stateless GPU particles. Portal destinations, the orb, the mirror shards and the rift are procedural too.
- **Light is rendered on its own, then composited.** Effects go to a float buffer with a multi-level bloom. The camera image is exposed down using its own average brightness, so effects hold up in a bright room, and the glow relights dark areas.
- **Effects ride the hand on filters and springs.** Landmarks pass through a 1-euro filter, poses need a short hold with hysteresis, and hands keep their identity by continuity, with a velocity prediction so a fast throw is not taken for a second hand.
- **Spells arbitrate.** Two-hand spells claim their hands each frame, so a fist that is folding the mirror or closing a portal does not also charge a blast.
- **Magic runs on its own clock.** Sparks, shock rings and sigil motion are functions of a clock that the time spell can stop and run backwards, which is why they hang and then retrace their paths. The last four seconds of camera frames are kept in a small texture array for the picture to wind back through.
- **Each stage has a fallback.** 8-bit targets when float ones are missing, CPU tracking when GPU tracking fails, a second CDN, a held picture when the frame history cannot be allocated, lower resolution on slow machines, and the demo when there is no camera. One failed frame clears the spells and carries on instead of stopping the page.

The only external dependency is the hand tracker (`@mediapipe/tasks-vision` 1.2.3, Apache-2.0), loaded on demand. Place `hand_landmarker.task` next to `index.html` to skip the model download.

## Privacy

Video is processed in the page; nothing in this file uploads it.

The page carries a network policy (a `Content-Security-Policy` line in the `<head>`) that lets its scripts connect only to the page's own origin and to the three hosts the tracker is downloaded from: `cdn.jsdelivr.net`, `unpkg.com` and `storage.googleapis.com`.

One thing it blocks is deliberate. About a minute after a tracker starts, and then at intervals, the MediaPipe library tries to post usage statistics to `odml.pa.googleapis.com`. In a test without the policy the first post was 141 bytes. Reading the library's code, it holds the task type, running mode, library version, operating-system family and timing counters, and no images. The library has no documented switch for it, so the policy makes the browser refuse the request; the console shows one "Refused to connect" message when that happens. To allow the reports, delete the policy line.

If you add code that talks to another host, add that host to the same line.

Tested in headless Chrome with the policy in place: the tracker loads and tracks from either CDN, with the page served from localhost and opened as a local file, and the report is refused.

## Status

- Every spell and combo above has been run with a jointed model hand that feeds the same gesture code the camera does, stepped frame by frame in headless Chrome with software rendering. Most are in the self-running demo. The comet throw, a bolt thrown in stopped time, closing a portal with a fist and the whip going back to a tether were run from scripted scenarios, and the bounce off the Great Seal with a bolt the test put in flight.
- The real MediaPipe tracker has driven Shield, the Great Seal (fuse, shockwave, shatter) and Time Stop with rewind, against a drawn hand. The drawn hand's fist, pinch, pointing and edge-on poses are not detected reliably, so everything built on those is untested through the real tracker. Nothing has been tested with real hands yet, and gesture thresholds may need tuning. The tracking overlay shows the numbers to tune from.
- Frame rate on real hardware has not been measured.
- No sound yet.
