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
  power-off at 0%), IMU tilt sliders and a press-and-drag square tilt pad (it lives in the tilt settings; the square pad reaches full tilt on both axes at once, which the round orb could not), brightness,
  a writable virtual SD card, and input recording & replay.
- Sketch files: Download .ino, Open .ino, and a named sketch library
  (library saves last for the browser session only).
- Five editable examples: Hello XIAO, Touch Paint, Dashboard, Hold & Buttons,
  and Music Player.

## Music Player example and the extended HAL

The Music Player example is a complete simulated media-player app: a
now-playing screen (song, album, artist, a generated art block per track, a
smoothly interpolated progress bar, and an "up next" line — no title bar and
no instruction line, so the text runs large; BT status, battery percent,
the screen-off countdown and the lock marker are small corner marks),
swipe left for next track, swipe right for previous track (or restart if
more than 3 seconds in), a long hold to play/pause, dragging on the
progress bar to seek, swipe down for a tap-to-play track list, B2 (its job
is configurable: next, shuffle, or nothing), shaking the device shuffles
to a random track, and settings on B1 that
slide up from below (inside settings, B2 scrolls to the next page). Each
setting — in menu order: volume, play mode (shuffle / repeat), playback
speed (0.5x–2x), brightness (10–100, so it can never be set too dim to
see), hold-to-flip, screen off (blanks the display after inactivity to
save battery; the music keeps playing), BT connect (if the phone drops
while playing, playback auto-pauses), swipe gate, time to pause, the B2
button's job, a touch lock (hold the screen 3 seconds on the Lock page to
lock touch and return to now playing; hold 3 seconds again to unlock),
and a gestures reference page — has its own
page; swipe up/down moves between pages. All transitions are smooth rolling
slides whose parameters (durations, distances, edge-zone width, snap
stickiness) are exposed as named constants at the top of the sketch, and a
new gesture mid-slide retargets the animation from where it currently is.
Song changes roll both ways: the old track slides out as the new one slides
in, and long titles scroll gently after a pause. On the value pages
(brightness, sleep, gate, pause, volume) the setting follows your finger
position on a scrub track — sequential options sit on a tick strip with a
sticky snap at each boundary — tapping the far left/right edge steps the
value down/up, a large readout bubble follows your finger while scrubbing,
and the sleep timeout applies only when you lift your finger. The swipe
gate is shown as a percent of the screen width rather than pixels. Labels
are kept short so nothing overflows or overlaps on the 320x172 screen, and
in the portrait device mode the player falls back to a simple stacked
portrait screen (settings ask for landscape) instead of squeezing the
landscape layout into the tall frame. Every setting takes real effect in
the sim.

It runs on HAL extensions added for it, all documented in the page's HAL
Reference panel:

- Touch events: tap / release, touch start and delta, held time, a long-press
  call with a sketch-chosen threshold, and a configurable swipe gate
  (`setSwipeGate`, default 24px / 800ms — unchanged for existing sketches).
  The gate applies to horizontal swipes only; vertical swipes always use the
  built-in 24px, so menu paging is never gated. The editor can be minimised
  with the "Minimise code" button in the Sketch header, and the device,
  controls and info panels sit in one tight column beside it at any window
  size.
- Brightness and power: `setBrightness(1–100)`, display blank / wake, and a
  sleep timeout enforced by the host (the panel blanks after inactivity and
  wakes on touch or button).
- Simulated Bluetooth: pairing calls plus a virtual phone in the Controls
  panel that can pair only during the 30-second advertising window.
- Simulated media: a host playlist with play / pause / next / previous /
  restart / seek, track title / artist / album, per-track lookup, next-track
  title, a position that advances while playing (seconds and milliseconds),
  volume, and shuffle / repeat modes that are honoured when a track ends.
  `sleepRemainingMs()` reports the time left before the panel blanks.
  No real audio is decoded and no real Bluetooth radio exists —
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

Verified with automated harnesses driving the page's real script: 82/82
checks passed — all five examples build and run, and the Music Player checks
cover the song roll, B2 next-track, hold play/pause, the track list jump,
the seek bar, all twelve settings pages in their order, the 10% brightness
floor, settings persisting across a restart (simulated NVS), the B2 button
page (tap to set, B2 shuffling when set to Shuffle), B2 page scrolling
(including the wrap from Gestures back to Volume), the touch lock and
unlock holds, BT pairing and disconnect auto-pause, shake-to-shuffle, the
square tilt pad reaching full tilt in the corners, finger-position
scrubbing (brightness, screen off, swipe gate in percent, volume, speed),
edge-tap stepping, screen-off applying on release, the play-mode page
(shuffle toggle, repeat cycling), hold-to-flip,
the end-of-pages bounce, settings closing, the host sleep-timeout panel,
the swipe gate no longer gating vertical menu swipes (while horizontal
swipes stay gated), the editor minimise button, the side-column layout,
portrait-mode switching with a working portrait fallback (swipes, settings
guard, track list), and a probe sketch proving repeat-one wraps at the
track end. The rotation mapping functions are
unchanged from the build whose dedicated suite passes 120/120 checks across
all four panel rotations on both screen orientations (picture, touch
mapping, and replay agreement) — it caught a real bug where rotation 3 on
the landscape screen rendered sideways instead of flipped, now fixed;
touch round-trips were re-verified for this build.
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
