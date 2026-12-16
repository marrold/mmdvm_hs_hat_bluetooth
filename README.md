# MMDVM_HS_Hat ESP32-S3 carrier

A Raspberry Pi Zero-sized carrier board that holds an **ESP32-S3 SuperMini** and presents the Pi header pins an MMDVM_HS_Hat needs. The hat plugs on top of the carrier, and the ESP32-S3 takes the place of the Pi as the host.

The board wires up power, the UART, I²C and the BOOT0/NRST control lines, allowing you to access the board via USB or BLE.

<img src="images/board.jpg" alt="Assembled carrier board with an ESP32-S3 SuperMini and two 2x5 pin headers" width="500">

## Firmware

Firmware for the ESP32-S3 is at [marrold.github.io/ESP32-S3-BRIDGE](https://marrold.github.io/ESP32-S3-BRIDGE/). The source is at [marrold/ESP32-S3-BRIDGE](https://github.com/marrold/ESP32-S3-BRIDGE).

## Pin mapping

The board has two 2×5 headers, which together carry the Pi header pins the hat needs:

| Signal | Pi header pin | ESP32-S3 SuperMini |
| --- | --- | --- |
| +3V3 | 1 | 3V3 |
| +5V | 2, 4 | VBUS |
| SDA | 3 | GPIO12 |
| SCL | 5 | GPIO10 |
| GND | 6 | GND |
| PI_TXD | 8 | GPIO9 |
| PI_RXD | 10 | GPIO8 |
| BOOT0 | 38 | GPIO7 |
| NRST | 40 | GPIO6 |

These are the GPIO numbers printed on the SuperMini itself. **The GPIO labels on the schematic symbol and the PCB footprint in this version are wrong** (the netlist, which connects by pad number, is correct). They will be fixed in v0.2. Until then, go by this table.

Everything else is left unconnected. Reference designators: `J1` is Pi pins 1–10, `J2` is Pi pins 31–40, `U1` is the SuperMini, and `H1`–`H4` are M2.5 mounting holes.

## Repository layout

| Path | Contents |
| --- | --- |
| `mmdvm_hs_hat_bluetooth.kicad_pro` / `.kicad_sch` / `.kicad_pcb` | KiCad project, schematic and board |
| `carrier.kicad_sym`, `carrier.pretty/`, `carrier.3dshapes/` | Project-local symbol, footprints and 3D model for the SuperMini |
| `images/` | Photos used in this README |
| `gerbers/` | Fabrication outputs (Gerber, drill files and a ready-to-upload zip) |

## Licence

Released under the [MIT License](LICENSE).
