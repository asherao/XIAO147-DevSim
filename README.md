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
- Four editable examples: Hello XIAO, Touch Paint, Dashboard, Hold & Buttons.

## The sim build is not the Arduino build

The in-browser compiler interprets a documented Arduino-like subset against a
sim HAL (display drawing, Serial, touch, buttons, battery, IMU, SD listing/reads).
It is the fastest way to develop UI, navigation, state machines and file handling,
but a sketch building here does **not** prove it builds with the Arduino IDE /
Espressif core for the real board, and it does not model WiFi, BLE, PDM mic,
I2S audio, SD writes from the sketch, real SPI timing, or power consumption.
Verify those on hardware. The page's HAL Reference panel lists exactly what is
supported.

## Test status

Verified with an automated harness driving the page's real script (boot, all
four examples, zoom, orb/slider sync, SD add/delete, portrait mode, recording
and replay, battery drain to power-off, failed-build behaviour) plus a live
browser check of the running sketch. Not verified live: the file-picker paths
(Open .ino, SD upload) and portrait-mode pointer mapping. This is a simulator —
there is no hardware test status to report.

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
