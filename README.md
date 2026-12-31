![RICE|AIR concept render](images/hero.jpg)

# RICE|AIR

An ultra-compact, low-profile 36-key wireless split keyboard with direct-pin hot-swap switches, an integrated bare nRF52840 main board, and a slim 3D-printed case.

**Status (December 2026): the design is complete and ready for the first prototype build.** All images on this page are renders of the design files; keycaps are illustrative.

## Overview

| | |
|---|---|
| **Layout** | 36 keys (3×5 + 3 thumb keys per half, column-staggered) |
| **Switches** | Kailh Choc V1 low-profile, hot-swap (direct-pin, no matrix diodes) |
| **Wireless** | Bluetooth Low Energy, bare nRF52840 (aQFN-73) + 2.4 GHz chip antenna |
| **Firmware** | [ZMK](https://zmk.dev) & custom UF2 bootloader — compiled, hardware test pending |
| **Power** | Rechargeable LiPo cell in each half, Power-Path USB-C charging & power switch |
| **Main board** | 4-layer, 1.6 mm, ENIG, single-sided SMT assembly |
| **Plate & Case** | 1.2 mm FR4 switch plate + custom low-profile 3D-printed case |

## Progress

- [x] Schematic and 4-layer PCB layout completed (0 DRC / ERC errors)
- [x] 1.2 mm FR4 switch plate and custom 3D-printed enclosure designed
- [x] ZMK firmware and custom UF2 bootloader built
- [x] Manufacturing files prepared for prototype PCB and SMT assembly
- [ ] Order the first prototype batch
- [ ] Assemble and verify: power-on, charging, Bluetooth RF, and case fit
- [ ] Refine based on hardware test results
- [ ] Gather community feedback and prepare for a small batch / group buy

## Main board & switch plate

All surface-mount components sit on the top side for single-sided assembly, while the hot-swap sockets mount on the underside and stay exposed through the thin bottom shell to keep the overall typing height low.

![Left half of the main board, assembly side](images/board_left_half.png)

<img src="images/top_plate.png" alt="1.2 mm FR4 switch plate, left half" width="520">

## Case & exploded view

The enclosure integrates a recessed USB-C opening, top power switch access, an open antenna tunnel for clean RF performance, and a dedicated top-accessible battery bay.

![Exploded assembly and underside render](images/exploded_and_underside.jpg)

## Build log & related projects

I will document the first prototype build here and on Instagram — from ordering and unboxing to bring-up, testing, and revisions.

- Instagram: [@5h100ky](https://www.instagram.com/5h100ky)
- Sister project: [CORN|AIR](https://github.com/5h100ky/corn-air) — a slim 42-key wireless split keyboard

## Credits and license

- The 36-key layout and base outline are derived from [TOTEM](https://github.com/GEIGEIGEIST/TOTEM) by GEIST ([CERN-OHL-P v2.0](https://ohwr.org/project/cernohl/wikis/Documents/CERN-OHL-version-2)), modified for this project (outer pinky key removed, bare nRF52840 4-layer layout, recessed USB-C, and custom case). RICE|AIR is not an official TOTEM product and is not endorsed by its author.
- AI tools assisted with design verification and documentation.
- Copyright (c) 2026 5h100ky. All rights reserved for the original RICE|AIR work, including renders, name, and logo. Design and production files are not published in this repository.
