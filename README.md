# Sigil

<p align="center">
  <img src="screenshots/hero.jpg" width="100%" alt="The Great Seal: a large sigil of light held between two raised hands. Chips along the bottom of the window list what can be cast next.">
</p>
<p align="center"><sub>The Great Seal in the built-in demo. Every picture here is a frame of that demo: a drawn room and drawn hands stand in for the camera.</sub></p>

Hand-gesture spellcasting in the browser. One HTML file tracks your hands through the webcam and draws shields, portals, bolts, a whip of light and a time stop over the camera image. There is no build step, and the app loads no image or sound files; `screenshots/` is only for this page.

## Run it

Open `index.html` in Chrome or Edge, or serve the folder and open it from localhost:

```bash
python -m http.server 8000
```

The page starts on a self-running demo that needs no camera and shows every spell in a little over a minute. **Use my camera** switches to the webcam. On first use it downloads the MediaPipe hand tracker (about 8 MB) from a CDN. Phones need the page served over https.

## Gallery

<table>
  <tr>
    <td width="33%" align="center" valign="top"><img src="screenshots/shield.jpg" alt="A round sigil of light hovering in front of a raised hand."><br><b>Shield</b><br><sub>Open palm</sub></td>
    <td width="33%" align="center" valign="top"><img src="screenshots/pulse.jpg" alt="A ring of light and a spray of sparks bursting from the shield."><br><b>Pulse</b><br><sub>Push toward the camera</sub></td>
    <td width="33%" align="center" valign="top"><img src="screenshots/blast.jpg" alt="A starburst inside a toothed ring, with a wider ring of light spreading out."><br><b>Blast</b><br><sub>Hold a fist, then open it</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="screenshots/portal.jpg" alt="A ring of sparks opening onto a sunrise above clouds and mountains."><br><b>Portal</b><br><sub>Point, circle twice</sub></td>
    <td align="center" valign="top"><img src="screenshots/bolt-portal.jpg" alt="A bolt of light flying from an open hand into the portal."><br><b>Bolt into a portal</b><br><sub>Open the fist mid-throw</sub></td>
    <td align="center" valign="top"><img src="screenshots/rift.jpg" alt="A jagged violet cut drawn across the portal by a pointing finger."><br><b>Rift</b><br><sub>Point, one fast straight stroke</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="screenshots/bolt-shield.jpg" alt="A bolt striking the rim of a shield in a flash."><br><b>Bolt off a shield</b><br><sub>A lit shield bounces it back</sub></td>
    <td align="center" valign="top"><img src="screenshots/great-seal.jpg" alt="A large many-ringed sigil held between two hands, with four small sigils on its rim."><br><b>Great Seal</b><br><sub>Two shields, brought together</sub></td>
    <td align="center" valign="top"><img src="screenshots/shockwave.jpg" alt="The Great Seal flaring white as a ring of light spreads from it."><br><b>Shockwave</b><br><sub>Push the Great Seal</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="screenshots/tether.jpg" alt="A crackling strand of light stretched between two hands."><br><b>Tether</b><br><sub>Pinch with both hands</sub></td>
    <td align="center" valign="top"><img src="screenshots/whip.jpg" alt="A whip of light curling from one hand, its tip cracking in a flash."><br><b>Whip</b><br><sub>Let one hand go, then flick</sub></td>
    <td align="center" valign="top"><img src="screenshots/orb.jpg" alt="A ball of fire turning between two facing palms, with small arcs of lightning."><br><b>Orb</b><br><sub>Palms facing each other</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="screenshots/nova.jpg" alt="A white burst with rings of light filling the room."><br><b>Nova</b><br><sub>Clap the orb</sub></td>
    <td align="center" valign="top"><img src="screenshots/mirror.jpg" alt="The room folded into a kaleidoscope of shards."><br><b>Mirror</b><br><sub>Fists together, then pull apart</sub></td>
    <td align="center" valign="top"><img src="screenshots/time-stop.jpg" alt="A green dial of rings and glyphs around a hand with index and little finger raised, beside a burst of sparks hanging in mid-air."><br><b>Time Stop</b><br><sub>Index and little finger up</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center" valign="top"><img src="screenshots/butterflies.jpg" alt="A swarm of glowing violet butterflies pouring out of a hand that holds up two fingers."><br><b>Butterflies</b><br><sub>Hold a fist, then raise two fingers</sub></td>
    <td width="50%" align="center" valign="top"><img src="screenshots/bolt-butterflies.jpg" alt="A bolt thrown from one hand bursting into butterflies before it reaches the other hand's two raised fingers, with the first swarm still in the air."><br><b>Bolt into butterflies</b><br><sub>Throw a bolt at two raised fingers</sub></td>
  </tr>
</table>

## Spells

The chips at the bottom of the screen always show what you can cast from where you are, and **Spellbook** (or `B`) lists everything.

<p align="center">
  <img src="screenshots/spellbook.jpg" width="100%" alt="The demo with an open portal and the Spellbook panel beside it, listing every gesture and combo. Three chips under the picture say what can be done with the portal.">
</p>

### One hand

| Gesture | Spell |
|---|---|
| Open palm | **Shield.** A sigil that follows and tilts with the hand. A quick push toward the camera fires a pulse. A fist shatters it. |
| Point, circle about twice | **Portal.** Three destinations, in rotation. A fist held over it closes it. |
| Point, one fast straight stroke | **Rift.** Cuts the picture open for a moment. Across an open portal, it cuts the portal shut. |
| Hold a fist for a bit over half a second, then open the hand | **Blast.** The longer the hold, the bigger. Open the hand mid-throw and it flies off as a **Bolt** instead. |
| Hold a fist the same way, then raise two fingers | **Butterflies.** The energy leaves as a swarm of violet butterflies instead of a blast. |
| Index and little finger up | **Time Stop.** Sparks hang in the air and the picture holds. Turn that hand like a dial to wind time back, up to four seconds. Relax the hand and time runs on. |

### Two hands

| Gesture | Spell |
|---|---|
| Two shields, brought together | **Great Seal.** Pull your hands apart to grow it, turn them like a wheel to turn it, push for a shockwave. A fist shatters it. |
| Pinch with both hands: thumb and index fingertips together, the other fingers open or curled | **Tether.** A glint at a pinch shows it has registered. Let one hand go and the cord stays with the other as a **Whip**. Flick to crack it. |
| Palms facing each other | **Orb.** Clap for a **Nova**, or sweep both hands one way to throw it as a comet. |
| Fists together, then pull apart | **Mirror.** The room folds and shatters into shards. |

### Combos

- Shatter a shield and keep the fist closed: it charges straight into a blast.
- Bolts bounce off a lit shield or the Great Seal. An open portal swallows them.
- Shatter a shield, stop time, wind back: the sparks fly home and the shield pulls itself together. Let go and it shatters again.
- Stop time, throw a bolt, let time go: the bolt hangs in the air until then.
- Throw a bolt at two raised fingers: it bursts into butterflies.
- Stop time and the butterflies hang in the air. Wind back and they fly home.

Shatter, stop, wind back, step by step:

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="screenshots/rewind-1-shatter.jpg" alt="A shield bursting into sparks."><br><sub><b>1.</b> Shatter a shield</sub></td>
    <td width="25%" align="center" valign="top"><img src="screenshots/rewind-2-stop.jpg" alt="The sparks frozen in mid-air beside a green time dial."><br><sub><b>2.</b> Stop time: the sparks hang</sub></td>
    <td width="25%" align="center" valign="top"><img src="screenshots/rewind-3-wind-back.jpg" alt="The sparks drawn back to the center as the dial turns."><br><sub><b>3.</b> Wind back: they fly home</sub></td>
    <td width="25%" align="center" valign="top"><img src="screenshots/rewind-4-whole.jpg" alt="The shield whole again beside the dial."><br><sub><b>4.</b> The shield is whole again</sub></td>
  </tr>
</table>

## Keys and options

| Key | Action |
|---|---|
| B | Spellbook |
| D | Tracking overlay: skeleton, pose, finger curl, hand roll, which spell holds each hand, frame rate |
| C | Cycle the color theme (Amber, Emerald, Arcane, Frost) |
| F | Fullscreen |
| 1 2 3 4 5 6 7 | Demo only: steer a hand with the pointer as palm, point, pinch, fist, horns (index and little finger), cup (palm turned inward), two fingers |
| 0, T, Q / E / wheel | Demo only: back to the self-running demo, add the second hand, turn the hand |

The four themes, on the same pulse:

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="screenshots/theme-amber.jpg" alt="A shield firing a pulse in the amber theme."><br><sub><b>Amber</b></sub></td>
    <td width="25%" align="center" valign="top"><img src="screenshots/theme-emerald.jpg" alt="The same pulse in the green Emerald theme."><br><sub><b>Emerald</b></sub></td>
    <td width="25%" align="center" valign="top"><img src="screenshots/theme-arcane.jpg" alt="The same pulse in the violet Arcane theme."><br><sub><b>Arcane</b></sub></td>
    <td width="25%" align="center" valign="top"><img src="screenshots/theme-frost.jpg" alt="The same pulse in the ice-blue Frost theme."><br><sub><b>Frost</b></sub></td>
  </tr>
</table>

URL parameters: `?theme=0..3`, `?scene=0..2` (first portal destination), `?delegate=CPU` (if GPU tracking misbehaves), `?ldr` (force 8-bit render targets), `?nohist` (run without the stored camera frames the time spell uses), `?bg=bright` (preview the demo in a bright room).

Every threshold and look constant is in `CFG` at the top of the script. In the browser console, `sigil.CFG` is live and `sigil.casts` lists what has been cast.

## How it works

- **Effects are drawn by shaders at runtime.** Sigils are signed-distance line art in layers at different depths, so they show parallax as the hand tilts. Sparks are stateless GPU particles. Portal destinations, the orb, the mirror shards and the rift are procedural too.
- **Light is rendered on its own, then composited.** Effects go to a float buffer with a multi-level bloom. The camera image is exposed down using its own average brightness, so effects hold up in a bright room, and the glow relights dark areas.
- **Effects ride the hand on filters and springs.** Landmarks pass through a 1-euro filter, poses need a short hold with hysteresis, and hands keep their identity by continuity, with a velocity prediction so a fast throw is not taken for a second hand.
- **Spells arbitrate.** Two-hand spells claim their hands each frame, so a fist that is folding the mirror or closing a portal does not also charge a blast.
- **Magic runs on its own clock.** Sparks, butterflies, shock rings and sigil motion are functions of a clock that the time spell can stop and run backwards, which is why they hang and then retrace their paths. The last four seconds of camera frames are kept in a small texture array for the picture to wind back through.
- **Each stage has a fallback.** 8-bit targets when float ones are missing, CPU tracking when GPU tracking fails, a second CDN, a held picture when the frame history cannot be allocated, lower resolution on slow machines, and the demo when there is no camera. One failed frame clears the spells and carries on instead of stopping the page.
- **A spell can be one block.** Butterflies is the pattern for adding an effect without touching the others: one block of the script holds its settings (`CFG.flutter`), shader, buffer and state, and the rest of the page reaches it through three calls, `update`, `draw` and `clear`.

The only external dependency is the hand tracker (`@mediapipe/tasks-vision` 1.2.3, Apache-2.0), loaded on demand. Place `hand_landmarker.task` next to `index.html` to skip the model download.

## Privacy

Video is processed in the page; nothing in this file uploads it.

The page carries a network policy (a `Content-Security-Policy` line in the `<head>`) that lets its scripts connect only to the page's own origin and to the three hosts the tracker is downloaded from: `cdn.jsdelivr.net`, `unpkg.com` and `storage.googleapis.com`.

One thing it blocks is deliberate. About a minute after a tracker starts, and then at intervals, the MediaPipe library tries to post usage statistics to `odml.pa.googleapis.com`. In a test without the policy the first post was 141 bytes. Reading the library's code, it holds the task type, running mode, library version, operating-system family and timing counters, and no images. The library has no documented switch for it, so the policy makes the browser refuse the request; the console shows one "Refused to connect" message when that happens. To allow the reports, delete the policy line.

If you add code that talks to another host, add that host to the same line.

Tested in headless Chrome with the policy in place: the tracker loads and tracks from either CDN, with the page served from localhost and opened as a local file, and the report is refused.

## Status

- Every spell and combo above has been run with a jointed model hand that feeds the same gesture code the camera does, stepped frame by frame in headless Chrome with software rendering. Most are in the self-running demo. The comet throw, a bolt thrown in stopped time, closing a portal with a fist, the whip going back to a tether, a tether from pinches made with curled fingers, and butterflies under a time stop were run from scripted scenarios, and the bounce off the Great Seal with a bolt the test put in flight.
- The real MediaPipe tracker has driven Shield, the Great Seal (fuse, shockwave, shatter) and Time Stop with rewind, against a drawn hand. The drawn hand's fist, pinch, pointing and edge-on poses are not detected reliably.
- The pinch the tether goes by was tuned on photos of real hands, run through the real tracker: the 2,062 photos of the Sign Language Digits Dataset, and the sample images and two test videos from Google's MediaPipe repositories. None of these are in this repository.
  - A pinch with the other fingers open is now recognized in 97% of its photos (84% passed the old threshold), and one with the other fingers curled in 79% (2% before).
  - Of 1,321 hands doing something else, one was taken for a pinch. No other pose label changed in any photo, and on both videos every frame reads as it did before.
  - With pairs of the pinch photos moved about in front of the tracker, the tether formed for 8 of 8 open-finger pairs (6 of 8 before) and 6 of 8 curled-finger pairs (none before), and for none of 16 pairs of relaxed hands and thumbs-up.
  - A real fist followed by a real two-finger hand gave Butterflies 6 times out of 6, and followed by an open hand it still gave a Blast, 3 out of 3.
- The page has been tried with a live webcam, which is where the weak tether showed up. The changes made for it have been checked against those photos and videos only, not yet live, so thresholds may still need tuning. The tracking overlay shows the numbers to tune from; for a pinch they are on the line that starts `grip:`.
- Frame rate on real hardware has not been measured.
- No sound yet.
