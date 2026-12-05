# XIAO147 Dev Simulator

A browser-based, code-running simulator for the Seeed Studio XIAO 1.47" IPS Touch
Display (ESP32-S3 Plus), for developing Arduino-style sketches without the hardware.

**Live site:** https://asherao.github.io/XIAO147-DevSim/

Open `index.html` (or the live site) in Chrome/Edge — no install, no build step.
The whole simulator is that one file.

## What it does

- Code editor with line numbers; **Build & Run** compiles the sketch in the page
  and runs it on the simulated device. Build errors report line numbers and never
  replace the currently running sketch.
- Simulated device: 320×172 landscape display (172×320 in portrait mode),
  JD9853A panel behaviour, RGB565 framebuffer, capacitive touch (tap / drag /
  swipe / hold), B1 (D19) and B2 (D15) buttons, Power and Reset.
- Zoom selector 0.5x–3.0x, rotation toggle, screenshot button (true 320×172 PNG),
  perf overlay (FPS, loop time, draw calls), and a changed-pixel overlay that
  highlights which pixels each frame repainted.
- Controls: battery slider plus a battery model (charging toggle, drain rates,
  power-off at 0%), IMU tilt sliders and a press-and-drag tilt orb, brightness,
  a writable virtual SD card, and input recording & replay.
- Sketch files: Download .ino, Open .ino, and a named sketch library
  (library saves last for the browser session only).
- Five editable examples: Hello XIAO, Touch Paint, Dashboard, Hold & Buttons,
  and Music Player.

## Music Player example and the extended HAL

The Music Player example is a complete simulated media-player app: a
now-playing screen (song, album, artist, progress), swipe left for next track,
swipe right for previous track (or restart if more than 3 seconds in), a long
hold to play/pause, and settings on B1 that slide up from below. Each setting
— BT connect, brightness, time till sleep, swipe gate, time to pause, and
hold-to-flip — has its own page; swipe up/down moves between pages, and every
transition is animated, including song changes, where the new track's info
slides in from the side. Every setting takes real effect in the sim.

It runs on HAL extensions added for it, all documented in the page's HAL
Reference panel:

- Touch events: tap / release, touch start and delta, held time, a long-press
  call with a sketch-chosen threshold, and a configurable swipe gate
  (`setSwipeGate`, default 24px / 800ms — unchanged for existing sketches).
- Brightness and power: `setBrightness(1–100)`, display blank / wake, and a
  sleep timeout enforced by the host (the panel blanks after inactivity and
  wakes on touch or button).
- Simulated Bluetooth: pairing calls plus a virtual phone in the Controls
  panel that can pair only during the 30-second advertising window.
- Simulated media: a host playlist with play / pause / next / previous /
  restart / seek, track title / artist / album, and a position that advances
  while playing. No real audio is decoded and no real Bluetooth radio exists —
  both are labelled simulated in the UI and the HAL Reference.

## The sim build is not the Arduino build

The in-browser compiler interprets a documented Arduino-like subset against a
sim HAL (display drawing, Serial, touch, buttons, battery, IMU, SD listing/reads,
plus the simulated Bluetooth and media layers above).
It is the fastest way to develop UI, navigation, state machines and file handling,
but a sketch building here does **not** prove it builds with the Arduino IDE /
Espressif core for the real board, and it does not model WiFi, real BLE,
PDM mic, I2S audio, SD writes from the sketch, real SPI timing, or power
consumption. Verify those on hardware. The page's HAL Reference panel lists
exactly what is supported.

## Test status

Verified with automated harnesses driving the page's real script: 25/25
checks passed — all five examples build and run, and the Music Player checks
cover the song-change slide animation, all six settings pages opening with
their own content, brightness / sleep / swipe-gate / time-to-pause values
changing from their pages, hold-to-flip, settings closing, and hold-to-pause
on the main page. A separate rotation suite passes 120/120 checks across all
four panel rotations on both screen orientations (picture, touch mapping,
and replay agreement) — it caught a real bug where rotation 3 on the
landscape screen rendered sideways instead of flipped, now fixed.
Not verified live: the file-picker paths (Open .ino, SD upload) and the
animations' smoothness (verified by code and offset sampling, not by eye).
This is a simulator — there is no hardware test status to report.

## Flashing real hardware

Not done by this page. Compile the sketch with the Arduino IDE / arduino-cli for
the XIAO ESP32-S3 Plus, then flash the resulting .bin over USB (for example with
esptool-js / ESP Web Tools in Chrome/Edge) or through your launcher's SD/web
upload flow.

## Credits

Designed with an AI assistant (Muse) from the author's specs and test reports,
directed by the author. No warranty.

## License

MIT — see [LICENSE](LICENSE).
