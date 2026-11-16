# Datumforge free printable enclosures

Free STL files for three open-hardware electronics projects by Datumforge: an outdoor LoRa mesh node
enclosure, an FPV drone stack mounting set and a DIN-rail module housing.

Also on Printables: [LoRa enclosure](https://www.printables.com/model/1916784) ·
[FPV mounts](https://www.printables.com/model/1916791) ·
[DIN-rail housing](https://www.printables.com/model/1916793)

These are **printable meshes only**. The circuit boards they are made for (KiCad PCB, Gerbers, BOM, STEP,
firmware) are sold separately as kits. Links are below each design.

> **Honest status:** every part here was generated from the PCB data with AI-assisted CadQuery scripts and
> checked in CAD for 0 mm³ interference with the board model. None has been test-printed yet, and the
> images are renders, not photos. If you print one, please open an issue with a photo and how it fit.

| Folder | What's inside | Fits |
|---|---|---|
| [`lora-mesh-node-enclosure/`](lora-mesh-node-enclosure/) | Gasketed body, drip-edge lid, 35 mm pole bracket | Datumforge 70 x 50 mm ESP32-S3 + SX1262 node PCB and an 18650 cell |
| [`fpv-hub-mounts/`](fpv-hub-mounts/) | TPU soft-mount spacers, VTX tray, RX holder, 30.5-to-20 and 30.5-to-25.5 adapters | 30.5 mm M3 stacks (spacers and adapters suit many stacks; tray is generic) |
| [`rs485-din-enclosure/`](rs485-din-enclosure/) | TS35 DIN-rail base with printed spring latch, front cover (4 modules wide) | Datumforge 64 x 86 mm RS485/Modbus carrier PCB |

---

## 1. Gasketed pole-mount enclosure for an ESP32-S3 + SX1262 solar LoRa node

![LoRa node enclosure](lora-mesh-node-enclosure/images/02-enclosure-assembled.jpg)

**Fits only the Datumforge 70 x 50 mm node PCB and an 18650 cell.** Board holes, SMA and gland positions
match that board, not generic dev boards.

* Body with O-ring groove (2 mm cord), M3 heat-set insert bosses and an 18650 bay
* Drip-edge lid, pole bracket for 35 mm poles
* PG7 cable-gland hole and SMA bulkhead hole
* Designed for IP65-style sealing with a 2 mm O-ring cord (designed for it, not tested or certified)

**Print:** PETG or ASA (not PLA outdoors). 0.2 mm layers, 4 walls, 30 % infill (40 % for the bracket), no
supports. Body back face down, lid top face down, bracket plate down. FDM walls are not watertight by
default: use 4+ perimeters and consider a sealing coat for driving rain.

**Hardware:** about 317 mm of 2 mm O-ring cord glued into a loop, M3 heat-set inserts and screws, PG7 gland,
SMA bulkhead.

**The board inside (paid kit):** ESP32-S3 + SX1262 with solar charging: routed KiCad PCB, JLCPCB-ready
Gerbers/BOM/CPL, STEP, RadioLib firmware and datasheet. 25, 32 and 50 mm pole and PG9 gland variants too.
[Gumroad](https://datumforge.gumroad.com/l/ugeeoc) ·
[Cults3D](https://cults3d.com/en/3d-model/tool/esp32-s3-lora-solar-mesh-node-kicad-pcb-step-stl-enclosure-firmware)

---

## 2. TPU soft-mount stack spacers, VTX tray and stack adapters for a 30.5 mm FPV power hub

![FPV hub printed parts](fpv-hub-mounts/images/09-printed-parts.jpg)

Sized around the Datumforge 37 x 37 mm hub board on the 30.5 mm M3 stack pattern. The spacers and adapters
suit many 30.5 mm stacks; the VTX tray is generic, so measure your VTX before printing.

* Lower and upper soft-mount spacers (print 4 of each)
* VTX tray with captive M3 nut pockets, receiver holder
* 30.5 → 20 mm and 30.5 → 25.5 mm stack adapter plates

**Print:** spacers, adapters and RX holder in TPU 95A, 0.2 mm, 3-4 walls, 100 % infill, flat on the bed.
VTX tray in PETG (or TPU 95A), 4 walls, 40 % gyroid, plate down. Don't over-tighten the adapters.

**Hardware:** 4x M3 x 25-30 mm screws, 4x M3 nuts, 4x M2 x 6 mm self-tappers for the VTX if it has holes.

**The board in the middle (paid kit):** 37 x 37 mm stack board with two independent LMR33630 bucks (9/12 V
2 A VTX rail, 5 V 1.5 A RX rail), input TVS and an ESP32-C3 battery monitor. Rated 3S-5S (6S is not claimed).
[Gumroad](https://datumforge.gumroad.com/l/pgikmu) ·
[Cults3D](https://cults3d.com/en/3d-model/gadget/fpv-digital-vtx-elrs-power-filter-hub-3s-5s-kicad-pcb-step-stl-mounts)

---

## 3. Printable TS35 DIN-rail module housing with printed spring latch

![DIN-rail housing on rail](rs485-din-enclosure/images/07-enclosure-on-rail.jpg)

**Fits only the Datumforge 64 x 86 mm carrier PCB** (M3 holes, 3.5 mm terminal-block openings).

* 70 x 92 x 25.6 mm, 4 standard DIN modules wide
* Snaps onto a 35 mm top-hat rail; release with a screwdriver in the latch tab
* M3 heat-set insert bosses

**Print:** PETG or ASA. Base: 0.2 mm, 4 perimeters, 40 % gyroid, clip face down. Cover: 3 perimeters,
20 %, front face down. Heat-set inserts at about 230 °C for PETG.

**The board inside (paid kit):** ESP32-S3 carrier with 9-30 V DC input, half-duplex RS485 (Modbus RTU) and
four 0-10 V / 4-20 mA inputs (protected, **not isolated**), plus a Modbus slave firmware template.
[Gumroad](https://datumforge.gumroad.com/l/njtms) ·
[Cults3D](https://cults3d.com/en/3d-model/gadget/industrial-rs485-modbus-esp32-s3-din-rail-sensor-carrier-kicad-pcb-step-stl)

---

## Licence

CC BY-NC-ND 4.0 (see [LICENSE](LICENSE) and each folder's `LICENSE.txt`). Free to download and print for
your own non-commercial use. Please don't sell prints or files, or share modified versions. A Commercial
Print-Farm License is available with each kit on Gumroad.

More kits: [datumforge.gumroad.com](https://datumforge.gumroad.com)
