# THE BUTTON usermod

One momentary push button, three gestures, handled entirely by this usermod. THE BUTTON **fully owns**
the configured button (its `handleButton()` returns `true`), so neither WLED core nor any other usermod
acts on that button while this one is enabled.

| Gesture | Action |
|---|---|
| 1× short press | step to the next saved preset (playlists are skipped) |
| 2× short press (double) | show the battery level as a green→red gauge on the strip |
| long press (hold ≥ `longPressTime`) | enter deep sleep, cutting LED power via the relay/MOSFET pin |
| any press while asleep | wakes the device (the button GPIO is the deep-sleep wake source) |

It also samples the battery and, when the level drops to the low threshold, applies a user-supplied
**low-battery WLED state** that is stored in the usermod config (separate from `presets.json`).

> ESP32 only (uses ESP32 deep sleep and the ADC / RTC-GPIO API). ESP8266 will not compile.

## Gesture timing

The gesture is decided **on release**. With double-press enabled, a single short press is only confirmed
once the double-press window (`doublePressTime`) has elapsed without a second press; with it disabled, a
short press acts immediately and the battery gesture is unavailable. A hold counts as a long press only
when long-press is enabled and the hold reaches `longPressTime`.

## Installation

Add the usermod in `platformio_override.ini`:

```ini
custom_usermods = the_button
```

A unique usermod ID (`USERMOD_ID_THE_BUTTON`) is registered in `wled00/const.h`, and a matching
`PinOwner::UM_THE_BUTTON` in `wled00/pin_manager.h`, so the battery ADC pin and the power-switch pin are
reserved through the pin manager and conflicts with LED buses / buttons are detected at boot.

## Settings (UI)

Only five options are exposed in the settings page, in a **Button** subsection:

1. **Long press** – enable the long-press-to-sleep gesture
2. **Long press time** – hold time in ms before sleeping
3. **Double press** – enable the double-press-to-show-battery gesture
4. **Double press time** – window in ms within which a second press counts as a double press
5. **Low battery preset** – a WLED state JSON (e.g. `{"on":true,"bri":40,"seg":[{"fx":0,"col":[[255,0,0]]}]}`)
   applied automatically when the battery is low. Stored in the usermod config, **not** in `presets.json`.

Everything else is configured with `-D THEBUTTON_*` build flags (see below), because this usermod is meant
to be baked into a fixed battery-lamp build.

## Build flags (platformio_override.ini)

| Flag | Default | Meaning |
|---|---|---|
| `THEBUTTON_ENABLED` | `0` | enable the usermod by default |
| `THEBUTTON_BUTTON` | `0` | WLED button index to take over |
| `THEBUTTON_LONGPRESS` | `1` | long-press-to-sleep enabled by default |
| `THEBUTTON_LONGPRESS_TIME` | `1000` | hold ≥ this (ms) → deep sleep |
| `THEBUTTON_DOUBLEPRESS` | `1` | double-press-to-show-battery enabled by default |
| `THEBUTTON_DOUBLEPRESS_TIME` | `350` | double-press window (ms) |
| `THEBUTTON_DEBOUNCE` | `50` | ignore presses shorter than this (ms) |
| `THEBUTTON_PRESET_MAX` | `25` | highest preset id scanned when cycling |
| `THEBUTTON_BATTERY_PIN` | `-1` | ADC GPIO for battery voltage (`-1` = battery features off) |
| `THEBUTTON_BATTERY_MULTIPLIER` | `2.0` | voltage-divider ratio (`Vbat = Vadc × multiplier`) |
| `THEBUTTON_BATTERY_CALIBRATION` | `0.0` | fixed voltage offset (V) |
| `THEBUTTON_BATTERY_MIN_VOLTAGE` | `3.3` | voltage mapped to 0 % |
| `THEBUTTON_BATTERY_MAX_VOLTAGE` | `4.2` | voltage mapped to 100 % |
| `THEBUTTON_BATTERY_INTERVAL` | `30000` | battery sampling interval (ms) |
| `THEBUTTON_BATTERY_INITIAL_DELAY` | `10000` | delay before first sample (ms) |
| `THEBUTTON_BATTERY_ALPHA` | `0.1` | voltage smoothing factor (0..1) |
| `THEBUTTON_DISPLAY_DURATION` | `3` | how long the battery gauge stays visible (s) |
| `THEBUTTON_LOW_THRESHOLD` | `15` | apply the low-battery state at/below this level (%) |
| `THEBUTTON_LOW_HYSTERESIS` | `10` | re-arm once the level recovers this far above the threshold (%) |
| `THEBUTTON_POWERPIN` | `-1` | GPIO driving the relay/MOSFET that powers the LEDs (`-1` = disabled) |
| `THEBUTTON_POWERPIN_ACTIVEHIGH` | `1` | `1`: HIGH = LEDs powered / LOW in deep sleep; `0` inverts |

Example build environment:

```ini
[env:battery_lamp]
extends = env:esp32_pico-D4
custom_usermods = ${env:esp32_pico-D4.custom_usermods} the_button
build_flags = ${env:esp32_pico-D4.build_flags}
  -D THEBUTTON_ENABLED=1
  -D THEBUTTON_BUTTON=0
  -D THEBUTTON_BATTERY_PIN=35
  -D THEBUTTON_POWERPIN=12
```

## Notes & cautions

- **Deep-sleep wake pin.** The button GPIO is used as the wake source, so it must be a wake-capable pin
  for your MCU (e.g. ESP32: `0,2,4,12–15,25–27,32–39`). If it is not, the long-press gesture logs an error
  and does nothing rather than sleeping.
- **GPIO0 is a strapping pin.** It is a fine wake pin, but if held *during* boot the ESP enters bootloader
  mode. Tap to wake; don't hold while powering up.
- **Power switch pin** must be RTC-capable so its level can be latched through deep sleep. While running it
  is driven to its "on" level; when sleeping it is driven off and held for the whole sleep. On wake the
  device reboots and drives it back on. Changes to pin settings take effect after a reboot.
- **Input-only ADC pins** (ESP32 `34–39`) have no internal pull resistors; if you use one for the wake
  button you need an external pull resistor so the pin does not float and self-wake.
- The battery gauge needs `THEBUTTON_BATTERY_PIN` set; without it the double-press gesture shows 0 %.

## History

2026-12
* Initial version: self-contained single-button owner (preset cycle, battery gauge, deep sleep with relay power-off, low-battery state).
