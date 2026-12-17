# Sigil

<p align="center">
  <img src="screenshots/hero.jpg" width="100%" alt="The Great Seal: a large sigil of light held between two raised hands. Chips along the bottom of the window list what can be cast next.">
</p>
<p align="center"><sub>The Great Seal in the built-in demo. Every picture here is a frame of that demo: a drawn room and drawn hands stand in for the camera.</sub></p>

Hand-gesture spellcasting in the browser. One HTML file tracks your hands through the webcam and draws shields, portals, bolts, a whip of light and a time stop over the camera image, and every spell has a sound. There is no build step, and the app loads no image or sound files: the pictures are drawn and the sounds are made as they play. `screenshots/` is only for this page.

## Run it

Open `index.html` in Chrome or Edge, or serve the folder and open it from localhost:

```bash
python -m http.server 8000
```

The page starts on a self-running demo that needs no camera and shows every spell in a little over a minute. It is silent until you press **Watch the demo** or start the camera; after that, **Sound** or `M` switches the sound off and on. **Use my camera** switches to the webcam. On first use it downloads the MediaPipe hand tracker (about 8 MB) from a CDN. Phones need the page served over https.

## Gallery

<table>
  <tr>
    <td width="33%" align="center" valign="top"><img src="screenshots/shield.jpg" alt="A round sigil of light hovering in front of a raised hand."><br><b>Shield</b><br><sub>Open palm</sub></td>
    <td width="33%" align="center" valign="top"><img src="screenshots/pulse.jpg" alt="The shield's outer ring of glyphs, lifted off the shield and grown to more than twice its size as it flies toward the viewer."><br><b>Pulse</b><br><sub>Push toward the camera</sub></td>
    <td width="33%" align="center" valign="top"><img src="screenshots/blast.jpg" alt="A ring of glyphs and an eight-pointed star flying out of an open hand toward the viewer, inside a larger toothed ring that is burning away at the edges of the picture."><br><b>Blast</b><br><sub>Hold a fist, then open it</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="screenshots/portal.jpg" alt="A ring of sparks opening onto a sunrise above clouds and mountains."><br><b>Portal</b><br><sub>Point, circle twice</sub></td>
    <td align="center" valign="top"><img src="screenshots/bolt-portal.jpg" alt="A bolt of light flying from an open hand into the portal, and a ring of glyphs spreading from the hand that threw it."><br><b>Bolt into a portal</b><br><sub>Open the fist mid-throw</sub></td>
    <td align="center" valign="top"><img src="screenshots/rift.jpg" alt="A jagged violet cut drawn across the portal by a pointing finger, with a crackling outline of the cut spreading out from it toward the viewer."><br><b>Rift</b><br><sub>Point, one fast straight stroke</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="screenshots/bolt-shield.jpg" alt="A bolt striking the rim of a shield in a flash, with streaks of light around the hand that threw it."><br><b>Bolt off a shield</b><br><sub>A lit shield bounces it back</sub></td>
    <td align="center" valign="top"><img src="screenshots/great-seal.jpg" alt="A large many-ringed sigil held between two hands, with four small sigils on its rim."><br><b>Great Seal</b><br><sub>Two shields, brought together</sub></td>
    <td align="center" valign="top"><img src="screenshots/shockwave.jpg" alt="The Great Seal's rings and twelve-pointed web flying at the viewer, grown to fill the whole picture."><br><b>Shockwave</b><br><sub>Push the Great Seal</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="screenshots/tether.jpg" alt="A crackling strand of light stretched between two hands."><br><b>Tether</b><br><sub>Pinch with both hands</sub></td>
    <td align="center" valign="top"><img src="screenshots/whip.jpg" alt="A whip of light curling from one hand. Where its tip cracked, a burst of sparks sits inside a small ring of arcs."><br><b>Whip</b><br><sub>Let one hand go, then flick</sub></td>
    <td align="center" valign="top"><img src="screenshots/orb.jpg" alt="A ball of fire turning between two facing palms, with small arcs of lightning."><br><b>Orb</b><br><sub>Palms facing each other</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="screenshots/nova.jpg" alt="A twelve-pointed web of light coming out of a white burst toward the viewer, already as tall as the picture."><br><b>Nova</b><br><sub>Clap the orb</sub></td>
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

### Attacks come at the camera

Pulse, Shockwave, Blast, Bolt, Whip crack, Nova, the comet and Rift are aimed at whoever is watching. Rings of the spell's own sigil fly out of it toward the lens, slowly and then all at once, the way anything grows that is coming straight at you. Embers streak past, and as the first ring arrives the picture swells toward it and jolts. A bolt does this where it is thrown and again where it bursts at the edge of the picture. A Rift sends the outline of its cut. Shields, the Great Seal, a deflected or swallowed bolt, the portal and the other spells look as they did.

A pulse, from the push to the lens in under half a second:

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="screenshots/impact-1-lifts.jpg" alt="A shield with its outer ring lifted off it, half again as large as the shield."><br><sub><b>1.</b> The rim lifts off the shield</sub></td>
    <td width="25%" align="center" valign="top"><img src="screenshots/impact-2-grows.jpg" alt="The ring twice the size of the shield, with the first streaks of light leaving it."><br><sub><b>2.</b> It comes on, slowly</sub></td>
    <td width="25%" align="center" valign="top"><img src="screenshots/impact-3-fills.jpg" alt="The ring nearly three times the size of the shield, reaching the top and bottom of the picture."><br><sub><b>3.</b> Then all at once</sub></td>
    <td width="25%" align="center" valign="top"><img src="screenshots/impact-4-passes.jpg" alt="The ring larger than the picture and burning away at its edges, with streaks of light flying outward from the shield."><br><sub><b>4.</b> It burns away as it passes</sub></td>
  </tr>
</table>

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

## Sound

Every spell has a voice, and every voice is made of real recordings. The magic is drawn in sparks, so the sparks are real ones: firecrackers, fireworks and a burning fire. With them are a thunderclap and a bass drum for weight, a window breaking for the mirror, wine glasses rubbed until they sing, cymbals struck, scraped and played backwards, a gong, an anvil, a ratchet and a clock for time, a slapstick for the whip's crack, and moving air. That is the manner of the films this is modelled on. Shannon Mills, a supervising sound editor on Doctor Strange, [keeps magic on the realistic side](https://asoundeffect.com/avengers-infinity-war-sound/) and starts from recordings of real things. Nia Hansen, who worked on the magic for that film, [describes Marvel's magic](https://agentpalmer.com/podcast/sound-design-with-nia-hansen/) as dark, powerful, gritty and realistic.

Nothing is taken from the films, and the page makes no sound of its own. Each sound was cut and layered ahead of time from public-domain recordings, and the finished sounds are kept inside `index.html` as MP3: 1.6 MB of sound, which is 2 MB of the file. The page plays a one-off sound for each thing that happens, and a looping one for as long as a spell lasts, steered by the spell: a charge opens up as it gathers, and a tether's crackle tightens as it is drawn taut.

| Spell | What you hear |
|---|---|
| Shield | Sparks catch and gather as it draws itself. When it is whole there is a burst of sparks with the ring of a scraped cymbal in it, and a soft thud. While it stands, sparks crackle over a faint hum. A pulse is a rush of air going out. A fist breaks it like glass, and it is glass you hear. Lowered, the sparks die away. |
| Great Seal | A gong is struck and rings for seconds while the sparks surge. The shockwave is a thunderclap over a drum. |
| Blast, Bolt | The charge in the fist is a fire that opens up as it fills. One spark jumps when it is full. A blast is a firecracker, a blow and a rush of air. A bolt leaves with a swish, crackles as it flies, bursts at the edge of the picture, rings off a shield like an anvil, and is drawn into a portal and gone. |
| Butterflies | No blow at all: a breath of air and a great many soft wings. |
| Portal | The fingertip is a sparkler. The portal opens on a rising rush and a deep bloom. While it is open the sparks go round the ring, and the wind of another place comes through. Closing, it dies down and shuts with a thud. |
| Rift | A long scrape of metal, a groan, and fire. While it is open, a dark wind. |
| Tether, Whip | Crackle between the hands that tightens as the line is drawn taut. The whip's crack is a slapstick, the instrument an orchestra uses for exactly that. |
| Orb, Nova | Fire turning on itself, throbbing faster as it charges. The nova is the largest sound: thunder, a drum, glass, a cymbal and a gong. Thrown, the orb is fire going past. Let go, it gutters out. |
| Mirror | A window breaks, cracks run on after it, and something groans. While the room is folded there is glass settling, a crack now and then, and a glass singing faintly. |
| Time Stop | Everything that was sounding runs down, and then a gong is struck far below. Every other sound is muffled, as if heard through a wall. While time stands still there is a low singing drone and a slow clock. The dial has a ratchet, a real one: a tooth for every quarter second, a shade lower the further back it goes. Winding back begins with breaking glass played backwards. Let go, time comes back in a rush. |
| Attacks at the camera | A rush that swells as the rings come on, and a blow as they arrive. Under a time stop the blow waits with them. |

A sound sits between the speakers where its spell is in the picture, and rings in a hall. Clips made with **Record** carry the sound.

`CFG.sound` holds the settings: `volume`, a row for each one-off sound in `mix` (how loud, and how much of the hall; take a row out and that sound is silent) and a level for each lasting sound in `bed`. Those three can be changed in the console while the page runs.

### Where the recordings come from

All of them are in the public domain (CC0). None asks for credit. They are listed because they deserve it.

- [VCSL](https://github.com/sgossner/VCSL), the Versilian Community Sample Library: wine glasses, suspended and crash cymbals (struck, scraped, rolled and played backwards), a gong, an anvil, a bowed brake drum, a bass drum, a ratchet, a slapstick and a didgeridoo.
- The samples that come with [Sonic Pi](https://github.com/sonic-pi-net/sonic-pi): moving air (`ambi_dark_woosh`, `ambi_swoosh`, `misc_cineboom`), steam (`ambi_sauna`), rubbed glass (`ambi_glass_rub`) and a hum (`ambi_haunted_hum`). These came to Sonic Pi from Freesound; the air and the hum may be designed sounds, not raw recordings.
- Recordings that their makers gave to the public domain on Freesound, taken as the five-second clips of them in the [ESC-50](https://github.com/karolpiczak/ESC-50) dataset. The dataset as a whole is CC BY-NC; its license file lists each of these sources as CC0. They are [Foc.WAV](https://freesound.org/people/Everard/sounds/17808/) by Everard (a fire), [Window breaking.MP3](https://freesound.org/people/m1a2t3z4/sounds/112213/) by m1a2t3z4 (a window breaking), [Fireworks - explode and fizz.wav](https://freesound.org/people/soundmary/sounds/117615/) by soundmary (fireworks), [027.wav](https://freesound.org/people/gevaroy/sounds/173618/) by gevaroy (glass), [Ticking.aif](https://freesound.org/people/timgormly/sounds/142593/) by timgormly (a clock), [crackling_fire_021012.wav](https://freesound.org/people/sagetyrtle/sounds/145774/) by sagetyrtle (a crackling fire), [fire burning.mp3](https://freesound.org/people/SoundCollectah/sounds/158476/) by SoundCollectah (a fire burning), [TicTac of a wall clock](https://freesound.org/people/felix.blume/sounds/170377/) by felix.blume (a wall clock), [glass-shattering_03.ogg](https://freesound.org/people/C_Rogers/sounds/203373/) by C_Rogers (glass shattering), [Fire Crackling 01.mp3](https://freesound.org/people/kingsrow/sounds/182369/) by kingsrow (a fire crackling), [Breaking Glass](https://freesound.org/people/ngruber/sounds/204777/) by ngruber (breaking glass), [Lightening.wav](https://freesound.org/people/chrscrwfrd18/sounds/156999/) by chrscrwfrd18 (thunder) and [Fireworks July 4, 2012](https://freesound.org/people/daveincamas/sounds/160614/) by daveincamas (fireworks).

## Keys and options

| Key | Action |
|---|---|
| B | Spellbook |
| D | Tracking overlay: skeleton, pose, finger curl, hand roll, which spell holds each hand, frame rate |
| C | Cycle the color theme (Amber, Emerald, Arcane, Frost) |
| M | Sound off and on |
| F | Fullscreen |
| 1 2 3 4 5 6 7 | Demo only: steer a hand with the pointer as palm, point, pinch, fist, horns (index and little finger), cup (palm turned inward), two fingers |
| 0, T, Q / E / wheel | Demo only: back to the self-running demo, add the second hand, turn the hand |

The four themes, on the same blast:

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="screenshots/theme-amber.jpg" alt="A blast in the amber theme: a ring of glyphs and a star inside a toothed ring."><br><sub><b>Amber</b></sub></td>
    <td width="25%" align="center" valign="top"><img src="screenshots/theme-emerald.jpg" alt="The same blast in the green Emerald theme."><br><sub><b>Emerald</b></sub></td>
    <td width="25%" align="center" valign="top"><img src="screenshots/theme-arcane.jpg" alt="The same blast in the violet Arcane theme."><br><sub><b>Arcane</b></sub></td>
    <td width="25%" align="center" valign="top"><img src="screenshots/theme-frost.jpg" alt="The same blast in the ice-blue Frost theme."><br><sub><b>Frost</b></sub></td>
  </tr>
</table>

URL parameters: `?theme=0..3`, `?scene=0..2` (first portal destination), `?delegate=CPU` (if GPU tracking misbehaves), `?ldr` (force 8-bit render targets), `?nohist` (run without the stored camera frames the time spell uses), `?bg=bright` (preview the demo in a bright room), `?mute` (start with the sound off).

Every threshold and look constant is in `CFG` at the top of the script. In the browser console, `sigil.CFG` is live and `sigil.casts` lists what has been cast.

## How it works

- **Effects are drawn by shaders at runtime.** Sigils are signed-distance line art in layers at different depths, so they show parallax as the hand tilts. Sparks are stateless GPU particles. Portal destinations, the orb, the mirror shards and the rift are procedural too.
- **Light is rendered on its own, then composited.** Effects go to a float buffer with a multi-level bloom. The camera image is exposed down using its own average brightness, so effects hold up in a bright room, and the glow relights dark areas.
- **Effects ride the hand on filters and springs.** Landmarks pass through a 1-euro filter, poses need a short hold with hysteresis, and hands keep their identity by continuity, with a velocity prediction so a fast throw is not taken for a second hand.
- **Spells arbitrate.** Two-hand spells claim their hands each frame, so a fist that is folding the mirror or closing a portal does not also charge a blast.
- **Magic runs on its own clock.** Sparks, butterflies, embers, shock rings and sigil motion are functions of a clock that the time spell can stop and run backwards, which is why they hang and then retrace their paths. The last four seconds of camera frames are kept in a small texture array for the picture to wind back through.
- **Each stage has a fallback.** 8-bit targets when float ones are missing, CPU tracking when GPU tracking fails, a second CDN, a held picture when the frame history cannot be allocated, lower resolution on slow machines, and the demo when there is no camera. One failed frame clears the spells and carries on instead of stopping the page.
- **Attacks have depth.** A ring thrown at the camera is an ordinary sigil layer whose radius is its starting size divided by a depth that runs from 1 to nearly 0, so it grows slowly and then very fast, and its strokes thicken with it. The embers are stateless particles with a depth of their own: where they are in the picture, and how large, are both divided by it. The jolt is a bulge in the distortion field the shock rings already use, plus the shake that was already there. The compositor did not change, and all of it runs on the magic clock, so a time stop hangs the rings in the air and a rewind draws them back in.
- **Sound is recordings, and follows the spells.** The finished sounds were layered ahead of time from public-domain recordings and are decoded as the page settles, a few at a time. A one-off sound is played once, never at quite the same speed twice, so nothing repeats exactly. A lasting sound is a loop, closed on itself by a crossfade when it is decoded, and steered every frame by the spell it belongs to. Everything rings in one hall, made of decaying noise when the sound starts, and goes through a limiter. The sound is one self-contained block that the rest of the page reaches through three marked calls; it reads the spells' state and never changes it, and rolls its own dice, so the picture is the same with it as without it.
- **A spell can be one block.** Butterflies and the attack effect are the pattern for adding something without touching the rest: one block of the script holds its settings (`CFG.flutter`, `CFG.impact`), shader, buffer and state, and the rest of the page reaches it through a few calls. For the attack effect those are `step`, `draw` and `clear`, and one `impact.hit(...)` where each attack is cast. Each attack has a row in `CFG.impact.spells`; take a row out and that attack is as it was. The sound is a block of the same kind. The page reaches it through `cast`, `step` and `clear`. It reads the spells' state and never changes it, and it rolls its own dice, so the picture is the same with it or without it. Without Web Audio, or if anything in it fails, it switches itself off and the page carries on in silence.

The only external dependency is the hand tracker (`@mediapipe/tasks-vision` 1.2.3, Apache-2.0), loaded on demand. Place `hand_landmarker.task` next to `index.html` to skip the model download.

## Privacy

Video is processed in the page; nothing in this file uploads it. The page never asks for the microphone: the sound on a recorded clip is the page's own.

The page carries a network policy (a `Content-Security-Policy` line in the `<head>`) that lets its scripts connect only to the page's own origin and to the three hosts the tracker is downloaded from: `cdn.jsdelivr.net`, `unpkg.com` and `storage.googleapis.com`.

One thing it blocks is deliberate. About a minute after a tracker starts, and then at intervals, the MediaPipe library tries to post usage statistics to `odml.pa.googleapis.com`. In a test without the policy the first post was 141 bytes. Reading the library's code, it holds the task type, running mode, library version, operating-system family and timing counters, and no images. The library has no documented switch for it, so the policy makes the browser refuse the request; the console shows one "Refused to connect" message when that happens. To allow the reports, delete the policy line.

If you add code that talks to another host, add that host to the same line.

Tested in headless Chrome with the policy in place: the tracker loads and tracks from either CDN, with the page served from localhost and opened as a local file, and the report is refused.

## Status

- Every spell and combo above has been run with a jointed model hand that feeds the same gesture code the camera does, stepped frame by frame in headless Chrome with software rendering. Most are in the self-running demo. The comet throw, a bolt thrown in stopped time, closing a portal with a fist, the whip going back to a tether, a tether from pinches made with curled fingers, butterflies under a time stop, a bolt bursting at the edge of the picture, and a blast under a time stop were run from scripted scenarios, and the bounce off the Great Seal with a bolt the test put in flight.
- The real MediaPipe tracker has driven Shield, the Great Seal (fuse, shockwave, shatter) and Time Stop with rewind, against a drawn hand. The drawn hand's fist, pinch, pointing and edge-on poses are not detected reliably.
- The pinch the tether goes by was tuned on photos of real hands, run through the real tracker: the 2,062 photos of the Sign Language Digits Dataset, and the sample images and two test videos from Google's MediaPipe repositories. None of these are in this repository.
  - A pinch with the other fingers open is now recognized in 97% of its photos (84% passed the old threshold), and one with the other fingers curled in 79% (2% before).
  - Of 1,321 hands doing something else, one was taken for a pinch. No other pose label changed in any photo, and on both videos every frame reads as it did before.
  - With pairs of the pinch photos moved about in front of the tracker, the tether formed for 8 of 8 open-finger pairs (6 of 8 before) and 6 of 8 curled-finger pairs (none before), and for none of 16 pairs of relaxed hands and thumbs-up.
  - A real fist followed by a real two-finger hand gave Butterflies 6 times out of 6, and followed by an open hand it still gave a Blast, 3 out of 3.
- The page has been tried with a live webcam, which is where the weak tether showed up. The changes made for it have been checked against those photos and videos only, not yet live, so thresholds may still need tuning. The tracking overlay shows the numbers to tune from; for a pinch they are on the line that starts `grip:`.
- The way attacks come at the camera was checked against the version before it, with the demo's random numbers seeded the same in both. It has not been tried with a live webcam.
  - The demo casts the same spells at the same moments: three seeds over 68 seconds each, once more at phone size, through the first two attacks under each fallback, and in eight scripted scenarios.
  - 17 frames with no attack in flight are the same pixel for pixel. Among them are a shield, the Great Seal, the portal, the tether, the orb, the mirror, a time stop, a rewind and the butterflies. 4 frames taken during attacks differ, as they should.
  - With every row taken out of `CFG.impact.spells`, 14 frames taken in the middle of attacks and of a bolt bouncing off a shield are the same pixel for pixel too.
  - A blast followed a moment later by a time stop hung in the air, went back into the hand as time was wound back, and went off again when time was let go.
  - With the ember shader broken on purpose, the page carried on with the rings and the jolt, and without embers.
- Frame rate on real hardware has not been measured. In software rendering the slowest frame of a Shockwave took 1.45 times as long as it did before attacks came at the camera, of a Pulse 1.2 times and of a Nova 1.1 times, each for about a third of a second. On a machine that has already had to lower its quality, an attack throws fewer rings.
- The sound is made of real recordings, but they were chosen and layered where nothing could be listened to. It has been checked by measurement and by a sound-recognition model, not by ear, so its balance and its taste may want tuning by ear. `CFG.sound` holds the levels.
  - A pretrained sound-recognition model (CED-mini, trained on AudioSet) stood in for ears. In the version before this one, which was synthesised, it heard pouring water in the shield and a synthesiser throughout, and a listener had said the same. In this version it hears crackle, fireworks and fire in the sparks, glass in the mirror, a gong in the seal and the time stop, and an explosion in the nova. Across the 37 one-off sounds as the page plays them, the most it gives any water label is 1%, and the median for synthesiser and electronic-music labels is 0%.
  - Each of the 37 one-off sounds, the whole demo and eight scripted scenarios were rendered to a file by the page's own code. Nothing clips. The demo peaks at -0.5 dBFS and averages -17 LUFS. At their loudest moment the one-off sounds run from -28 to -10 LUFS, apart from the clock's tick and the ratchet's tooth, which are quieter still. The 13 lasting sounds sit between -32 and -24.
  - Every sound is reached by the page's own logic. The demo plays 33 of the 37, and the scenarios play the other four: a shield lowered, a comet, a tether let go and an orb let go.
  - The picture is the same with the sound as without it. Against the version before any sound, with the demo's random numbers seeded the same in both, the demo casts the same spells at the same moments (three seeds over 68 seconds each, and once more at 960 by 540), and so do the eight scenarios. 55 frames are the same pixel for pixel: 21 with the sound idle, 21 with it running, and 13 with it made to fail part of the way through. And all 2,040 frames of the demo at 960 by 540 are the same, file for file, as they were before the recordings went in.
  - In headless Chrome with a real audio context, there is no sound before the first click or key, or while the start card is up. The recordings are decoded as the page settles: over three runs in software rendering they were all there 2.1 to 2.3 seconds after the page opened. `M`, the **Sound** button and `?mute` do what they say, and with the sound off the audio is put to rest. Over the whole demo the sound took 0.04 ms of a frame on average, and 4 ms in its worst frame. A clip made with **Record** has a sound track.
  - With Web Audio taken away, the **Sound** button is hidden and the page runs as before. With the audio made impossible to set up, and again with it made to break some seconds in, the page logged one warning, hid the button and carried on.
  - Not tried: speakers or headphones, Safari, Firefox, a phone, and a live webcam. The sounds are MP3, which every current browser decodes.
