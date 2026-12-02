# ESP DMX

A small Wi‑Fi to DMX512 interface: an ESP8266 module drives a MAX485 RS‑485
transceiver, and the DMX line leaves the board on an RJ45 jack (ANSI E1.27‑2
pin‑out: pin 1 = Data+ / A, pin 2 = Data− / B). The board runs from a single
12–32 V DC supply (LM7805 → 5 V, AMS1117 → 3.3 V) and has an RGB status LED,
BOOT and RESET buttons and a serial programming header.

Designed in KiCad 10. Hardware only — the firmware is not part of this repository.

![ESP DMX v0.1](docs/images/esp-dmx-v0.1-top-iso.png)

## Versions

| Version | Board | Folder | Production files | Release |
|---|---|---|---|---|
| v0.1 | 67.8 × 86.9 mm, 2 layers, 1.6 mm | [`hardware/v0.1`](hardware/v0.1) | [`production/v0.1`](production/v0.1) | [v0.1](https://github.com/dixi83/esp-dmx/releases/tag/v0.1) |

### v0.1 — the original wide board

A KiCad reconstruction of the original 2023 EasyEDA board ("MQTT DMX",
2023‑11‑14), rebuilt from its Gerber, BOM and pick‑and‑place files after the
source design was lost (originals in [`reference/easyeda-2023-11-14`](reference/easyeda-2023-11-14)).

- ESP‑07S module, MAX485, LM7805 (TO‑263), AMS1117‑3.3, RJ45 R‑RJ45R08P‑C000,
  XY127V 5.0 mm screw terminal, SMD tact switches, MHPC3528 RGB LED.
- **Fixed:** DMX polarity. The original routed B to RJ45 pin 1 and A to pin 2;
  the reconstruction follows E1.27‑2 (pin 1 = A, pin 2 = B).
- The silkscreen artwork is the original, traced from the Gerbers, so it still
  shows the old name and web address.

| Top | Bottom |
|---|---|
| ![v0.1 top](docs/images/esp-dmx-v0.1-top.png) | ![v0.1 bottom](docs/images/esp-dmx-v0.1-bottom.png) |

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
  LED.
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
production/v0.1/      Manufacturing files v0.1
docs/images/          Renders
reference/            Original EasyEDA Gerber / BOM / pick-and-place (2023-11-14)
```

## License

Copyright (C) Martijn Diks — [3dixy.nl](https://3dixy.nl)

This hardware design is free: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, version 3 of the License or (at your option) any later version.
It is distributed WITHOUT ANY WARRANTY. See [`LICENSE`](LICENSE).
