# CYD ESPHome

ESPHome config for a Sunton **ESP32-2432S028R** "Cheap Yellow Display" (2.8", ILI9341, resistive XPT2046 touch), used as a Home Assistant wall panel with LVGL.

## Prerequisites

- ESPHome CLI (`pip install esphome`) or the Home Assistant ESPHome add-on.
- A USB-micro cable and the board plugged in.

## Setup

1. Fill in `secrets.yaml`:
   - `wifi_ssid`, `wifi_password` — your network.
   - `api_encryption_key` — generate with `esphome rand`.
   - `ota_password`, `fallback_hotspot_password` — your choice.
2. Edit `cyd.yaml` and replace the placeholder HA entity IDs with real ones:
   - `sensor.living_room_temperature` (temperature label)
   - `light.office`, `light.living_room` (toggle tiles)

## Flash

First time over USB:
```
esphome run cyd.yaml
```

After the device is on Wi‑Fi, subsequent flashes go over-the-air automatically.

## What to expect on first boot

- Backlight turns on, white-on-black LVGL UI.
- Clock reads `--:--` until HA time syncs, then shows current time.
- Temperature reads `-- °C` until the HA sensor is reachable, then the value.
- Tapping **Office** or **Living** toggles those lights in HA.
- In Home Assistant: a `CYD` device appears with `Backlight` and `RGB LED` entities.

## Troubleshooting touch

If touch feels off (axes swapped, mirrored), edit the `touchscreen.transform` block in `cyd.yaml`:
- Swap `swap_xy: true` ↔ `false` to rotate axes.
- Toggle `mirror_x` / add `mirror_y` to flip direction.

Do **not** change the raw `calibration` values — they are the community-validated defaults for this panel.
# cyd-esphome
