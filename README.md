# FALCON
### FPGA Development Platform

**A compact hardware platform built around the Lattice iCE40 UltraPlus FPGA.**

![FALCON board, top side 3D view](IMAGES/3d_TOP.png)

FALCON brings programmable logic, USB bridge hardware, onboard flash, and edge expansion headers together on a compact PCB. This repository contains the Altium Designer source project and the board views shown below.

> **Design snapshot** · The component details below are taken from the project BOM and visible board artwork. They describe the design records, not verified board behavior or an assembled unit.

## Platform at a glance

| Subsystem | Design evidence |
| --- | --- |
| Programmable logic | Lattice **iCE40UP5K-SG48**, iCE40 UltraPlus family |
| Nonvolatile memory | Winbond **W25Q128JV**, 128-Mbit SPI NOR flash |
| USB interface hardware | FTDI **FT2232H** USB-to-UART/FIFO bridge listed in the BOM |
| USB connectivity | USB Type-C receptacle component(s) and USBLC6-2 protection component(s) listed in the BOM |
| Expansion | Two rows of through-hole pads along the board edges |
| Power components | TI **TLV73312** and **TLV75533** regulator parts listed in the BOM; `3V3` is marked on the board artwork |
| Indicators and controls | LED and switch components listed in the BOM |

## USB architecture

The design includes Type-C receptacle component(s), USB line-protection component(s), and an FT2232H USB bridge. The repository does not document a verified mapping between bridge channels and connectors, nor does it include host software or test results. For that reason, this README does not prescribe a data-transfer or programming workflow.

## Expansion and power

The board artwork shows two rows of through-hole expansion pads. Their silkscreen identifiers are visible in the layout image, but pin functions and electrical limits are not specified here. Review the Altium schematics before attaching external circuitry.

The BOM includes TLV73312 and TLV75533 regulator parts, and `3V3` appears as a board marking. The complete rail topology, input requirements, and connector limits should be confirmed from the schematics before powering hardware.

## Board views

### Top side

![FALCON PCB top side 3D view](IMAGES/3d_TOP.png)

### Bottom side

![FALCON PCB bottom side 3D view](IMAGES/3d_BOTTOM.png)

### PCB layout

| Top layout | Bottom layout |
| --- | --- |
| ![PCB top layout](IMAGES/LAYPUT_TOP.png) | ![PCB bottom layout](IMAGES/LAYOUT_BOTTOM.png) |

These are the existing Altium render and layout images committed with the project.

## Design source

| File | Description |
| --- | --- |
| `FPGA_DEVELOPMENT_BOARD.PrjPcb` | Altium PCB project |
| `Sheet2.SchDoc`, `Sheet3.SchDoc` | Schematic sheets referenced by the project |
| `FPGA_LAYOUT.PcbDoc` | PCB layout source |
| `FPGA.BomDoc` | Altium BOM configuration and component catalog records |
| `IMAGES/` | Board renders and layout views |

Open the `.PrjPcb` file in Altium Designer to inspect the source design. The project references external component libraries, so the original libraries may be needed for a complete editable setup. No FPGA RTL, constraints, host utilities, or validated programming instructions are included in this repository.

## Fabrication readiness

The repository includes a routed PCB document and board renders. It contains no manufacturing output package (such as Gerber and drill files), assembly records, or evidence of physical fabrication or testing. Treat this as a design source snapshot, not a fabrication release.

Before fabrication or hardware use, review the schematics, verify the design in the intended Altium environment, check the BOM and footprints, then generate and inspect manufacturing outputs.
