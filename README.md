# VectorSplitK

An open-source, wireless, high-profile 42-key mechanical split keyboard. Based around the very capable Seeed Studio XIAO nRF52840, the VectorSplitK has an aggressive columnar stagger, custom-modelled flat-profile keycaps, and a solid dual-case mechanical build. This is my first split keyboard. The PCB was entirely made in KiCad, and the CAD was done in Autodesk Fusion.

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

The electrical system uses hierarchical sheets in KiCad to define the left and right sides as being identical. It deals with the usual problem of having multiple sheets with duplicate ground connections by making use of sheet specific power flags (${SHEETNAME}_GND).

Main Sheet

<img width="3507" height="2480" alt="image" src="https://github.com/user-attachments/assets/07ddb6d6-b6a7-44c0-9dc1-99e89ba3a6cf" />

Left Half Matrix

<img width="3507" height="2480" alt="image" src="https://github.com/user-attachments/assets/45d52524-a4d0-4850-b50c-471edfcd50e0" />

Right Half Matrix

<img width="3507" height="2480" alt="image" src="https://github.com/user-attachments/assets/5b41e187-51f8-4ab5-8482-c0280d64f9a9" />

### 2. Footprints

- Switch footprints: High profile acheron_MXH:MX100H (1.00u) and acheron_MXH:MX150H (1.50u) hotswap ready switches (42 total, 21 per side).
- **Diodes:** `Diode_SMD:D_SOD-123` (42 total, one per key).
- Mounting Holes: `MountingHole:MountingHole_3.2mm_M3_DIN965_Pad` (8 total, 4 per side).
- Resistors: `Resistor_SMD:R_0805_2012Metric` (4 total, 2 per side).
- Integrated Circuit: modified-XIAO-nRF52840-SMD:modified-XIAO-nRF52840-SMD (2 total, 1 per side).
- Test Points: TestPoint:TestPoint_Pad_D2.0mm (4 total, 2 per side)
- Mousebites: clean PCB snapping using PCM_marbastlib-various:mousebites_5p5mm_easysnap (3 break-offs).

### 3. Printed Circuit Board Assembly

Designed for ruggedness and high profile ergonomics using the custom footprints above.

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

- **Design files:** [`/PCBA`](./PCBA)

### 4. Enclosure & CAD Assembly

Designed from scratch in Autodesk Fusion with built in battery slots, precise USB-C ports and secure brass threaded insert sockets.

file structure of fusion

<img width="300" height="510" alt="image" src="https://github.com/user-attachments/assets/994d035a-03be-4a72-b469-e2dc839ba279" />

top case and bottom case together in fusion

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/136446c6-3ab4-4730-a030-2a5b4a0eb14c" />

section analysis in fusion showing the screw assembly

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/e42ffea9-54a8-44b5-b0eb-9a250634d311" />

- Tolerance offset: 0.2mm case on case fit alignment.
- Plates: the structural upper case forms a switch plate which in turn secures the switches.
- Keycaps: Custom-modeled 1.00u and 1.50u flat profile MX-stem keycaps, 3D printed.
- **CAD files:** [`/CAD`](./CAD)

---

## Libraries & References

**KiCad libraries used:**
- [mito-keyboard](https://github.com/mito-keyboard/sito-simplified/tree/sain) — base keyboard library
- [marbastlib](https://github.com/ebastler/marbastlib) — mousebite & hardware footprints
- [Panelization](https://github.com/madworm/Panelization.pretty) — panelization footprints
- [Seeed XIAO KiCad Library](https://github.com/Seeed-Studio/OPL_Kicad_Library/blob/master/XIAO%20Family/XIAO.kicad_sch) — XIAO nRF52840 schematic symbol

**Layout & edge-cut inspiration** (referenced for switch arrangement and board outline conventions):
- [mito-keyboard](https://github.com/mito-keyboard/mito-simplified/tree/main)
- [TaoTeChing](https://github.com/sudo-apt-install-tap/TaoTeChing)
- [OVERRIDE-X3D-Split-Keeb](https://github.com/DevX-Dragon/OVERRIDE-X3D-Split-Keeb)

**Keycap reference model:** [Flat MX Keycaps — Printables](https://www.printables.com/model/467351-flat-mx-keycaps) used as a base to project and re-model custom 1.00u/1.50u profiles.

---

## Design Notes

**Columnar stagger layout:** switches on a 20mm grid with the board edges 5mm out from the outermost keys.

**Case construction (Autodesk Fusion):** Built symmetrically — one side of the PCB modeled, then mirrored — with:
- Screw hubs extruded directly from the PCB's mounting hole positions
- A battery cavity sized to the WLY394058 LiPo and centered relative to the four mounting screws
- A USB-C cutout on the lower case wall, offset slightly oversized for clearance

**Keycap modelling:** 1.00u caps were made by lofting the projected upper and lower faces of a reference keycap, then hollowing out and adding on a stem and cross hub. The 1.50u caps were created by splitting the 1.00u shape, spacing the two halves 9mm apart and bridging the gap. The stem geometry was confirmed by cutting the actual switch stem shape directly into the keycap model to ensure the correct fit.

**Upper case (switch plate):** Projected all the switch bodies into the sketch, offsetted 1mm around each switch and 1.5mm along the walls and then extruded to the wall thickness (4.05mm) with the screw hole pillars extending up from the PCB. The outer walls were facia offset by -0.8mm on the curved edges to give a lighter profile. The corner/cutout dimensions (14.70 x 14.70mm switch openings, 0.705mm corner radius) were taken directly from the author's earlier hackpad build.

* Design refinements: the SoC position, the PCB mount holes and the upper case mount holes were all tweaked to: (1) clear the USB-C cable path symmetrically on both halves, (2) keep the mount holes equidistant from the three nearest switches for insert clearance and (3) keep the upper case screw geometry in line with the final PCB layout.

---

## Fabrication & Testing

- ERC (Electrical Rule Check) is run after the schematic is complete to pick up any connection errors prior to layout.
- DRC run after routing with any remaining clearance/edge issues all sorted prior to export.
- Silkscreen: Front Fab and Back Fab to Back Silkscreen; User.Drawings to Front Silkscreen and User.Eco1 to Back Silkscreen; testing points manually labelled and text centred up with respect to the switches. Author name, project name and build month/year all added to the front silkscreen for the final rev.
- Gerber export: full fabrication output exported as VectorSplitK_Gerber.zip
- Fab test: Gerbers uploaded to JLCPCB to check manufacturability prior to ordering.
- STEP export: PCB exported at a range of levels of detail (full detail for reference, minimal/simplified for clean CAD import) to support the Fusion 360 case modelling.

---

## Bill of Materials (BOM)

Full sourcing sheet with vendors and pricing: [`/Bill of Materials`](<./Bill of Materials>)

### Electronics & PCBs

- **2x** PCBs (Left & Right snap-apart panels)
- **2x** Seeed Studio XIAO nRF52840 MCU boards
- **2x** WLY394058 3.7V 1000mAh 1S LiPo Batteries (3.9 mm thickness for slim fit)
- **42x** Mechanical switches (MX compatible)
- **42x** Kailh MX Hotswap Sockets
- **42x** SOD-123 SMD Diodes (`1N4148`)
- **4x** `0805` Metric SMD Resistors (2 per side)

### Hardware & Case Assembly

- **M3** Screws (Specific lengths to clamp top and bottom cases)
- **M3** Brass Knurled Heat-Staking Inserts (Pressed into bottom case pillars)
- **1x Set** Custom-printed 1.00u & 1.50u flat keycaps (STEP files included)

### Sourcing

| Component | Vendor |
|---|---|
| PCB Fabrication | JLCPCB |
| Switches & Kailh Hotswap Sockets | Meckeys |
| Diodes, Resistors, SoC, Battery | Robu.in |
| Screws & Knurled Inserts | OnlyScrews |

---

## AI as a Design Collaborator

The hardware engineering, PCB routing, firmware architecture and 3D CAD were all done manually. AI (Gemini, ChatGPT and Claude) was used as a technical assistant throughout the project (not to generate any designs at all) to help with research, troubleshooting, validating decisions and improving the documentation.

- Brainstorming: helped to finalise the project name (VectorSplitK).
- Research & validation: verified the switch footprints, component selection and battery choice.
- Debugging: helped to sort out the KiCad schematic and hierarchical sheet issues.
- Design review: engineering trade-offs, BOM costs and manufacturing decisions all discussed.
- Documentation: improved the project's technical documentation.

Project Integrity: all the schematics, PCB layouts, routing, CAD models and mechanical design were done manually in KiCad and Autodesk Fusion. AI was only used for research, troubleshooting, review, firmware guidance and documentation.

---

## License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.

---
