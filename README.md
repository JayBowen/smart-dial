# Smart Dial

ESPHome firmware for the **Waveshare ESP32-S3-Knob-Touch-LCD-1.8** (1.8" round
360x360 touch display with rotary knob), used as a multi-room Home Assistant
controller: pick a room on a 2x2 grid, spin the knob through a curved category
carousel, then control heating (dial), blinds (open/stop/close with live %),
and lights (coming soon). Idles to a dim clock, then sleeps; any touch or turn
wakes it.

This README doubles as the project's knowledge base: design decisions, hardware
constraints discovered the hard way, and the backlog all live here so any
future session (human or agent) can pick up with full context. Agent-specific
editing rules are in `CLAUDE.md`.

## Hardware

| Function | Pin / detail |
|---|---|
| Display | ST77916 (`JC3636W518V2`) 360x360 over quad-SPI: clk GPIO13, data GPIO15/16/17/18, cs GPIO14, reset GPIO21, 80MHz data rate, invert_colors, rgb order |
| Touch | CST816 on I2C (sda GPIO11, scl GPIO12), int GPIO9, reset GPIO10 |
| Encoder | GPIO8 / GPIO7 via `rotary_encoder_custom`, vendored locally in `components/` (originally from KrX3D/WaveShare-Knob-Esp32S3 — see `components/rotary_encoder_custom/NOTICE.md` for origin/commit/license) |
| Backlight | LEDC PWM on GPIO47, monochromatic light `backlight` |
| MCU | ESP32-S3 pinned to 240MHz, 8MB octal PSRAM @80MHz, 16MB flash, esp-idf |

LVGL runs with `rotation: 180` and a **100% (full-screen) buffer in PSRAM**.
The display is round (radius 180): content in the corners simply doesn't render.

## Project layout

```
smart-dial.yaml          entry point: tunables (substitutions) + package list
components/
  rotary_encoder_custom/ vendored ESPHome component (see its NOTICE.md)
packages/
  hardware.yaml          board, buses, display, backlight, encoder component
  connectivity.yaml      wifi, HA api (+`connected` flag), ota, logger
  fonts.yaml             Roboto + Material Design Icons glyph subsets
  ui_core.yaml           LVGL root config, edge vignette, connecting page
  navigation.yaml        UI state machine, central `render`, room grid, carousel
  input.yaml             touch gestures (tap vs swipe) + knob behavior
  climate.yaml           heat page, HA climate entities, set_temperature debounce
  light.yaml             light page (placeholder)
  blinds.yaml            covers, dead-reckoned live %, self-calibration
  ambient.yaml           two-stage idle/wake flow + ambient clock page
```

Each package is **feature-scoped**: it owns its globals, scripts, sensors, and
its LVGL page, so a change to one feature touches one file. ESPHome packages
merge by deep-merging dicts and concatenating lists; the boot page is shown
explicitly in `on_boot` so nothing depends on package merge order.

## UI map

```
page_connecting  (boot / HA unreachable)
page_room        state 0: 2x2 quadrant grid  [Living room | Hallway / Office | Bedroom]
page_category    state 1: curved 3-circle carousel (dial or horizontal swipe)
page_heat        state 2: target arc, dial adjusts 0.5° steps
page_light       state 3: placeholder
page_blinds      state 4: round Open / Stop / Close buttons + live %
page_ambient     idle stage 1: dim HH:MM clock + room temp
```

- Rooms: 0=Living room, 1=Hallway, 2=Office, 3=Bedroom. Every room has
  Heat + Light; **only Office and Bedroom add Blinds** (carousel count 3 vs 2).
- Carousel order is deliberately reversed: NEXT peeks LEFT, PREVIOUS peeks
  RIGHT (chosen so dragging feels natural with the knob direction).
- Swipe steps the carousel only (state 1). Everywhere else swipes are inert,
  and any touch that travels ≥ `swipe_min` (40px) suppresses button clicks.
- The back arrow sits at the same spot (CENTER, y=130) on every page.
- Back from a control page returns to the carousel on the same category;
  back from the carousel returns to the grid with the room preselected.

## Design decisions & rationale (don't re-litigate without new data)

### Motion & rendering (the big one)

**Page transitions are `animation: NONE` on purpose.** We tried OVER_* slides
(250ms, with both 25% and 100% buffers) and FADE_IN (250→150→100ms): all judder.
The physics: a 360x360x16bit frame costs ~20–40ms to render into PSRAM + flush
over QSPI (~6.5ms flush alone), and a fade must alpha-blend TWO full pages per
frame — so any full-screen animation yields 2–3 real frames. Instant swaps read
as "snappy"; janky motion reads as "broken". The motion budget goes to:

- **LEDC backlight fades** (`default_transition_length: 300ms`) — hardware, smooth.
- **Small-region `lv_anim` tweens** (heat arc value+color, 400ms ease-out).

Other perf facts: `buffer_size: 100%` (PSRAM) eliminated top-to-bottom refill
banding (25% internal RAM renders faster but sweeps in 4 bands); `logger: INFO`
(DEBUG serial costs CPU); CPU pinned 240MHz; the edge vignette is 2 gradient
objects (replaced an original 40-strip stack); a PNG vignette was evaluated and
rejected (alpha blend cost is identical; gradient only repaints with the page).

### Tap feedback

Fast taps can navigate within one frame, skipping the `pressed:` style — so
feedback is scripted: flash, hold `tap_ack_ms` (100ms), then act.
- Room quadrants "light up": dim warm tint `0x3A2A17` + icon/label to gold
  `0xD3964C`; **navigate first, reset the hidden quadrant after** (resetting
  before the swap caused a visible blink back to black).
- Carousel center flashes brighter gold `0xF0C890`; back arrows flash gold.
- **Never use bare `lvgl.widget.redraw:`** in these paths — it invalidates the
  whole screen (~30–50ms). Style changes auto-invalidate just the widget, and
  LVGL paints during the ack delay.

### Idle / wake

Two-stage: after `screen_timeout` (30s) → ambient clock at 25% backlight;
after `ambient_timeout` (60s more) → backlight fades out, LVGL pauses.
Any touch/knob wakes, restores the exact page via `go_state`, and the waking
gesture is **consumed** (it never also clicks or steps). Clock comes from the
HA time component, refreshed each minute + on sync.

### Palette

Gold accent `#D3964C` (tint `#3A2A17` = heat arc track, flash `#F0C890`),
blinds blue `#4285F4` (pressed `#6FA3F7`), readout blue `#4C96D3`, greys
`#E6E6E6`/`#CCCCCC`/`#888888`, dividers `#4A4A4A`, background black.

## The blinds: why it's built this way

Entities: Office → `cover.office_curtain`, Bedroom → `cover.office_curtain_2`.
Two empirical findings drove the design (both confirmed on hardware):

1. **`supported_features: 7`** = OPEN(1)|CLOSE(2)|SET_POSITION(4) — the
   STOP(8) bit is absent, so `cover.stop_cover` is rejected by the integration.
2. **No mid-move position pushes.** HA only learns the position after a move
   settles. A naive "freeze at last known position" stop therefore sent the
   blind BACK to where it started (observed live).

Solution in `packages/blinds.yaml`:
- **Dead-reckoning:** on open/close, record anchor position + timestamp; the
  live % = anchor ± elapsed/travel-time, ticked every 500ms on the page.
- **Stop = freeze:** `set_cover_position` to the dead-reckoned current spot
  ("go to where you are right now" = halt). Falls back to `stop_cover` only
  when position was never known.
- **Self-calibrating travel time** (per blind, persisted via `restore_value`):
  each uninterrupted run opens a calibration session; when HA reports the
  resulting position, elapsed/distance → learned rate. First wildly-different
  sample replaces the seed outright, later samples average in. Sessions are
  cancelled on Stop/reversal, need ≥30% travel, clamp 2–120s, 180s staleness
  timeout. Seeded by `blinds_travel_s` (10s placeholder). Watch for
  `Learned travel (Office): NNNNN ms` in the log. Learned values include HA's
  report latency, so the display trails reality slightly (stop errs long).
- **Pull path:** while moving, `homeassistant.update_entity` is called every
  2s; if the integration can read position on demand, real values re-anchor
  the estimate. Harmless no-op otherwise.
- Known limit: moves initiated outside the knob (HA app, remote) can't be
  dead-reckoned; the % updates when the move completes.

## Home Assistant integration notes

- Climate: `climate.living_room_living_room`, `climate.hallway_hall`,
  `climate.office_spare_room`, `climate.bedroom_bedroom` — subscribed for
  `current_temperature`, `temperature`, `hvac_action` per room.
- Dial changes debounce 400ms before `climate.set_temperature`; `knob_busy`
  suppresses HA echoes for 1.5s so the UI doesn't fight the user mid-turn.
- HA pushes initial states at API connect, then on change only — a value that
  never changes never re-fires `on_value`.
- Device actions require "Allow the device to perform Home Assistant actions"
  on the ESPHome integration entry (already enabled — open/close work).
- Cover feature bitmask reference: OPEN=1, CLOSE=2, SET_POSITION=4, STOP=8.
- MDI icon codepoints are NOT guessable (`menu-up`=F0360 but `menu-down`=F035D,
  `pause`=F03E4). Verify against the MDI webfont CSS and add new glyphs to
  `packages/fonts.yaml` or they render as blank boxes.

## Development workflow

```bash
cp secrets.yaml.example secrets.yaml      # fill real WiFi creds (gitignored)
python3 -m venv .venv && .venv/bin/pip install esphome==2026.11.3   # pin = HA add-on version
.venv/bin/esphome config smart-dial.yaml                            # validate (the real check)
.venv/bin/esphome run smart-dial.yaml --device waveshare-knob.local # build + OTA flash
.venv/bin/esphome logs smart-dial.yaml                              # stream device logs
```

- The device name stays **`waveshare-knob`** (OTA hostname + HA identity of the
  live unit). First-ever flash of a blank board is over USB-C (`/dev/cu.usbmodem*`).
- History: this project started as a single ~2,000-line YAML pasted into the HA
  ESPHome add-on (`/config/esphome/esphome-web-4bd8ac.yaml`). It was migrated
  here on 2026-12-18 and verified lossless by rendering both versions through
  `esphome config` and diffing the merged trees (only intentional diff: the
  boot page is now explicit in `on_boot`). **This repo is the only editing
  surface**; the add-on copy is retired. The `rotary_encoder_custom` component
  was additionally vendored locally the same day (`components/`) to remove the
  build-time dependency on the upstream repo's moving `main` branch.
- The recurring historical bug (3 build failures): `#` comments inside C++
  lambda bodies — YAML comments are `#`, but inside `lambda: |-` blocks only
  `//` is valid C++. `CLAUDE.md` has the scanner command; run it before flashing.
- Agent workflow: edit the one relevant package in place, validate, show the
  diff — never paste whole configs into chat (that transcription caused every
  historical build failure).

## Backlog / parked ideas

- **Light page**: real controls (currently a placeholder).
- **Carousel item motion**: tween the three circles along the arc with
  `lv_anim` instead of snapping (highest-effort polish item; small-region
  animation, so it's within the motion budget).
- **Blinds affordances**: show Opening…/Closing…/Open/Closed from state;
  dim Open at 100% / Close at 0%; optional thin position bar.
- **Heat arc min/max tick labels** (15°/25°) at the arc ends.
- **Font bpp 4→2 for icons** if flash/RAM ever gets tight (not needed yet).
- `tap_ack_ms` is shared by room taps and back/center buttons; split it if the
  nav latency ever feels different from the selection latency.
- Verify on hardware when convenient: gradient vignette alpha rendering
  (fallback: PNG), and the swipe-direction comment in `input.yaml` if the
  carousel drag ever feels mirrored.

## Home Assistant entities used

- `climate.living_room_living_room`, `climate.hallway_hall`,
  `climate.office_spare_room`, `climate.bedroom_bedroom`
- `cover.office_curtain` (Office), `cover.office_curtain_2` (Bedroom)
