# Final Project - Interactive Affirmations Mirror

**Group Members** - Alina Patel (ap2599), Pallavi Srinivas (ps2269), Abiola Bolaji, (ab3394), Pallavi Khanna (pk633)

## Overview

We created a smart mirror that encourages users to practice self-care through three modes: Confident, Calm, and Stretch. In the ‘Confident’ mode, the mirror presents users with affirmations to recite out loud, advancing to the next affirmation only after the user repeats the current one. The ‘Calm’ mode guides users through box breathing exercises, while the ‘Stretch’ mode provides guided stretches.

Users can access these modes by performing different hand gestures in front of the mirror’s camera. To make the interactions more intuitive, we incorporated LED lights around the mirror’s frame to provide visual feedback. These lights flash or change colors in response to the user's gestures, indicating that the mirror has recognized their input and is transitioning to the next screen.

## Ideation

Prior to building anything or starting the design process, our first step was to identify the interactive device that we wanted to build. We came up with two potential options one was a smart mirror that provided users with affirmations and the other was an interactive coffee table:

**Interactive Coffee Table:** Coffee table with interactive features that promote socialization and community within large groups of people in a party setting

- **Problem:** Cliques form easily in party settings, with people gravitating towards those they may be familiar with and not expanding their circles and meeting new people
- **Approach:** Games prove to be fool proof way to foster connection and community between people and promote comfortability
- **Idea:** Coffee table that has games to bring in groups of people (who are using the table)

**Interactive Affirmations Mirror:**

- A smart mirror that has two modes: confident and calm.
- Interface: water lilies floating by the bottom of the mirror (tabletop arch mirror) that either begin to bloom (open) as the user moves through the interaction, or closes. There would be an LED outline on the outside of the mirror that gradually glows brighter or darker/into a different color depending on the mode.
  - **Mode 1: Confident**
    - The mirror displays one affirmation at a time and invites the user to say it aloud twice. Voice detection could register each repetition, with a touch or button option if voice sensing is unreliable.
    - As the user completes about 5–7 affirmations, the water lilies gradually open and the mirror’s warm pink or golden outline grows brighter.
    - At the end, the pond reaches its fullest bloom and the mirror gives a brief, encouraging message.
  - **Mode 2: Calm**
    - The mirror guides the user through a few slow breathing cycles, with a simple cue for when to inhale, hold, and exhale.
    - The user follows the cues at their own pace. As the session continues, the outline light gradually softens and dims from blueish-purple lights to no light, while the pond becomes still and the lilies gently close.
    - The scene can shift toward a quieter, nighttime look, with subtle stars or fireflies, then end with a gentle prompt to wind down or return to their day.

<img src="../imgs/concept_confident.jpg" width="300">
<img src="../imgs/concept_calm.jpg" width="300">

After doing some research for both of these devices and concepts, we decided to go with the interactive affirmations mirror because the scope of this concept was more defined and it focused on one theme versus the interactive coffee table as it had multiple use cases. Given the time and resources we had, we decided that the interactive affirmations mirror was more feasible.

## Plan

In order to understand how to create the mirror and ensure that we built the final product by the deadline, we created a plan which states our timeline, how we plan to build the mirror, the materials needed, and a fall-back plan.

### If there is a team, who is on the team, what each person will work on.

- **Pallavi Khanna** - Hardware (building the mirror), helping out with storyboarding and UI and animations
- **Pallavi Srinivas** - storyboarding/UI design, visuals/animations using p5.js (generative art pieces as animations on interactive mirror), hardware
- **Alina Patel** - experience design, visuals/animations, hardware support
- **Abiola Bolaji** - hardware and physical engineering

### What is the big idea?

A smart mirror that has two modes: confident and calm.

Interface: water lilies floating by the bottom of the mirror (tabletop arch mirror) that either begin to bloom (open) as the user moves through the interaction, or closes. There would be an LED outline on the outside of the mirror that gradually glows brighter or darker/into a different color depending on the mode.

### 4. What is the project timeline?

| Task | Date |
| --- | --- |
| Experience Design/Visuals | November 30th |
| Hardware | December 5th |
| Iterative Testing | December 5th-10th |

### 5. What are the parts you need to acquire?

Two Way Mirror ~ https://www.amazon.com/gp/product/B01CZ35XWY/ref=o...

**Mirror and display:**

- 18 × 24-inch two-way mirror acrylic
- HDMI monitor - the 12 × 20-inch one may work; need to confirm its outer dimensions and that it fits behind the arch
- Micro-HDMI-to-HDMI cable - connects the Raspberry Pi 5 to the monitor

**Electronics and interaction:**

- Raspberry Pi 5
- MicroSD card, 32 GB or larger
- USB-C power supply for the Pi - Pi’s power separate from its HDMI connection
- About 2.5 meters of 5V addressable RGB LED strip, ideally around 30 LEDs per meter, to allow room to route it around the arch

### 6. What is your fall-back plan?

Interactive coffee table with a concrete musical interaction (streaming/music reactive LEDs/music visualizer)

Visualizer: https://editor.p5js.org/pallvisrinivas/sketches/MJa5ypkMr

## Design Process

### 1. Storyboarding

We created interaction storyboards to map out the user experience for each of the mirror's three modes. These helped us visualize how users would select a mode through hand gestures, interact with the on-screen instructions, and receive feedback through the animations and LED lights.

<img src="../imgs/storyboard_confident.jpg" width="600">
<img src="../imgs/storyboard_calm.jpg" width="600">
<img src="../imgs/storyboard_stretch.jpg" width="600">

### 2. Creating the Visuals

We agreed upon the visuals after discussing and hashing out the storyboard and knew that we were going for calming visuals that supported the feeling of guided meditation and self-help. Instead of creating key-frame animations for every possible state, we recognized that utilizing generative art would be the best way to develop interactive animation visuals that responded to a variety of different types of input.

As a team, we decided to utilize p5.js, a web-based generative art platform that enables us to make designs that are responsive to various different types of input. We leveraged Claude Code to help generate code to make our visualizations. The initial component we designed were the lotus visuals, as we wanted them to open and close when prompted. The lighting and colors used to depict the lotuses during different times of day and modes smoothly changed as the user went between modes. While the lotus visualization was perfected, the visualizations didn’t yet include the different modes that we aimed to include, notably Confident, Calm, Stretch.

<img src="../imgs/lotus_visuals.jpg" width="600">

We added modes for Confident and Calm to induce the user to repeat positive affirmations and practice mindful breathing. In the Confident mode, the mic on the device picks up on the audio the user is saying and checks if it matches the affirmation on the screen, only then does the next affirmation appear.

Upon testing on the Pi and playing the visualizer on the monitor, we realized that we needed to rotate the visualization by 90 degrees to fill the entire screen; we tried altering the setting, but we found this method to be the easiest and most intuitive. We also tested by putting the mirror in front of it to get a feel for what the overall device looked and felt like from a user's perspective.

<img src="../imgs/first_mirror_test.jpg" width="500">

We noticed that although the visualizations looked nice on a normal computer screen and the monitor, it was far too dull to easily be seen through the two-way mirror. To improve this, we enhanced the colors in the visualization to make them even brighter and vibrant, as this will inevitably become duller once we construct the frame and add our two way mirror again.

<img src="../imgs/brighter_visuals.jpg" width="500">

### 3. Making the Pi Interactive

A p5 sketch in a browser can't read a camera gesture, use GPIO buttons, drive an LED strip, or recognize speech offline. The browser's speech API needs Google's cloud service and doesn't work inside the Pi's kiosk browser. To connect the sketch to the hardware, we run it inside [MagicMirror² v2.38](https://github.com/MagicMirrorOrg/MagicMirror) with a custom module, [`MMM-LilyMirror`](MagicMirror/modules/MMM-LilyMirror/), that links it to the Pi's sensors and lights.

#### The interaction flow

```
           thumbs up                         fist / thumbs up / open palm
  IDLE  ─────────────►  MENU  ─────────────────────────────────────────►  CONFIDENT / CALM / STRETCH
  affirmation every     "How do you want to feel?"                        │
  15 s, LEDs cycle      back to IDLE after 60 s with no input            │ thumbs down
     ▲                     ▲                                              │
     │                     └──────────────────────────────────────────────┘
     └──────────── "Carry this with you today" / "Well done" ────────────┘
```

| Mode | Gesture | What happens |
| :--- | :--- | :--- |
| **Confident** | ✊ Fist | Five affirmations ("I am loved", "I am successful", "I am intelligent", "I am capable", "I am strong") appear one at a time. When the mirror hears the last word, the LEDs blink, the lilies open a little more, and the lights move from pink to gold. It ends with "Carry this with you today". |
| **Calm** | 👍 Thumbs up | Five rounds of breathing (inhale 4 s, hold 4 s, exhale 5 s) with a circle that grows and shrinks. The scene switches to night, the lilies close a little after each round, and the periwinkle lights dim. Soft music fades in. |
| **Stretch** | ✋ Open palm | Four stretches (neck left, neck right, overhead reach, chest opener). Each has 5 s to get into position and a 30 s hold with a countdown ring, while the LEDs fill up both sides of the frame. |

A 👎 thumbs down leaves any mode and returns to the menu.

| Input | Detected by | Meaning |
| :--- | :--- | :--- |
| 👍 Thumbs up | Camera (MediaPipe hands) | Button **A**: wake, choose Calm, next |
| 👎 Thumbs down | Camera | Button **B**: back / exit |
| ✋ Open palm | Camera | Button **C**: choose Stretch |
| ✊ Fist | Camera | Button **D**: choose Confident |
| Saying the affirmation | Webcam microphone (offline speech) | Moves to the next affirmation in Confident |
| Push buttons | GPIO17 / GPIO27 | Buttons A / B (backup) |
| Keyboard `A` `B` `C` `D` | Keyboard | Testing without hardware |

#### System architecture

```
 INPUT                         COMPUTATION (Raspberry Pi 5)                              OUTPUT
 ─────                         ───────────────────────────                               ──────
                       ┌───────────────────── MagicMirror² (Electron) ─────────────────────┐
                       │                                                                    │
                       │  MMM-LilyMirror.js (browser side)                                  │
                       │    └─ iframe: sketch/index.html                                    │
                       │         ├─ mirror-bridge.js  (stands in for the Web Speech API)    │   HDMI ──► monitor behind
                       │         └─ sketch.js         (p5.js lilies, flow, getLedState())   │──────────► two-way acrylic
                       │                    ▲ pressA/B/C/D()        │ LED colour (every 50 ms)
                       │                    │ transcripts           ▼                        │
                       │  node_helper.js (Node side): starts the 3 Python helpers and       │
                       │  passes JSON lines between them and the sketch                     │
                       └─────────▲────────────────────▲──────────────────────┬─────────────┘
                                 │                    │                      │
 USB webcam ──► gesture_listener.py         voice_listener.py ◄── webcam mic │ {"cmd":"led",...}
                (MediaPipe hands,           (sherpa-onnx streaming            ▼
                 Lab 5 venv)                 Zipformer, Lab 3 venv)    mirror_hw.py ──► GPIO2 ──► WS2812 LED strip
                                                                       (gpiozero + Pi 5     (300 LEDs, 5 V 5 A supply)
 Push buttons ──► GPIO17 / GPIO27 ──────────────────────────────────►   NeoPixel driver)
                                                                       screen_brightness.py ──► monitor brightness (DDC/CI)
```

**Messages (JSON lines over stdin/stdout)**

| From → To | Message |
| :--- | :--- |
| Python → mirror | `{"type":"button","button":"A"}` |
| Python → mirror | `{"type":"transcript","text":"I am loved"}` |
| Python → mirror | `{"type":"status","message":"..."}` |
| Mirror → `mirror_hw.py` | `{"cmd":"led","color":[255,50,150],"brightness":0.8,"fill":0.4,"from":"both"}` |
| Mirror → `voice_listener.py` | `{"cmd":"listen","on":true}` (the mic only listens while an affirmation is on screen) |

**Where computation happens, and why.** Everything runs on the Pi. The sketch decides *what counts*: for example, the list of accepted words for each affirmation is in `sketch.js`. The Python helpers only report what they see and hear. This kept the visuals and the hardware separate, so the team could keep changing the experience in the p5 web editor and pull it onto the Pi with one script (`update-sketch.sh`) without touching the hardware code. The visualizer stays as it is in the p5 editor: `mirror-bridge.js` loads before it and puts the Pi's offline speech recognizer in place of the browser's.

#### Code

All of the code is in [`MagicMirror/`](MagicMirror/).

| File | What it does |
| :--- | :--- |
| [`config/config.js`](MagicMirror/config/config.js) | Loads MMM-LilyMirror full screen and sets the pins, LED count, brightness, microphone, and Python environments |
| [`MMM-LilyMirror.js`](MagicMirror/modules/MMM-LilyMirror/MMM-LilyMirror.js) | Shows the sketch in a full-screen iframe, sends buttons, gestures, and transcripts to it, and reads `getLedState()` every 50 ms |
| [`node_helper.js`](MagicMirror/modules/MMM-LilyMirror/node_helper.js) | Starts the Python helpers, passes JSON lines back and forth, restarts a helper if it crashes (up to 5 times), and sets the monitor brightness at start-up |
| [`sketch/sketch.js`](MagicMirror/modules/MMM-LilyMirror/sketch/sketch.js) | The p5.js visualizer: water, lilies, text, the Idle → Menu → Confident/Calm/Stretch flow, LED colours, and music. Every setting is in `CONFIG` at the top |
| [`sketch/mirror-bridge.js`](MagicMirror/modules/MMM-LilyMirror/sketch/mirror-bridge.js) | Stands in for the browser's `SpeechRecognition` (which needs Google's cloud and doesn't work in Electron) and passes on transcripts from the Pi's offline recognizer, so `sketch.js` runs unchanged |
| [`hardware/gesture_listener.py`](MagicMirror/modules/MMM-LilyMirror/hardware/gesture_listener.py) | Turns MediaPipe hand landmarks into thumbs up / down / open palm / fist. A gesture has to be held for 0.5 s, followed by a 1.5 s cooldown |
| [`hardware/voice_listener.py`](MagicMirror/modules/MMM-LilyMirror/hardware/voice_listener.py) | Offline speech. Default: a sherpa-onnx streaming Zipformer that reacts about 0.3 s after the last word. Alternative: Silero VAD + faster-whisper `tiny.en` (about 1.4 s) |
| [`hardware/mirror_hw.py`](MagicMirror/modules/MMM-LilyMirror/hardware/mirror_hw.py) | GPIO buttons (gpiozero) and the LED strip (Pi 5 NeoPixel driver, or `pi5neo` over SPI) |
| [`hardware/screen_brightness.py`](MagicMirror/modules/MMM-LilyMirror/hardware/screen_brightness.py) | Turns the monitor's own brightness up to the maximum over HDMI (DDC/CI), so the picture shows through the acrylic |
| [`hardware/led_test.py`](MagicMirror/modules/MMM-LilyMirror/hardware/led_test.py), [`led_count.py`](MagicMirror/modules/MMM-LilyMirror/hardware/led_count.py) | Test the LED strip and count its LEDs |
| [`hardware/get_models.sh`](MagicMirror/modules/MMM-LilyMirror/hardware/get_models.sh) | Downloads the streaming speech model (not stored in git) |
| [`update-sketch.sh`](MagicMirror/modules/MMM-LilyMirror/update-sketch.sh) | Pulls the latest `sketch.js` from the team's p5 web editor sketch |

**Gesture detection.** MediaPipe returns 21 landmarks for each hand.
- *Thumbs up/down:* the four fingers must be curled (each fingertip closer to the wrist than its middle joint), and the thumb must be stretched out and point mostly straight up or down, past every other landmark.
- *Open palm:* all four fingers are straight and pointing up, with the thumb out to the side.
- *Fist:* every finger is curled and the thumb is tucked against them.

```python
# hardware/gesture_listener.py
vertical = dy / (math.hypot(dx, dy) + 1e-6)          # thumb direction, -1 = straight up
if vertical < -0.7 and lm[tip][1] < min(others) - margin:
    return "up"
if vertical > 0.7 and lm[tip][1] > max(others) + margin:
    return "down"
```

**Voice.** The microphone only listens while an affirmation is on screen. Partial transcripts are sent while the person is still speaking, and the sketch checks them against that affirmation's `accept` list. For "I am loved", hearing `loved`, `love`, or `loves` counts.

```js
// sketch/sketch.js
{ text: 'I am loved',       accept: ['loved', 'love', 'loves'] },
{ text: 'I am successful',  accept: ['successful', 'success', 'successfully'] },
```

**LEDs.** The sketch's `getLedState()` returns a colour, a brightness, and, during countdowns, a `fill` value (how much of the strip is lit). MMM-LilyMirror reads it every 50 ms and sends it to `mirror_hw.py` only when it changes.

| State | LED behaviour |
| :--- | :--- |
| Idle / menu | Slow fade through blue → white → pink → purple |
| Confident | Pink, moving to gold as affirmations are completed. Blinks 3 times after each one |
| Calm | Periwinkle, dimming after each breathing round. The strip fills up both sides of the frame during each phase |
| Stretch | Soft periwinkle that brightens as you go. The strip fills up during each 30 s hold |

#### Wiring

| From | To |
| :--- | :--- |
| Button A | GPIO17 (physical pin 11) and GND |
| Button B | GPIO27 (physical pin 13) and GND |
| LED strip DIN | GPIO2 (physical pin 3) |
| LED strip 5 V / GND | 5 V 5 A supply |
| Supply GND | Pi GND (shared ground) |
| Monitor | Pi micro-HDMI |
| Webcam (camera + mic) | Pi USB |

LED brightness is capped at `0.175` in `config.js`. A full 300-LED strip at full white would draw far more than the 5 A supply can give. About 0.35 is the safe maximum for that supply, and we use half of it.


### 4. Creating the Mirror Frame

As we were unable to find a frame without a glass pane that would hold the monitor as well as the mirror adequately, we decided to build the frame of the mirror. Our first step was to identify the different pieces we needed. To do that, we made a blueprint of how we wanted the frame to look like along with the dimensions of different pieces we needed.

<img src="../imgs/frame_blueprint.jpg" width="500">

This image demonstrated how we wanted the mirror to be built. Our goal was to make the mirror resemble a vanity mirror and also be able to hide the monitor. In order to build the frame, we decided to use plywood and screws to hold different parts of the frame together.

<img src="../imgs/frame_measurements.jpg" width="500">

To create the frame, we measured the monitor and the mirror which helped us determine the different pieces of wood we needed as shown above in the picture. This included pieces to create the edges of the mirror, hide the monitor, and hold the monitor in place.

For the edges of the mirror, we cut the plywood into four skinny trapezoids so they would fit and not overlap when we assembled the frame. The dimensions were:

- 20 x 2 inches for the height
- 26 x 2 inches for the width

To build the part that would hide the monitor, we cut the wood into four rectangles that had dimensions of:

- 19 x 2.5 inches for the height
- 24 x 2.5 inches for the width

Lastly, we cut three pieces of plywood to help hold the monitor in place behind the mirror. Their dimensions were 19 x 1 inches.

Once we cut all these pieces of wood we started to put the frame together.

<img src="../imgs/frame_assembly.jpg" width="400">
<img src="../imgs/frame_box.jpg" width="400">

Since the three pieces we cut to hold the monitor ended up being too long, we found a metal piece which allowed us to attach the monitor to one of the three pieces which we attached to the frame.

<img src="../imgs/frame_monitor_1.jpg" width="400">
<img src="../imgs/frame_monitor_2.jpg" width="400">

Once we built the frame, this is what the mirror looked like.

<img src="../imgs/frame_done.jpg" width="500">

As a final touch, we also added LEDs. As stated above, the LEDs helped communicate to the user that the system received the user’s input. It also provided additional cues such as a progress bar for the stretching and guided breathing countdown.

<img src="../imgs/final_leds.jpg" width="500">

After putting everything together including the pi and visualizer, this was what the final product looked like.

<img src="../imgs/final_mirror.jpg" width="500">

