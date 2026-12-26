# 13 — Office lighting

One mode for the whole home office: the floor lamp, the TV backlight, the
future wall-wash bars, the PC ARGB lighting on home-desktop, inference02 and
inference03, the Windows desktop theme and the AI dashboard all follow
`input_select.office_lighting_mode`.

Source of truth: [scottfywil/office-lighting](https://github.com/scottfywil/office-lighting)
(private). Its `palette/modes.yaml` defines every mode and colour, and
`CONTRACT.md` defines the MQTT topics and the automatic-mode rules.

## How it fits together

```
palette/modes.yaml ──tools/gen_ha.py──> packages/office_lighting.yaml (this repo)
                                              │
  Dashboard buttons / automations ──> input_select.office_lighting_mode
                                              │
              ┌───────────────────────────────┴──────────────┐
              ▼                                              ▼
 script.office_lighting_apply_<mode>          MQTT office/lighting/mode (retained)
  - Office Floor Lamp (Zigbee)                  ├─ office-lightd, home-desktop: OpenRGB + Windows theme/wallpaper
  - Office TV Backlight (Govee)                 ├─ office-lightd, inference02/03: OpenRGB (+ GPU heat overlay)
  - Wall bars, if they exist                    └─ office-lightd, AI dashboard Pi: dashboard theme
```

The agents report back over MQTT: the desktop agent publishes webcam and
microphone state, the inference agents publish GPU health.

## What the package creates

| Entity | Purpose |
|---|---|
| `input_select.office_lighting_mode` | The current mode (focus, calm, evening, call, podcast, present, fleet, night, off). Restores across restarts. |
| `input_boolean.office_lighting_auto` | Automatic mode changes on/off. Turns itself back on at every HA restart. |
| `input_text.office_lighting_previous_mode` | The mode to go back to after a call or after the room was empty. |
| `input_boolean.office_lighting_presence_off` | Internal: set when vacancy turned the lights off, so only that is undone when you come back. |
| `script.office_lighting_set_mode` | Call with `mode: <id>`; re-applies if that mode is already selected. |
| `script.office_lighting_apply_<mode>` | One per mode, generated from the palette. |
| `binary_sensor.office_home_desktop_camera` / `_microphone` | From `office/presence/home-desktop/*`. |
| `sensor.office_inference02_health` / `inference03` | `ok` / `warm` / `hot` / `down`; GPU temperature, utilisation and power as attributes. |

Automatic changes (all skipped while `input_boolean.office_lighting_auto` is off):

- Camera on at home-desktop: remember the mode, switch to `call` (not if
  already in a camera-safe mode: `call`, `podcast`, `present`). Camera off for
  20 s while still in `call`: restore.
- Office presence clear for 10 min: `off`; presence back: restore the
  remembered mode (or `evening`/`focus` by the sun). These do nothing until the
  office multisensor (`binary_sensor.office_sensor_presence`) exists.
- Sunset: `focus`/`calm` become `evening`. 23:00: `night`, unless in `call`,
  `podcast` or already `off`.

The **Office lighting** section on *Overview (Git)* has the mode selector, the
auto toggle, camera/mic state, fleet health and one-tap buttons for Call,
Podcast, Focus, Evening and Off.

## Changing colours or modes

Never edit `packages/office_lighting.yaml` by hand. In the office-lighting
repo: edit `palette/modes.yaml`, run `python tools/gen_ha.py` and
`python -m pytest tools`, then copy `ha/office_lighting.yaml` here as
`packages/office_lighting.yaml` and open a PR. After the Git Pull add-on
deploys it, restart HA (or reload input selects, scripts, automations and
MQTT entities). The palette version is re-published on start and on
automation reload; agents warn on a mismatch.

## One manual step: the MQTT user for the agents

The agents log in to Mosquitto with their own account. Create it once:

1. **Settings → People → Users → Add user**: username `office-lightd`, a long
   random password, **not** an administrator. Leave "Can only log in from the
   local network" off, because the agents connect over the tailnet. The
   Mosquitto add-on accepts Home Assistant users.
2. Put the password in each agent's env file (Linux `/etc/office-lightd/env`,
   Windows `%ProgramData%\office-lightd\env`). It never goes into git.

## Adding the wall bars later

The template is `esphome/office-wallbar.yaml` (ESP32, WS2815 strip on GPIO16,
`num_leds` and `rgb_order` substitutions, optional PSU-enable relay).

1. Adjust `num_leds` (and `led_pin` / `rgb_order` if needed) in the template.
2. Flash the left bar: `esphome run esphome/office-wallbar.yaml`
   (defaults: `office-wall-left`, "Office Wall Left").
3. Flash the right bar:
   `esphome -s device_name office-wall-right -s friendly_name "Office Wall Right" run esphome/office-wallbar.yaml`
4. Adopt both in **Settings → Devices & Services → ESPHome**. Check the light
   entities are `light.office_wall_left` and `light.office_wall_right`
   (rename the entity id if HA added a suffix).

Nothing else changes: every apply script already looks for those two lights
and drives whichever exist and are reachable. Camera-safe modes only ever send
a static colour.

## Troubleshooting

- Mode changes but agents do nothing: listen to `office/lighting/mode` in
  *Settings → Devices & Services → MQTT → Configure*, and check the agent
  availability topics `office/lighting/agent/<host>/availability`.
- Camera sensor `unavailable`: the home-desktop agent is offline (its
  availability topic is the sensor's availability).
- A light fails during a mode change: the other lights still apply
  (`continue_on_error`); check the logbook for the failing entity.
