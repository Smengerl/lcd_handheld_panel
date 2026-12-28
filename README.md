# Wireless Smart Home Panel

![Smart home control panel](./docs/hero.jpg)

[![3D Printing](https://img.shields.io/badge/3D_printing-STL-green)](#3d-printed-parts)
[![License](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue)](http://creativecommons.org/licenses/by-sa/4.0/)

**Smart home in your hand.** A 3D-printed, battery-powered 4″ touchscreen (480×480) for Home Assistant, built with ESPHome and LVGL. It charges wirelessly via Qi and snaps onto its charger with a MagSafe-compatible magnetic ring.

## Table of Contents
- [Overview](#overview)
- [Examples](#examples)
- [3D-Printed Parts](#3d-printed-parts)
- [Standard Hardware](#standard-hardware)
- [Assembly](#assembly)
- [Software](#software)
- [Development](#development)
- [License](#license)
- [Authors](#authors)

## Overview

![Assembly overview](./print/rendering/iso.png)

## Examples

Some of the pages I use on my own panels (ESPHome + LVGL, 480×480 px). The images are clean renderings of the real screens, drawn from the actual layout and design tokens.

| | | |
| :---: | :---: | :---: |
| <img src="./docs/examples/overview.png" width="260" alt="Overview page"> | <img src="./docs/examples/energy.png" width="260" alt="Energy page"> | <img src="./docs/examples/evcc.png" width="260" alt="EV charging page"> |
| <img src="./docs/examples/printer.png" width="260" alt="3D printer page"> | <img src="./docs/examples/attic.png" width="260" alt="Room controls page"> | <img src="./docs/examples/wifi.png" width="260" alt="Guest Wi-Fi page"> |
| | <img src="./docs/examples/doorbell.png" width="260" alt="Doorbell popup"> | |

The example configuration in [`ha_scripts`](./ha_scripts) contains the room-controls page in exactly this design, together with the header, icon tab bar and design tokens, without any dependency on my setup. The other pages depend on specific integrations (solar inverter, [evcc](https://evcc.io), Bambu Lab printer, doorbell camera) and are shown here as inspiration.

## 3D-Printed Parts

See the `print/stl/` and `print/png/` folders for all printable parts and preview images.

Print settings: PETG, 0.2 mm layer height, no supports.

| Filename                  | Thumbnail                                                        | Required | Notes |
| ------------------------- | ----------------------------------------------------------------| -------- | ----- |
| `./print/stl/lower_part.stl`  | <img src="./print/png/lower_part.png" alt="Lower part" width="300"/> | 1        |       |
| `./print/stl/middle_part.stl` | <img src="./print/png/middle_part.png" alt="Middle part" width="300"/> | 1        |       |
| `./print/stl/upper_part.stl`  | <img src="./print/png/upper_part.png" alt="Upper part" width="300"/> | 1        |       |

### Print time and material

**Slicer settings:** Bambu Studio, printer Bambu Lab H2D 0.4 mm nozzle, process *0.20mm Standard @BBL H2D* (2 walls, 5 top / 3 bottom layers), textured PEI plate, one part per plate. PETG, 15 % grid infill, no supports.

The STL files are already turned into print orientation: load them as they are (the picture shows each part on the bed). Times and weights are slicer estimates, not measured prints.

**Panel**

| Part | On the print bed | Qty | Orientation | Time each | Weight each |
| ---- | ---------------- | --- | ----------- | --------- | ----------- |
| `lower_part.stl` | <img src="print/png/lower_part.png" width="200"/> | 1 | as loaded | 37 min | 20 g |
| `middle_part.stl` | <img src="print/png/middle_part.png" width="200"/> | 1 | as loaded | 21 min | 9.6 g |
| `upper_part.stl` | <img src="print/png/upper_part.png" width="200"/> | 1 | as loaded | 36 min | 12 g |
| **Total** | | | | **1 h 34 min** | **41 g** |

## Standard Hardware

- Display: Guition ESP32-S3-4848S040 — 4″ IPS, 480×480, ST7701S display driver, GT911 touch, ESP32-S3 on board: https://de.aliexpress.com/item/1005006622809642.html
- Qi wireless charging receiver (the linked one probably has **no charge controller**, see the warning under [Assembly](#assembly)): https://de.aliexpress.com/item/1005005909809714.html
- MagSafe-compatible magnetic ring (the groove fits rings up to 55 mm outer and from 45 mm inner diameter, check the size before ordering): https://de.aliexpress.com/item/1005006588934001.html
- LiPo battery 3.7 V, 500 mAh (the pocket is 40 × 30 × 5 mm, so for example size 503035 fits; a thicker cell would press on the display): https://de.aliexpress.com/item/1005006646150179.html
- 4 sheet metal screws ST2.2 × 6.5 mm, pan head (DIN 7981 / ISO 7049)

## Assembly

Flash the display once via USB before you close the case (see [Installation](#installation)) and test display and touch.

Handle the LiPo battery with care: do not short, pierce, bend or heat it, and keep solder joints insulated.

> [!WARNING]
> **Do not connect the battery to a Qi receiver that only has a 5 V output.** The linked receiver probably has no charge controller. A LiPo cell must not get more than 4.2 V, otherwise it can swell or catch fire. If your receiver has only two output wires (5 V and GND), do not build the battery version yet, and do not charge a device that is already wired this way. The right parts are being worked out in [issue 9](https://github.com/Smengerl/lcd_handheld_panel/issues/9).

- Glue the magnetic ring into the groove of the lower part and the charging coil into its centre.
- Route the cables through the opening in the middle part and place the middle part onto the lower part.
- Glue the LiPo battery into the middle part and solder it and the charging coil to the charge controller of the Qi receiver.
- Connect the display to the charge controller and place it on top.
- Finally, place the upper part over the display and fasten it to the lower part using the sheet metal screws. They cut their thread into the 1.8 mm holes: tighten them by hand only.

| Lower part with magnetic ring and charging coil | Middle part with battery |
| :---: | :---: |
| <img src="./print/rendering/charging.png" width="400" alt="Magnetic ring and charging coil in the lower part"> | <img src="./print/rendering/battery.png" width="400" alt="Battery in the middle part"> |

<img src="./print/assembly.gif" alt="Assembly animation">

## Software

The panel can run anything the ESP32-S3 supports. This repository contains an example for Home Assistant with ESPHome and LVGL.

### Prerequisites

- [Home Assistant](https://www.home-assistant.io)
- [ESPHome](https://esphome.io) 2026.8.1 or newer, e.g. the ESPHome Device Builder add-on in Home Assistant

### Installation

1. In the ESPHome Device Builder, create a new device called `handheld-panel` (any name works, as long as the YAML file carries the same name).
2. Copy `handheld-panel.yaml` and the `handheld_panel` folder from [`ha_scripts`](./ha_scripts) into your ESPHome config folder (`[homeassistant]/config/esphome`) and replace the generated `handheld-panel.yaml` with it. Everything else lives inside `handheld_panel/`, so existing files of other devices are not touched.
3. Add the keys from [`secrets.yaml.example`](./ha_scripts/secrets.yaml.example) to your `secrets.yaml` in the same folder (append them if the file already exists) and fill in your own values.
4. Optional: set `outdoor_temperature_entity_id` in `handheld_panel/packages/statusbar.yaml` to a temperature sensor of yours. Without it the header shows `--°C`.
5. Install the configuration on the device from the Device Builder (the first time via USB).
6. Home Assistant discovers the device; add it and you are ready to go.

### What the example does

The example is a minimal version of the panel I use myself. It demonstrates:

- a modular, extensible YAML structure (one package per page, shared base packages)
- design tokens: colors, sizes and fonts are defined in one place (`colors_themes_*.yaml`, `standard_fonts.yaml`); pages only use tokens and a few shared styles
- a header with icon tabs, outdoor temperature and clock, plus screen dimming, a splash screen and an offline overlay
- the room-controls page shown above

It has no dependencies on a specific smart home, so it compiles and runs without matching entities. The shutter buttons only write log lines and the switches toggle locally; the comments in `page_room_controls.yaml` show how to call Home Assistant instead.

## Development

Contributions are welcome!
See `CONTRIBUTING.md` for details and follow the `CODE_OF_CONDUCT.md` when contributing.

The STL files, part pictures and renderings are exported from the Fusion design with my [AutoExporter](https://github.com/Smengerl/fusion-exporter), see `CLAUDE.md`.

## License

This project is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0) — see `LICENSE.txt` for details or visit http://creativecommons.org/licenses/by-sa/4.0/

## Authors

- Simon Gerlach <https://github.com/Smengerl>

---

If something in this README is missing or unclear, please open an issue in the repository so the instructions can be improved.
