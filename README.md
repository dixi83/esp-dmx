# ESP DMX

A small Wi‑Fi to DMX512 interface: an ESP8266 module drives a MAX485 RS‑485
transceiver, and the DMX line leaves the board on an RJ45 jack (ANSI E1.27‑2
pin‑out: pin 1 = Data+ / A, pin 2 = Data− / B). The board runs from a single
12–32 V DC supply (LM7805 → 5 V, AMS1117 → 3.3 V) and has an RGB status LED,
BOOT and RESET buttons and a serial programming header.

Designed in KiCad 10. Hardware only — the firmware is not part of this repository.

![ESP DMX v1.0](docs/images/esp-dmx-v1.0-top-iso.png)

## Versions

| Version | Board | Folder | Production files | Release |
|---|---|---|---|---|
| **v1.0** | 33.0 × 86.9 mm, 2 layers, 1.6 mm | [`hardware/v1.0`](hardware/v1.0) | [`production/v1.0`](production/v1.0) | [v1.0](https://github.com/dixi83/esp-dmx/releases/tag/v1.0) |
| v0.1 | 67.8 × 86.9 mm, 2 layers, 1.6 mm | [`hardware/v0.1`](hardware/v0.1) | [`production/v0.1`](production/v0.1) | [v0.1](https://github.com/dixi83/esp-dmx/releases/tag/v0.1) |

### v0.1 — the original wide board

A KiCad reconstruction of the original 2023 EasyEDA board ("MQTT DMX",
2023‑11‑14), rebuilt from its Gerber, BOM and pick‑and‑place files after the
source design was lost (originals in [`reference/easyeda-2023-11-14`](reference/easyeda-2023-11-14)).

- ESP‑07S module, MAX485, LM7805 (TO‑263), AMS1117‑3.3, RJ45 R‑RJ45R08P‑C000,
  XY127V 5.0 mm screw terminal, SMD tact switches, MHPC3528 RGB LED.
- **Fixed:** DMX polarity. The original routed B to RJ45 pin 1 and A to pin 2;
  the reconstruction follows E1.27‑2 (pin 1 = A, pin 2 = B).
- Silkscreen traced from the original Gerbers, with the branding updated to
  "ESP > DMX" and "(C) Martijn Diks / https://3dixy.nl".

| Top | Bottom |
|---|---|
| ![v0.1 top](docs/images/esp-dmx-v0.1-top.png) | ![v0.1 bottom](docs/images/esp-dmx-v0.1-bottom.png) |

### v1.0 — 33 mm wide board

Same circuit, re‑laid out to fit a 33 mm wide case.

- Board 33.0 × 86.9 mm. RJ45 stays top‑centre.
- ESP‑12F (ESP8266MOD) instead of the ESP‑07S, antenna at the board edge.
- RGB status LED at the right edge, at mid‑height, in a component‑free
  6 × 18 mm window, with two Ø2.5 mm mounting holes 5 mm above and below it.
- No components between 13.9 and 14.5 mm from the top and bottom edges
  (case ribs; the RJ45 is the deliberate exception).
- 2‑pole XY128V‑A 5.08 mm screw terminal, placed on positions 5–6 of the
  case's 6‑position 5.08 mm grid, pin row 37.75 mm below the board centre.
- Added: SS34 reverse‑polarity diode on the supply input, SM712 TVS on DMX A/B,
  100 nF decoupling at the ESP, 10 µF 50 V input capacitor.
- 6 × 6 mm through‑hole tact switches for BOOT and RESET.
- Silkscreen "ESP > DMX"; "(C) Martijn Diks - https://3dixy.nl" on the back.

| Top | Bottom |
|---|---|
| ![v1.0 top](docs/images/esp-dmx-v1.0-top.png) | ![v1.0 bottom](docs/images/esp-dmx-v1.0-bottom.png) |

## Enclosure

| Version | Case |
|---|---|
| v1.0 | [AliExpress](https://s.click.aliexpress.com/e/_c3MhKzh7) |
| v0.1 | [AliExpress](https://s.click.aliexpress.com/e/_c3XFEr01) |

## Connectors

| Ref | Function |
|---|---|
| U2 | Power in, 12–32 V DC (+ / −) |
| RJ1 | DMX out, RJ45 (pin 1 = A / Data+, pin 2 = B / Data−, pins 7 + 8 = common/GND) |
| H1 | Programming: 3V3 / TX / RX / GND (3.3 V serial) |
| H2 | Jumper: ESP TX to the MAX485 (DMX, pins 1–2) or to H1 for programming (PROG, pins 2–3) |
| BOOT | Hold while pressing RESET to enter the ESP8266 bootloader |

## Production files

Each `production/<version>` folder (also attached to the GitHub release as one zip) holds:

| File | What |
|---|---|
| `esp-dmx-<version>-gerbers.zip` | Gerbers (copper, mask, paste, silk, outline) + Excellon drill (PTH/NPTH) |
| `esp-dmx-<version>-BOM-jlcpcb.csv` | Assembly BOM, JLCPCB columns (Comment, Designator, Footprint, JLCPCB Part #) — machine‑placed SMD parts only |
| `esp-dmx-<version>-CPL-jlcpcb.csv` | Pick‑and‑place (Designator, Mid X, Mid Y, Layer, Rotation) — machine‑placed parts only |
| `esp-dmx-<version>-hand-solder.csv` | Parts to solder yourself, with LCSC numbers for ordering |
| `esp-dmx-<version>-BOM-full.csv` | Every part, with manufacturer, MPN, LCSC number and assembly method |
| `esp-dmx-<version>-schematic.pdf` | Schematic |
| `esp-dmx-<version>.step` | 3D model (for case design) |
| `design-rules-check.json` | KiCad DRC report the files were made from (0 errors, 0 unconnected) |

### Ordering (JLCPCB)

- 2 layers, 1.6 mm, 1 oz copper; finish and mask colour are your choice.
- Upload the gerber zip. For SMT assembly (top side) add the BOM and CPL.
- **Check every part's rotation and pin 1 in JLCPCB's placement preview** —
  the CPL is KiCad's export and is not corrected for JLCPCB's package models.
  Pay attention to U1 (SOP‑8), U3 (LM7805 TO‑263), U4 (SOT‑223), the STATUS
  LED, and on v1.0 D1 (SS34, cathode bar) and D2 (SM712, SOT‑23).
- Hand‑soldered (not in BOM/CPL): RJ1, H1, H2, U2, BOOT, RESET and the ESP module (MK1).
  These carry an `Assembly = Hand-solder` field in the schematic and are
  excluded from the position files.

### Notes

- The LM7805 is a linear regulator: it dissipates \(P = (V_{in} - 5\,\mathrm{V}) \cdot I\).
  With the ESP8266 drawing on average ~80 mA that is ~0.6 W at 12 V but ~1.5 W at 24 V.
  Prefer a 12 V supply, especially in a closed case.
- Rebuild production files from KiCad after any change: Fill All Zones (B),
  run the Design Rules Checker, then plot.

## Repository layout

```
hardware/v0.1/        KiCad project of the wide board (+ local footprint library)
hardware/v1.0/        KiCad project of the 33 mm board (+ local footprint library)
production/v0.1/      Manufacturing files v0.1
production/v1.0/      Manufacturing files v1.0
docs/images/          Renders
reference/            Original EasyEDA Gerber / BOM / pick-and-place (2023-11-14)
```

## License

Copyright (C) Martijn Diks — [3dixy.nl](https://3dixy.nl)

This hardware design is free: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, version 3 of the License or (at your option) any later version.
It is distributed WITHOUT ANY WARRANTY. See [`LICENSE`](LICENSE).
