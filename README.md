# VectorSplitK

An open-source, wireless, high-profile 42-key mechanical split keyboard. Based around the Seeed Studio XIAO nRF52840, the VectorSplitK has an aggressive columnar stagger, custom-modelled flat-profile keycaps, and a solid dual-case mechanical build. This is my first split keyboard. The PCB was entirely made in KiCad, and the CAD was done in Autodesk Fusion.

> Full day-by-day design log, decisions, and dead ends: [JOURNAL.md](./JOURNAL.md)

---

## Renders

### Standard Top View

<img width="21947" height="12333" alt="Render 1" src="https://github.com/user-attachments/assets/3efa0abc-780f-49f9-b0c4-ca2248520bc0" />

### Isometric Split Profile

<img width="21947" height="11113" alt="Render 2" src="https://github.com/user-attachments/assets/ce7feb83-7ecb-4b40-b707-0fcc76378252" />

### Rear Profile (USB-C & Alignment)

<img width="21947" height="11113" alt="Render 3" src="https://github.com/user-attachments/assets/501ce6b4-b045-4aa8-9bdb-96b5441b6191" />

---

## Hardware Architecture

### 1. Electrical Schematic

Main Sheet

<img width="3507" height="2480" alt="image" src="https://github.com/user-attachments/assets/07ddb6d6-b6a7-44c0-9dc1-99e89ba3a6cf" />

Left Half Matrix

<img width="3507" height="2480" alt="image" src="https://github.com/user-attachments/assets/45d52524-a4d0-4850-b50c-471edfcd50e0" />

Right Half Matrix

<img width="3507" height="2480" alt="image" src="https://github.com/user-attachments/assets/5b41e187-51f8-4ab5-8482-c0280d64f9a9" />

### 2. Footprints

- Switch footprints: High profile acheron_MXH:MX100H (1.00u) and acheron_MXH:MX150H (1.50u) hotswap ready switches (42 total, 21 per side).
- Diodes: Diode_SMD:D_SOD-123 (42 total, one per key).
- Mounting holes: MountingHole:MountingHole_3.2mm_M3_DIN965_Pad (8 total, 4 per side).
- Resistors: Resistor_SMD:R_0805_2012Metric (4 total, 2 per side).
- Integrated Circuit: modified-XIAO-nRF52840-SMD:modified-XIAO-nRF52840-SMD (2 total, 1 per side).
- Testing Points: TestPoint:TestPoint_Pad_D2.0mm (4 total, 2 per side)
- Mousebites: clean PCB snapping using PCM_marbastlib-various:mousebites_5p5mm_easysnap (3 break-offs).

### 3. Printed Circuit Board Assembly

Designed for ruggedness and high profile ergonomics using the above custom footprints.

KiCad PCB Window

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/c190da31-4c28-4f11-889e-a9ad3d6a6014" />

KiCad PCB Render

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/5277b5f5-4b47-4857-870f-0e312f831fd0" />

KiCad PCBA Render

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/fe0aa805-3a3f-471e-8dc4-206e7a3fa0e6" />

KiCad PCB Back Side

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/e0bf87ad-cf28-4e59-847d-2a7acd6446dd" />

KiCad PCBA Back Side

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/4d254682-7eae-46d1-854a-c2e21442ab51" />

- Design files: /PCBA](./PCBA)

### 4. Enclosure & CAD Assembly

Designed in Autodesk Fusion with integrated battery slots, USB-C ports and secure brass threaded insert sockets (as it's going to be 3D printed).

File structure of Autodesk Fusion

<img width="300" height="510" alt="image" src="https://github.com/user-attachments/assets/994d035a-03be-4a72-b469-e2dc839ba279" />

Top case and bottom case together in Autodesk Fusion

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/136446c6-3ab4-4730-a030-2a5b4a0eb14c" />

Section analysis in Autodesk Fusion showing the screw assembly

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/e42ffea9-54a8-44b5-b0eb-9a250634d311" />

- Tolerance offset: 0.2mm case on case fit alignment.
- Plates: the structural upper case forms the switch plate and acts to fix the switches in place.
- Keycaps: Custom modelled 1.00u and 1.50u flat profile MX stem keycaps for 3D printing.
- CAD files: /CAD](./CAD)

---

## Libraries & References

KiCad libraries used:

- [mito-keyboard](https://github.com/mito-keyboard/sito-simplified/tree/sain) — base keyboard library
- [marbastlib](https://github.com/ebastler/marbastlib) — mousebite & hardware footprints
- [Panelization](https://github.com/madworm/Panelization.pretty) — panelization footprints
- [Seeed XIAO KiCad Library](https://github.com/Seeed-Studio/OPL_Kicad_Library/blob/master/XIAO%20Family/XIAO.kicad_sch) — XIAO nRF52840 schematic symbol

Layout & edge-cut inspiration:

- [mito-keyboard](https://github.com/mito-keyboard/mito-simplified/tree/main)
- [TaoTeChing](https://github.com/sudo-apt-install-tap/TaoTeChing)
- [OVERRIDE-X3D-Split-Keeb](https://github.com/DevX-Dragon/OVERRIDE-X3D-Split-Keeb)

Keycap reference model: [Flat MX Keycaps — Printables](https://www.printables.com/model/467351-flat-mx-keycaps) used as a base to project and re-model custom 1.00u/1.50u profiles.

---

## Design Notes

Columnar stagger layout: switches on a 20mm grid with the board edges drawn 5mm out from the outermost keys.

Case construction (Autodesk Fusion): Symmetrically constructed. One side was modelled, then it was mirrored with:
- Screw hubs extruded directly from the PCB's mounting hole positions
- A battery cavity sized to the WLY394058 LiPo and centered relative to the four mounting screws of the case
- A USB-C cutout on both lower case walls, slightly offset and oversized for clearance.

* Keycap modelling: 1.00u caps were made by lofting the projected upper and lower faces of a reference keycap, then hollowing out and adding on a stem and cross-hub. The 1.50u caps were made by taking the 1.00u shape, splitting it, spacing the two halves 9mm apart, and bridging the gap.

Upper case (switch plate): All the switch bodies were projected into the sketch, each offset by 1mm around and 1.5mm along the walls, then extruded to the wall thickness (4.05mm) with the screw hole pillars extending up from the PCB. The outer walls were facially offset by -0.8 mm on the curved edges to give a lighter profile.

Design refinements: The SoC position, the PCB mount holes and the upper case mount holes were all refined to clear the USB-C cable path symmetrically on both halves and also maintain the mount holes equidistant from the three nearest switches for insert clearance.

---

## Fabrication & Testing

- ERC (Electrical Rule Check) was run after the schematic is complete to pick up any connection errors prior to layout.
- DRC was run after routing with any remaining clearance/edge issues fixed prior to export.
- Gerber export: full fabrication output exported as VectorSplitK_Gerber.zip
- Fab test: Gerbers were test-uploaded to JLCPCB and JLCDFM to validate manufacturability.

---

## Bill of Materials (BOM)

Full sourcing sheet with vendors and pricing: /Bill of Materials](<./Bill of Materials>)

### Electronics & PCBs

- 2x PCBs (Left & Right snap-apart panels)
- 2x Seeed Studio XIAO nRF52840 MCU boards
- 2x WLY394058 3.7V 1000mAh 1S LiPo Batteries (3.9 mm thickness for slim fit)
- 42x Mechanical switches (MX compatible)
- 42x Kailh MX Hotswap Sockets
- 42x SOD-123 SMD Diodes 1N4148)
- 4x 0805 Metric SMD Resistors (2 per side)

### Hardware & Case Assembly

- M3 Screws (Specific lengths to clamp top and bottom cases)
- M3 Brass Knurled Heat-Staking Inserts (Pressed into bottom case pillars)
- 1x Set Custom-printed 1.00u & 1.50u flat keycaps (STEP files included)

### Sourcing

| Component | Vendor |
|---|---|
| PCB Fabrication | JLCPCB |
| Switches & Kailh Hotswap Sockets | Meckeys |
| Diodes, Resistors, SoC, Battery | Robu.in |
| Screws & Knurled Inserts | OnlyScrews |

---

## AI Usage

The hardware engineering, PCB routing, firmware architecture and 3D CAD were all done manually. AI (Gemini, ChatGPT and Claude) was used as a technical assistant in some parts the project (not to generate any designs at all) to help with research, troubleshooting, validating decisions and improving the documentation. AI basically suggested changes to me and pointed out mistakes, helping me learn.

---

## License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.

---
