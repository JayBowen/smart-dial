# CLAUDE.md — agent guide for smart-dial

ESPHome firmware for a Waveshare ESP32-S3-Knob-Touch-LCD-1.8 (360x360 round
touch display + rotary knob) controlling Home Assistant rooms. The device's
ESPHome name is `waveshare-knob` (OTA hostname `waveshare-knob.local`) — do not
rename it; the physical device and its HA identity depend on it.

**Read README.md first**: it is the project knowledge base (design rationale,
hardware constraints discovered on real hardware, the blinds dead-reckoning
design, HA gotchas, and the backlog). This file covers only how to edit safely.

## The #1 recurring bug in this project — comment style

ESPHome YAML embeds C++ lambdas. The comment rules differ by context and this
has broken the build three times:

- YAML lines (keys, action lists, the `lambda: |-` HEADER line itself): `#`
- C++ lines INSIDE a `lambda: |-` block body, and inside single-quoted
  `lambda: '...'` values: `//` only. A `#` there becomes C++ and fails with
  "stray '#' in program".

Scan before finishing any change:

```bash
awk '/lambda: \|-/ { inblk=1; ind=match($0,/[^ ]/); next }
inblk { if ($0 ~ /^[[:space:]]*$/) next
  cur=match($0,/[^ ]/)
  if (cur<=ind) { inblk=0 }
  else if ($0 ~ /[^"]#/ && $0 !~ /"[^"]*#[^"]*"/) { print FILENAME":"NR": "$0 } }' packages/*.yaml smart-dial.yaml
```

(Empty output = clean.)

## Workflow rules

- Edit files in place; never paste whole configs into chat. Summarize diffs.
- Scope edits to the one package that owns the feature (see map below).
- Validate before handing back: `.venv` or system `esphome config smart-dial.yaml`
  (downloads fonts + the external encoder component on first run; needs network).
- User flashes with: `esphome run smart-dial.yaml --device waveshare-knob.local`
- MDI icon codepoints are NOT guessable (menu-up=F0360, menu-down=F035D).
  Verify new ones against the MDI webfont CSS before adding glyphs:
  https://raw.githubusercontent.com/Templarian/MaterialDesign-Webfont/master/css/materialdesignicons.css
- New icons must be added to the `glyphs:` list in packages/fonts.yaml or they
  render as blank boxes.

## Package map (feature-scoped: each file owns its globals/scripts/sensors/page)

| File | Owns |
|---|---|
| `smart-dial.yaml` | substitutions (all tunables), device identity, on_boot, package list |
| `packages/hardware.yaml` | board, PSRAM, buses, display, backlight, vendored encoder component (`components/rotary_encoder_custom/`) |
| `packages/connectivity.yaml` | logger, HA api (+`connected` flag), ota, wifi |
| `packages/fonts.yaml` | Roboto fonts + MDI glyph subsets |
| `packages/ui_core.yaml` | lvgl root (buffer, rotation), edge vignette, page_connecting |
| `packages/navigation.yaml` | ui_state machine, `go_state`/`render`/tap scripts, page_room, page_category |
| `packages/input.yaml` | touch gesture classifier (tap vs swipe), rotary encoder behavior |
| `packages/climate.yaml` | heat arc UI (page_heat), HA climate sensors, set_temperature debounce |
| `packages/light.yaml` | page_light (placeholder) |
| `packages/blinds.yaml` | covers, dead-reckoned %, self-calibrating travel time, page_blinds |
| `packages/ambient.yaml` | two-stage idle, wake, HA clock, page_ambient |

Cross-cutting pieces to know about:
- `render` (navigation.yaml) is the single dispatcher that paints dynamic
  content for whichever page is active — adding a dynamic label on any page
  usually means touching `render` too.
- ESPHome packages merge: dicts deep-merge, lists concatenate. That's how each
  package contributes `globals:`/`script:`/`sensor:`/`lvgl: pages:` entries.
  The boot page is shown explicitly in on_boot, so page order never matters.
- Substitutions are defined only in smart-dial.yaml and resolve inside all
  packages (including inside lambdas).

## Hard-won performance constraints (do not regress)

- Page transitions are `animation: NONE` on purpose. The S3 cannot render
  full-screen LVGL animations smoothly (~20-40ms per 360x360 frame; a fade
  blends two full pages per frame -> 2-3 real frames = judder). Motion budget
  goes to LEDC backlight fades (hardware, smooth) + small-region lv_anim tweens.
- `buffer_size: 100%` (PSRAM) prevents top-to-bottom refill banding.
- Never call bare `lvgl.widget.redraw:` in tap feedback — it invalidates the
  whole screen. Style changes auto-invalidate just the widget.

## Device/integration facts

- Rooms: 0=Living room, 1=Hallway, 2=Office, 3=Bedroom. Only 2 & 3 have blinds.
- Climate entities: climate.living_room_living_room, climate.hallway_hall,
  climate.office_spare_room, climate.bedroom_bedroom.
- Covers: cover.office_curtain (Office), cover.office_curtain_2 (Bedroom).
  supported_features=7 (no STOP bit) and no mid-move position pushes — hence
  the dead-reckoning + freeze-stop design in blinds.yaml.
- Accent palette: gold #D3964C (tint #3A2A17, flash #F0C890), blues #4285F4
  (blinds buttons) / #4C96D3 (readouts), greys #E6E6E6/#CCCCCC/#888888/#4A4A4A.
