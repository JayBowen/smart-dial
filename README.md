# Smart Dial

ESPHome firmware for the **Waveshare ESP32-S3-Knob-Touch-LCD-1.8** (1.8" round
360x360 touch display with rotary knob), used as a multi-room Home Assistant
controller: pick a room on a 2x2 grid, spin the knob through a curved category
carousel, then control heating (dial), blinds (open/stop/close with live %),
and lights (coming soon). Idles to a dim clock, then sleeps; any touch or turn
wakes it.

## Hardware

| Function | Pin / detail |
|---|---|
| Display | ST77916 (`JC3636W518V2`) 360x360 over quad-SPI: clk GPIO13, data GPIO15/16/17/18, cs GPIO14, reset GPIO21 |
| Touch | CST816 on I2C (sda GPIO11, scl GPIO12), int GPIO9, reset GPIO10 |
| Encoder | GPIO8 / GPIO7 via `rotary_encoder_custom` (community component) |
| Backlight | LEDC PWM on GPIO47 |
| MCU | ESP32-S3 @240MHz, 8MB octal PSRAM, 16MB flash |

## Project layout

```
smart-dial.yaml          entry point: tunables (substitutions) + package list
packages/
  hardware.yaml          board, buses, display, backlight, encoder component
  connectivity.yaml      wifi, HA api, ota, logger
  fonts.yaml             Roboto + Material Design Icons glyph subsets
  ui_core.yaml           LVGL root config, edge vignette, connecting page
  navigation.yaml        UI state machine, room grid, category carousel
  input.yaml             touch gestures (tap vs swipe) + knob behavior
  climate.yaml           heat page, HA climate entities
  light.yaml             light page (placeholder)
  blinds.yaml            covers with dead-reckoned live % + self-calibration
  ambient.yaml           idle/wake flow + ambient clock page
```

Each package is feature-scoped: it owns its globals, scripts, sensors, and its
LVGL page, so a change to one feature touches one file. `CLAUDE.md` has the
contributor/agent guide.

## Setup

```bash
# 1. secrets
cp secrets.yaml.example secrets.yaml   # then fill in real WiFi credentials

# 2. toolchain (pin to the version your HA add-on runs)
python3 -m venv .venv && .venv/bin/pip install esphome==2026.11.3

# 3. validate / build / flash (OTA to the live device)
.venv/bin/esphome config smart-dial.yaml
.venv/bin/esphome run smart-dial.yaml --device waveshare-knob.local
```

First-ever flash of a blank board is over USB-C instead: pick the
`/dev/cu.usbmodem*` port when `esphome run` prompts.

Device name stays `waveshare-knob` for OTA/HA continuity with the already
deployed unit.

## Home Assistant entities used

- `climate.living_room_living_room`, `climate.hallway_hall`,
  `climate.office_spare_room`, `climate.bedroom_bedroom`
- `cover.office_curtain` (Office), `cover.office_curtain_2` (Bedroom)

The blinds integration reports no STOP capability and no mid-move positions,
so the firmware dead-reckons the live % and implements Stop as "set position
to where it is right now", with per-blind travel time learned automatically
from completed runs (see `packages/blinds.yaml`).
