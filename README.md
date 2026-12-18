# Digital Video Transmission System
## Overview

This project involves the design and development of a compact, low-power digital video transmission platform for UAV applications. Built as a stackable HAT for the **Radxa Zero 3W**, the board integrates power management and multiple connectivity interfaces to support wireless video transmission and Ethernet-connected IP cameras.

<img width="721" height="444" alt="image (2)" src="https://github.com/user-attachments/assets/ba59820b-faf4-463e-b649-7517d65807ec" />

The PCB has been fabricated and is currently undergoing hardware testing and validation.

## Key Features

- **Wide-Input Power Supply:** Accepts a 2S–12S battery input and provides regulated 5V power to the Radxa module.
- **USB Expansion:** Integrates an FE1.1 USB hub controller to expand connectivity.
- **Wireless Connectivity:** Supports a BL-M8812EU2 Wi-Fi module for wireless video transmission.
- **Ethernet Connectivity:** Integrates a LAN9500 USB-to-Ethernet controller for connecting Ethernet-based IP cameras.
- **Compact Form Factor:** Designed as a stackable HAT for the Radxa Zero 3W.
- **High-Speed PCB Design:** Incorporates differential-pair routing, impedance control and length matching.

## Hardware Architecture

| Component | Description |
|---|---|
| Radxa Zero 3W | Main processing platform |
| TI LM76003R | Buck converter for 5V power regulation |
| FE1.1 | USB hub controller |
| BL-M8812EU2 | Wi-Fi module |
| LAN9500 | USB-to-Ethernet controller |

### Power Management

The board accepts a wide input voltage range of 2S–12S and uses a TI LM76003R buck converter to generate a regulated 5V supply. The power supply was designed using TI WEBENCH and provides power to the Radxa module through its GPIO power connections.

### Connectivity

An FE1.1 USB hub controller interfaces with the Radxa Zero 3W and provides four downstream USB connections:

- **Wi-Fi:** BL-M8812EU2 module for wireless connectivity.
- **Ethernet:** LAN9500 USB-to-Ethernet controller for Ethernet connectivity and IP camera interfacing.
- **USB Expansion:** Two additional USB interfaces routed to JST connectors for future applications.

## Repository Structure

```text
.
├── 3D CAD Files/
│   ├── Radxa Zero 3W/
│   └── Wi-Fi Module/
│
├── KiCAD files/
│   └── Project schematics and PCB design files
│
├── Libraries/
│   └── Custom KiCad libraries and footprints
│
├── Images/
│   └── PCB renders, layouts and hardware photographs
│
└── README.md
